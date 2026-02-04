# Summary of All Bug Bash Branches

## Branch: bugbash_issue1
**Test:** `test_respect_proxy_env_on_send_self_prepared_request`
**Bug:** Session doesn't respect proxy environment variables when sending a self-prepared request
**Location:** `requests/sessions.py` - `send()` method doesn't call `merge_environment_settings()` for proxies

---

## Branch: bugbash_issue2
**Test:** `test_json_nan_raises_invalid_json_error`
**Bug:** Passing non-serializable JSON values (NaN, Infinity) doesn't raise `InvalidJSONError`
**Location:** `requests/models.py` - `prepare_body()` doesn't catch `ValueError` from `json.dumps()` with `allow_nan=False`

---

## Branch: bugbash_issue3
**Test:** `test_zipped_paths_extracted`
**Bug:** Extracted zip files not re-extracted when content changes
**Location:** `requests/utils.py` - `extract_zipped_paths()` doesn't verify file content matches, only checks existence

---

## Branch: bugbash_issue4
**Test:** `test_prepared_request_proxy_auth`
**Bug:** `Proxy-Authorization` header incorrectly deleted on redirect even when still needed
**Location:** `requests/sessions.py` - `rebuild_proxies()` unconditionally deletes the header instead of checking if new proxy needs auth

---

## Branch: bugbash_issue5
**Test:** `test_tarfile_member`
**Bug:** `super_len()` crashes with `AttributeError` on tarfile members
**Location:** `requests/utils.py` - `super_len()` doesn't catch `AttributeError` when calling `fileno()`

---

## Branch: bugbash_issue6
**Test:** `test_response_content_retains_error`
**Bug:** Response content doesn't retain/cache errors on subsequent accesses
**Location:** `requests/models.py` - `content` property doesn't cache exceptions, only successful reads

---

## Branch: bugbash_issue7
**Tests:** 
- `test_json_decode_errors_are_serializable`
- `test_iter_content_with_none_chunk_size`
- `test_cookielib_cookiejar_on_redirect`

**Bugs:**
1. `JSONDecodeError` instances cannot be pickled/unpickled
2. `iter_content(chunk_size=None)` returns multiple chunks instead of one
3. Session cookies not preserved through redirects with non-RequestsCookieJar

**Locations:** `requests/exceptions.py`, `requests/models.py`, `requests/sessions.py`

---

## Branch: bugbash_issue8
**Tests:**
- `test_no_duplicate_host_header_on_chunk`
- `test_response_headers_case_insensitive`
- `test_max_retries_respected`

**Bugs:**
1. Duplicate Host header sent with chunked requests
2. Response headers are case-sensitive (should be case-insensitive)
3. `max_retries` parameter ignored in HTTPAdapter

**Locations:** `requests/adapters.py`, `requests/models.py`

---

## Branch: bugbash_issue9
**Tests:**
- `test_invalid_header_wrapped`
- `test_stream_response_not_loaded_in_memory`
- `test_auth_preserved_on_same_domain_redirect`

**Bugs:**
1. urllib3's `InvalidHeader` not wrapped as requests exception
2. `stream=True` still loads entire response into memory
3. Auth header stripped on same-domain redirects

**Locations:** `requests/adapters.py`, `requests/sessions.py`

---

## Branch: bugbash_issue10
**Tests:**
- `test_invalid_hostname_starting_with_dot`
- `test_url_path_encoding`
- `test_empty_params_not_in_url`

**Bugs:**
1. URLs with hostnames starting with '.' not rejected
2. URL path encoding issues
3. Empty string parameter values removed from URL

**Locations:** `requests/models.py`

---

## Branch: bugbash_issue11
**Tests:**
- `test_url_params_merge`
- `test_json_with_none_values`
- `test_timeout_tuple_format`

**Bugs:**
1. URL params replace instead of merge
2. JSON serialization strips `None` values from dictionaries
3. Timeout tuple values (connect, read) swapped

**Locations:** `src/requests/models.py`, `src/requests/adapters.py`

---

## Branch: bugbash_issue12
**Tests:**
- `test_none_header_value_handling`
- `test_session_cookie_domain_matching`
- `test_request_hooks_exception_handling`

**Bugs:**
1. Setting header value to `None` causes crash
2. Cookie domain matching broken (strips subdomain incorrectly)
3. Hook exceptions silently caught instead of propagating

**Locations:** `src/requests/models.py`, `src/requests/cookies.py`, `src/requests/hooks.py`

---

## Branch: bugbash_issue13
**Tests:**
- `test_post_redirect_body_removal`
- `test_multipart_filename_encoding`
- `test_session_mount_override`

**Bugs:**
1. POST redirect keeps body (should strip it)
2. Multipart filenames with spaces get underscores
3. Session mount prefix matching broken (shorter prefixes win instead of longer)

**Locations:** `src/requests/sessions.py`, `src/requests/models.py`

---

## Key Notes:

- **Branches 1-5:** Based on real historical bugs from requests repo
- **Branches 6-10:** Mix of real bugs (6-10 from older commits) plus custom logical bugs
- **Branches 11-13:** Custom medium-level bugs inspired by real patterns
- All bugs verified to have failing tests
- Compatible with Python 3.10 + `.venv-py310` environment
- No hints or comments in code revealing bug locations

---

## Environment Setup (All Branches)

```bash
# Use Python 3.10 virtual environment
source .venv-py310/bin/activate

# Dependencies are pinned in requirements-dev.txt:
# - pytest-httpbin==1.0.0
# - httpbin==0.7.0
# - werkzeug==1.0.1
# - Flask==1.1.4
# - Jinja2==2.11.3
# - markupsafe==2.0.1

# Run tests
PYTHONPATH=. pytest tests/ -q
```
