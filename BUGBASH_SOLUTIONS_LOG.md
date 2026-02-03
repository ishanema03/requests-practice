# Bug Bash Solutions Log

## This Repository: Detailed Bug and Solution Guide

This document details each bug created, how it was set up, and how the solver was guided to the solution.

---

## Bug 1: Proxy Environment Variables Not Respected in session.send()

### Setup

**Base Commit:** `60ea7f0c^` (parent of proxy fix)  
**Branch:** `bugbash_issue1`  
**Files Modified:** `tests/test_requests.py`

**Test Added:**
```python
def test_respect_proxy_env_on_send_self_prepared_request(self, httpbin):
    """Verify that proxy environment variables are respected 
    when using session.send() with a prepared request"""
    with override_environ(http_proxy=INVALID_PROXY):
        session = requests.Session()
        request = requests.Request('GET', httpbin())
        session.prepare_request(request)
        with pytest.raises(ProxyError):
            session.send(request)
```

**Expected Failure:**
- Test expects `ProxyError` due to invalid proxy
- Actual: Request succeeds (proxy is ignored)

### Bug Location

**File:** `requests/sessions.py`  
**Method:** `Session.send()`  
**Issue:** The `send()` method doesn't call `merge_environment_settings()`, so environment proxy variables are ignored.

### How User Was Guided

1. **Understanding the test:**
   - Q: "What does the test expect?"
   - A: "It expects the request to fail with ProxyError"
   - Q: "What's actually happening?"
   - A: "The request succeeds"

2. **Finding the code:**
   - Q: "Where does session.send() go?"
   - A: Found `sessions.py`
   - Q: "Does send() do anything with environment variables?"
   - A: "No, it just calls adapter.send()"

3. **Discovering the pattern:**
   - Q: "How do other methods in Session get proxy settings?"
   - A: Found `request()` method calls `merge_environment_settings()`
   - Q: "What's the difference?"
   - A: "send() bypasses environment settings!"

4. **The fix:**
   - User realized: Need to call `merge_environment_settings()` in `send()`
   - Implemented:
   ```python
   def send(self, request, **kwargs):
       # ... existing code ...
       kwargs.setdefault('proxies', {})
       settings = self.merge_environment_settings(
           request.url, kwargs['proxies'], 
           kwargs.get('stream'), kwargs.get('verify'), kwargs.get('cert')
       )
       kwargs.update(settings)
       # ... rest of method ...
   ```

---

## Bug 2: JSON with NaN/Infinity Not Validated

### Setup

**Base Commit:** `05a1a215^` (parent of JSON validation fix)  
**Branch:** `bugbash_issue2`  
**Files Modified:** `tests/test_requests.py`

**Test Added:**
```python
def test_json_nan_and_infinity(self):
    """Verify that JSON with NaN/Infinity raises InvalidJSONError"""
    data = {'foo': float('nan')}
    with pytest.raises(requests.exceptions.InvalidJSONError):
        requests.post(url, json=data)
```

**Expected Failure:**
- Test expects `InvalidJSONError` 
- Actual: `ImportError: cannot import name 'InvalidJSONError'`

### Bug Location

**Files:**
1. `requests/exceptions.py` - Missing exception class
2. `requests/models.py` - Not catching JSON encoding errors

**Issue:** 
- No `InvalidJSONError` exception defined
- No validation that JSON can be serialized with `allow_nan=False`

### How User Was Guided

1. **First error:**
   - "The exception class doesn't exist yet"
   - Guide: "Where do you think exceptions should be defined?"
   - Found: `requests/exceptions.py`

2. **Creating exception:**
   - Added `InvalidJSONError` class inheriting from `RequestException`

3. **Finding where to raise:**
   - Q: "Where does JSON serialization happen?"
   - Traced: `requests.post(json=data)` → `request()` → `prepare_request()` → `PreparedRequest.prepare()`
   - Q: "Which method handles the json parameter?"
   - Found: `prepare_body()` in `models.py`

4. **Understanding the fix:**
   - Q: "What happens if json.dumps() fails?"
   - A: "ValueError is raised"
   - Q: "Where should we catch that?"
   - A: "In prepare_body() around complexjson.dumps()"

5. **The fix:**
   ```python
   if json is not None:
       try:
           body = complexjson.dumps(json, allow_nan=False)
       except ValueError as e:
           raise InvalidJSONError(str(e))
       # ... rest of code ...
   ```

---

## Bug 3: Zip File Extraction Cache Issue

### Setup

**Base Commit:** `db575eee^` (parent of extraction cache fix)  
**Branch:** `bugbash_issue3`  
**Files Modified:** `tests/test_utils.py`

**Test Added:**
```python
def test_zipped_paths_extracted(self, tmpdir):
    """Verify that files inside ZIP archives are extracted correctly"""
    zipped_py = tmpdir.join('test.zip')
    with zipfile.ZipFile(zipped_py.strpath, 'w') as f:
        f.write(__file__)
    
    _, name = os.path.splitdrive(__file__)
    zipped_path = os.path.join(zipped_py.strpath, name.lstrip(r'\/'))
    extracted_path = extract_zipped_paths(zipped_path)
    
    assert extracted_path != zipped_path
    assert os.path.exists(extracted_path)
    assert filecmp.cmp(extracted_path, __file__)
```

**Expected Failure:**
- Test expects extracted file to match original
- Actual: Files don't match (stale cache)

### Bug Location

**File:** `requests/utils.py`  
**Function:** `extract_zipped_paths()`  
**Issue:** Cached extracted files aren't re-extracted when ZIP contents change

### How User Was Guided

1. **Understanding the test:**
   - Q: "What does the test do?"
   - A: "Creates a ZIP, extracts a file from it, compares to original"
   - Q: "What assertion fails?"
   - A: "filecmp.cmp() - files don't match"

2. **Investigating the function:**
   - Q: "What does extract_zipped_paths() do?"
   - Traced through the code
   - Found: It checks if file exists, if yes, returns cached path

3. **Discovering the issue:**
   - Q: "What if the ZIP file was updated?"
   - A: "It would still return the old cached file!"
   - Q: "How could you detect if the cache is stale?"
   - A: "Compare file contents?"

4. **The fix:**
   - User realized: Need to check if cached file matches ZIP contents
   - Implemented content comparison before returning cached path
   ```python
   if os.path.exists(extracted_path):
       # Check if contents match
       with open(extracted_path, 'rb') as cached:
           cached_content = cached.read()
       with zip_file.open(member) as zipped:
           zipped_content = zipped.read()
       
       if cached_content == zipped_content:
           return extracted_path
       # else: re-extract
   ```

---

## Bug 4: Proxy-Authorization Header Incorrectly Deleted

### Setup

**Base Commit:** `99b3b492^` (parent of Proxy-Authorization fix)  
**Branch:** `bugbash_issue4`  
**Files Modified:** `tests/test_requests.py`

**Test Added:**
```python
def test_prepared_request_proxy_auth_preserved(self):
    """Verify Proxy-Authorization header is preserved in prepared requests"""
    proxy_auth_value = "Basic dXNlcjpwYXNz"
    session = requests.Session()
    req = requests.Request('GET', 'http://example.com',
                          headers={'Proxy-Authorization': proxy_auth_value})
    prepared = session.prepare_request(req)
    
    proxies = {'http': 'http://proxy.example.com:8080'}
    session.send(prepared, proxies=proxies)
    
    assert 'Proxy-Authorization' in prepared.headers
```

**Expected Failure:**
- Test expects `Proxy-Authorization` header to remain
- Actual: Header is deleted even when no proxy credentials in URL

### Bug Location

**File:** `requests/models.py`  
**Method:** `PreparedRequest.prepare_auth()`  
**Issue:** Header is unconditionally deleted when proxy URL provided, even if URL has no credentials

### How User Was Guided

1. **Understanding the test:**
   - Q: "What header should be preserved?"
   - A: "Proxy-Authorization"
   - Q: "When does it get deleted?"
   - A: "When proxies dict is provided"

2. **Finding where headers are modified:**
   - Q: "Which method processes proxy auth?"
   - Found: `prepare_auth()` in `PreparedRequest`
   - Saw: `del headers['Proxy-Authorization']` 

3. **Understanding the logic:**
   - Q: "Why would we delete this header?"
   - A: "To replace it with credentials from proxy URL"
   - Q: "What if proxy URL has no credentials?"
   - A: "Then we shouldn't delete the user-provided header!"

4. **The fix:**
   - User realized: Only delete if we have new credentials
   ```python
   try:
       username, password = get_auth_from_url(new_proxies[scheme])
   except KeyError:
       username, password = None, None
   
   if username and password:
       # Only delete if we're replacing it
       headers.pop('Proxy-Authorization', None)
       headers['Proxy-Authorization'] = _basic_auth_str(username, password)
   elif 'Proxy-Authorization' not in headers:
       # Only add if not already present
       pass
   ```

---

## Bug 5: File Object Length Detection for Tarfile Members

### Setup

**Base Commit:** `d8829f9f^` (parent of tarfile fix)  
**Branch:** `bugbash_issue5`  
**Files Modified:** `tests/test_utils.py`

**Test Added:**
```python
def test_tarfile_member(self, tmpdir):
    """Verify super_len() works with tarfile extracted members"""
    file_obj = tmpdir.join('test.txt')
    file_obj.write('Test')
    
    tar_obj = str(tmpdir.join('test.tar'))
    with tarfile.open(tar_obj, 'w') as tar:
        tar.add(str(file_obj), arcname='test.txt')
    
    with tarfile.open(tar_obj) as tar:
        member = tar.extractfile('test.txt')
        assert super_len(member) == 4
```

**Expected Failure:**
- Test expects length of 4
- Actual: `AttributeError: '_FileInFile' object has no attribute 'fileno'`

### Bug Location

**File:** `requests/utils.py`  
**Function:** `super_len()`  
**Issue:** Doesn't catch `AttributeError` when calling `fileno()` on objects that don't support it

### How User Was Guided

1. **Understanding the error:**
   - Q: "What's the error?"
   - A: "`AttributeError` on `fileno()`"
   - Q: "Why does it fail?"
   - A: "Tarfile members don't have real file descriptors"

2. **Examining super_len():**
   - Q: "What does super_len() try to do?"
   - Shows multiple strategies: `__len__`, `.len`, `.fileno()`
   - Q: "What's caught in the try/except?"
   - A: "Only `io.UnsupportedOperation`"

3. **The fix:**
   - User realized: Need to also catch `AttributeError`
   ```python
   elif hasattr(o, 'fileno'):
       try:
           fileno = o.fileno()
       except (io.UnsupportedOperation, AttributeError):
           # Object doesn't support fileno()
           pass
   ```

---

## Bug 6: Windows Proxy Registry Empty String Bug

### Setup

**Base Commit:** `1604e20f^` (parent of proxy registry fix)  
**Branch:** `bugbash_issue6`  
**Files Modified:** `tests/test_utils.py`

**Test Added:**
```python
@pytest.mark.skipif(sys.platform != "win32", reason="Windows only test")
def test_proxy_bypass_registry_with_empty_strings():
    """Verify proxy bypass works correctly with empty strings in registry"""
    mock_winreg = mock.MagicMock()
    mock_key = mock.MagicMock()
    mock_winreg.HKEY_CURRENT_USER = 0
    mock_winreg.OpenKey.return_value = mock_key
    mock_winreg.QueryValueEx.side_effect = [
        (1, None),  # ProxyEnable = 1
        ("example.com;;othersite.com", None),  # ProxyOverride with empty string
    ]
    
    with mock.patch('requests.utils.winreg', mock_winreg):
        result = requests.utils.proxy_bypass_registry("randomhost.com")
        assert result is False  # Should NOT bypass for randomhost.com
```

**Expected Failure:**
- Test expects `False` (don't bypass)
- Actual: `True` (incorrectly bypasses due to empty string matching)

### Bug Location

**File:** `requests/utils.py` (or `src/requests/utils.py`)  
**Function:** `proxy_bypass_registry()`  
**Issue:** Empty strings in proxy bypass list cause `re.match('', host)` which matches everything

### Guidance Approach

- Test uses mocking so it can run on non-Windows
- User needs to trace through Windows registry parsing
- Look for where proxy bypass patterns are split and matched
- Empty string creates a pattern that matches all hosts

### The Fix

```python
# In proxy_bypass_registry()
rawHost, port = splitport(host)
for test in proxyOverride.split(';'):
    test = test.strip()  # Remove whitespace
    if not test:  # Skip empty strings
        continue
    # ... rest of matching logic
```

---

## Bug 7: JSONDecodeError Cannot Be Pickled

### Setup

**Base Commit:** `3ff3ff21^` (parent of pickling fix)  
**Branch:** `bugbash_issue7`  
**Files Modified:** `tests/test_requests.py`

**Test Added:**
```python
def test_json_decode_errors_are_serializable():
    """Verify JSONDecodeError can be pickled and unpickled"""
    import pickle
    error = requests.exceptions.JSONDecodeError(
        "Extra data",
        '{"code":["706"],"data":null}{"code":["706"],"data":null}',
        36,
    )
    pickled = pickle.dumps(error)
    unpickled = pickle.loads(pickled)
    assert repr(error) == repr(unpickled)
```

**Expected Failure:**
- Test expects successful pickle/unpickle
- Actual: `TypeError` during unpickling (missing arguments)

### Bug Location

**File:** `requests/exceptions.py` (or `src/requests/exceptions.py`)  
**Class:** `JSONDecodeError`  
**Issue:** Missing `__reduce__` method for proper serialization

### Guidance Approach

- User needs to understand pickle protocol
- JSONDecodeError inherits from both `RequestException` and `json.JSONDecodeError`
- Multiple inheritance causes MRO issues with pickling
- Need to explicitly define how to serialize/deserialize

### The Fix

```python
class JSONDecodeError(RequestException, CompatJSONDecodeError):
    def __init__(self, *args, **kwargs):
        # ... existing code ...
    
    def __reduce__(self):
        # Return callable and args for unpickling
        return (
            self.__class__,
            (self.msg, self.doc, self.pos),
        )
```

---

## Bug 8: Duplicate Host Header in Chunked Requests

### Setup

**Base Commit:** `6fbfca90^` (parent of Host header fix)  
**Branch:** `bugbash_issue8`  
**Files Modified:** `tests/test_lowlevel.py`

**Test Added:**
```python
def test_chunked_upload_with_custom_host_header():
    """Verify only one Host header is sent with chunked encoding"""
    request_data = {}
    
    def host_header_count_handler(sock):
        request_content = consume_socket_content(sock, timeout=0.5)
        request_data['content'] = request_content
        sock.send(b'HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\r\n')
    
    server = Server(host_header_count_handler, ...)
    data = iter([b'a', b'b', b'c'])
    
    with server as (host, port):
        url = f'http://{host}:{port}/'
        r = requests.post(url, data=data, headers={'Host': 'custom-host.example.com'})
    
    host_count = request_data['content'].count(b'Host: ')
    assert host_count == 1
```

**Expected Failure:**
- Test expects 1 Host header
- Actual: 2 Host headers (one custom, one default)

### Bug Location

**File:** `requests/adapters.py`  
**Method:** HTTP adapter's chunked request handling  
**Issue:** `putrequest()` adds default Host header even when one is already set

### Guidance Approach

- User needs to understand HTTP/1.1 spec (only one Host header)
- Trace through how chunked requests are built differently
- Find where `putrequest()` is called
- Look for `skip_host` parameter

### The Fix

```python
# In adapters.py, when building chunked request:
conn.putrequest(
    method,
    url,
    skip_host=True,  # Don't auto-add Host header
    skip_accept_encoding=True
)

# Then manually add Host header from prepared request
for header, value in headers.items():
    conn.putheader(header, value)
```

---

## Bug 9: urllib3 InvalidHeader Not Wrapped

### Setup

**Base Commit:** `10968357^` (parent of exception wrapping fix)  
**Branch:** `bugbash_issue9`  
**Files Modified:** `tests/test_lowlevel.py`

**Test Added:**
```python
def test_conflicting_content_length_headers():
    """Verify conflicting Content-Length raises requests.exceptions.InvalidHeader"""
    def multiple_content_length_handler(sock):
        request_content = consume_socket_content(sock, timeout=0.5)
        sock.send(
            b'HTTP/1.1 200 OK\r\n'
            b'Content-Type: text/plain\r\n'
            b'Content-Length: 16\r\n'
            b'Content-Length: 32\r\n\r\n'
            b'Response content'
        )
    
    server = Server(multiple_content_length_handler, ...)
    
    with server as (host, port):
        url = f'http://{host}:{port}/'
        with pytest.raises(requests.exceptions.InvalidHeader):
            requests.get(url)
```

**Expected Failure:**
- Test expects `requests.exceptions.InvalidHeader`
- Actual: `urllib3.exceptions.InvalidHeader` bubbles up unwrapped

### Bug Location

**File:** `requests/adapters.py`  
**Method:** `HTTPAdapter.send()`  
**Issue:** Missing exception handler for `urllib3.exceptions.InvalidHeader`

### Guidance Approach

- User needs to see that urllib3 raises different exceptions
- These need to be caught and re-raised as requests exceptions
- Look at other exception handlers in same method
- Follow the pattern

### The Fix

```python
# In HTTPAdapter.send():
try:
    # ... existing code that calls urllib3 ...
except urllib3.exceptions.InvalidHeader as e:
    raise InvalidHeader(e, request=request)
# ... other exception handlers ...
```

---

## Bug 10: Hostnames Starting with Dot Not Validated

### Setup

**Base Commit:** `658c10e8^` (parent of hostname validation fix)  
**Branch:** `bugbash_issue10`  
**Files Modified:** `tests/test_requests.py`

**Test Added:**
```python
@pytest.mark.parametrize('exception, url', (
    # ... existing cases ...
    (InvalidURL, 'http://.example.com'),  # Added line
))
def test_invalid_url(self, exception, url):
    with pytest.raises(exception):
        requests.get(url)
```

**Expected Failure:**
- Test expects `InvalidURL`
- Actual: `urllib3.exceptions.LocationParseError` (urllib3 rejects it)

### Bug Location

**File:** `requests/models.py`  
**Method:** `PreparedRequest.prepare_url()`  
**Issue:** Only checks for hostnames starting with '*', not '.'

### Guidance Approach

- User needs to find URL validation code
- Look at what other invalid patterns are checked
- Understand why '.' is invalid (DNS spec)
- Add similar check

### The Fix

```python
# In prepare_url():
if host:
    if host.startswith('*') or host.startswith('.'):
        raise InvalidURL(f"Invalid hostname: {host}")
```

---

## Common Patterns in Guidance

### Pattern 1: Test → Code Tracing

1. Start with test: What does it expect?
2. Run test: What actually happens?
3. Trace execution: Where does this code go?
4. Find function: What does it do?
5. Compare: What's missing?

### Pattern 2: Comparison with Working Code

1. Find similar working function
2. Compare implementations
3. Spot the difference
4. Apply same pattern to buggy code

### Pattern 3: Error Analysis

1. Read the error carefully
2. Where does error occur?
3. What state leads to this error?
4. What needs to be different?

### Pattern 4: Incremental Testing

1. Add debug prints (temporarily)
2. Run test again
3. See what values are at each step
4. Identify where logic diverges

---

## Key Lessons for Reproducibility

### Do's

✅ Use real bugs from repository history  
✅ Base branches on pre-fix commits  
✅ Extract only the test, not the fix  
✅ Ensure tests fail clearly  
✅ Use compatible Python version  
✅ Guide with questions, not answers  
✅ Let solver discover the solution  
✅ Verify fix matches historical fix  

### Don'ts

❌ Create artificial bugs  
❌ Add comments about bug location  
❌ Make tests too easy or too hard  
❌ Tell solver where to look  
❌ Give away the solution  
❌ Use incompatible dependencies  
❌ Skip environment setup  
❌ Reveal historical fix commit  

---

## Adaptation Checklist for Other Repos

- [ ] Clone repository
- [ ] Find commits with bug fixes and tests
- [ ] Verify can checkout old commits
- [ ] Test dependency compatibility
- [ ] Create Python version-specific venv
- [ ] Extract tests from fix commits
- [ ] Create branches from pre-fix commits
- [ ] Verify each test fails
- [ ] Remove any hints from code
- [ ] Document without spoilers
- [ ] Test guidance approach
- [ ] Validate solutions match historical fixes

---

*This log documents the bug bash practice setup for the `requests` library from January-February 2026.*
