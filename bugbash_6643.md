# BugBash Practice: requests #6643

## Links
- Issue: https://github.com/psf/requests/issues/6643
- PR (fix): https://github.com/psf/requests/pull/6644
- Fix commit: 60389df6d69ce833164696dcf36cbb43336d3426
- Practice branch: bugbash/6643

## Repro
- Command:
  - `PYTHONPATH=src pytest tests/test_adapters.py -q`
- Observed failure:
  - [TODO: paste failing assertion/output]

## Root cause
- [TODO: describe why `request_url` returns `//v:h` and how that breaks urllib3 parsing]

## Fix
- [TODO: describe the code change(s) you made]

## Verification
- `PYTHONPATH=src pytest tests/test_adapters.py -q`
