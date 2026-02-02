# BugBash Practice: requests #5239

## Links
- Issue: https://github.com/psf/requests/issues/5239
- Fix PR: https://github.com/psf/requests/pull/5239
- Fix commit: 2d2447e210cf0b9e8c7484bfc6f158de9b24c171
- Practice branch: bugbash/5239

## Repro
- Command:
  - `PYTHONPATH=. .venv311/bin/python -m pytest tests/test_utils.py -k tarfile_member -q`
- Observed failure:
  - [TODO: paste failing assertion/output]

## Root cause
- [TODO: describe what `super_len` assumes about file-like objects]

## Fix
- [TODO: describe the code change(s) you made]

## Verification
- `PYTHONPATH=. .venv311/bin/python -m pytest tests/test_utils.py -k tarfile_member -q`
