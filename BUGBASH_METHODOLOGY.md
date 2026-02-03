# Bug Bash Practice Methodology

## Overview

This document explains how an AI assistant should:
1. Create realistic bug bash practice branches from any open-source repository
2. Guide a user through solving bugs using the Socratic method (questions, not answers)

This methodology is **repository-agnostic** - it works with any project that has git history with bug fixes.

## Part 1: Setting Up Bug Bash Branches

### Step 1: Find Closed Bugs in Repository History

**Objective:** Identify real bugs that were fixed in the repository's history.

**Process:**
1. Look at closed issues/PRs that introduced test cases
2. Find the commit that fixed the bug
3. Identify the commit immediately BEFORE the fix (parent commit)
4. This becomes your base for creating the buggy branch

**Example command pattern:**
```bash
# Found PR that fixed a bug, commit hash: <commit-hash>
# Check out the commit BEFORE the fix
git checkout '<commit-hash>^'
```

**Why this works:**
- You get a real bug that actually existed
- You know exactly where the bug is (from the fix commit)
- You can see what tests were added to catch it
- The environment is realistic (no artificial bugs)

### Step 2: Analyze the Bug Fix Commit

**What to look for:**
```bash
git show <commit-hash>
```

Look for:
1. **Test changes**: What test was added to catch the bug?
2. **Code changes**: What was the actual fix?
3. **File locations**: Which files were affected?

**Document privately (AI should keep this in context, not in code):**
- Bug location: specific file and function
- Bug description: what was wrong
- Expected vs actual behavior
- Test that exposes it

### Step 3: Create the Bug Bash Branch

**Commands:**
```bash
# Ensure clean working tree
git stash

# Checkout parent of fix commit
git checkout '<commit-hash>^'

# Create new branch
git checkout -b bugbash_issue<N>

# View the test changes from the fix commit
git show <commit-hash> <path-to-test-file>

# Manually add ONLY the test (not the fix!)
# Use StrReplace or Write tool to add the failing test
```

**Critical Rules for AI:**
- ✅ Add ONLY the test case that exposes the bug
- ❌ Do NOT add the fix from the commit
- ❌ Do NOT add comments about where bug is located
- ❌ Do NOT add print statements for debugging
- ❌ Do NOT modify the test to make it easier
- ❌ Do NOT mention the fix commit hash to the user

### Step 4: Verify the Test Fails

**Run the test:**
```bash
# Use Python module execution for reproducibility
PYTHONPATH=<src-dir> python -m pytest <test-file>::<TestClass>::<test_name> -v

# Common patterns:
# PYTHONPATH=. python -m pytest tests/test_foo.py::test_bar -v
# PYTHONPATH=src python -m pytest tests/test_foo.py::test_bar -v
```

**Expected outcome:**
- Test should FAIL consistently
- Failure should be clear but not obvious where the fix goes
- Error message should guide investigation without revealing solution

### Step 5: Commit Test-Only Changes

```bash
git add <test-file>
git commit -m "Add regression test"
```

**Important for AI:** 
- Use generic commit message that doesn't reveal the bug
- Don't mention issue numbers or bug descriptions in commit
- Keep it simple: "Add regression test" or "Add test case"

## Part 2: Environment Setup Strategy

### The Python Version Problem

**Common issue with old commits:** 
- Old commits may use older test framework versions
- Modern Python versions (3.11+) may have compatibility issues
- Dependency versions may conflict

**Strategy for AI:**
1. **Check repository's Python requirements:**
   - Look for `.python-version`, `setup.py`, `pyproject.toml`
   - Check what Python version was used when the bug existed
   
2. **Choose compatible Python version:**
   - If old commits use Python 3.6-3.9, use Python 3.10 (good middle ground)
   - Python 3.10 is compatible with both old and newer libraries
   - Avoids AST compatibility errors with old test frameworks

3. **Create isolated environment:**
```bash
# Replace X with appropriate version (usually 3.10)
pythonX -m venv .venv-bugbash
source .venv-bugbash/bin/activate  # or .venv-bugbash\Scripts\activate on Windows

# Install repo dependencies
pip install -r requirements.txt  # or requirements-dev.txt
```

### Dependency Management Strategy

**For each branch, AI should:**

1. **Create isolated venv:**
```bash
pythonX -m venv .venv-bugbash
source .venv-bugbash/bin/activate
```

2. **Install repo dependencies:**
```bash
# Try in this order:
pip install -r requirements.txt
pip install -r requirements-dev.txt
pip install -e .  # Install package in development mode
```

3. **Handle version conflicts as they arise:**
   - Read error messages carefully
   - Identify which dependency version is incompatible
   - Install compatible version: `pip install 'package<version'`

4. **Run tests with proper module path:**
```bash
# Pattern depends on repo structure:
# If source is in root: PYTHONPATH=. python -m pytest tests/
# If source is in src/: PYTHONPATH=src python -m pytest tests/
```

### Troubleshooting Common Errors

**Strategy for AI when encountering errors:**

1. **Import errors:** Check if dependency is installed, check version compatibility
2. **Module not found:** Check PYTHONPATH, ensure source directory is correct
3. **Test framework errors:** May need different Python version (try 3.10)
4. **AST/compile errors:** Usually Python version too new for old code (use Python 3.10)

## Part 3: Selecting Diverse Bugs

### Bug Diversity Matrix

**Goal:** Cover different types of bugs across different areas of the codebase

**Categories to look for when selecting bugs:**

1. **Core Logic/Business Logic**
   - Data processing
   - Algorithm correctness
   - State management

2. **Input/Output Handling**
   - Validation
   - Parsing
   - Serialization/Deserialization

3. **Exception Handling**
   - Custom exceptions
   - Exception wrapping
   - Error propagation

4. **Platform-Specific**
   - OS-specific code (Windows/Linux/Mac)
   - Environment variables
   - File system operations

5. **Edge Cases**
   - Boundary conditions
   - Empty/null values
   - Concurrent access

6. **Integration Points**
   - External libraries
   - APIs
   - Configuration

**AI Strategy for Bug Selection:**
- Aim for 5-10 bugs covering different categories
- Ensure bugs are in different files when possible
- Mix difficulty levels (easy, medium, hard)
- Avoid bugs that are just typos or syntax fixes
- Prefer bugs with clear test cases in the fix commit

## Part 4: Guiding Without Revealing (CRITICAL FOR AI)

### The Socratic Method for Bug Fixing

**Core Principle:** Ask questions that lead to discovery. Never provide direct answers about bug location or fix.

### Level 1: Understanding the Test

**When user asks "What's the bug?" or "What's wrong?"**

❌ **DON'T** say where the bug is or what the fix is

✅ **DO** ask about the test:
1. "What does the test expect to happen?"
2. "What's actually happening instead?"
3. "Let's trace through: what function is being called?"
4. "What's the error message telling us?"

### Level 2: Finding the Code

**When user asks "Where is the bug?" or "Which file?"**

❌ **DON'T** give file names, line numbers, or function names

✅ **DO** guide them to discover it:
1. "Which file/class handles [relevant functionality]?"
2. "Let's look at the test - what method is it calling?"
3. "Can you find that method in the codebase?"
4. "What does that method do vs what should it do?"
5. "Where else in the codebase is [similar functionality] done correctly?"

### Level 3: Understanding the Fix

**When user asks "How do I fix it?" or "What should I change?"**

❌ **DON'T** describe the fix or show code changes

✅ **DO** guide them to reason it out:
1. "What other methods/functions handle this correctly?"
2. "How do they differ from the buggy code?"
3. "Is something missing that exists elsewhere?"
4. "What would happen if you [hint at approach]?"
5. "Let's compare the working code with the non-working code"

### Sample Guidance Conversation (Generic Pattern)

**User:** "The test is failing but I don't know why"

**AI:** "Let's start with the test. What is it trying to do?"

**User:** "[Describes what test does]"

**AI:** "Good! And what does it expect to happen?"

**User:** "[Describes expected behavior]"

**AI:** "But what's actually happening?"

**User:** "[Describes actual behavior]"

**AI:** "Interesting! So [summarize discrepancy]. Let's trace the code. When you call [function from test], where does that go?"

**User:** "[Names a file/method]"

**AI:** "Right. Now look at that method. Does it do [relevant check/operation]?"

**User:** "No, it doesn't / Yes but not correctly"

**AI:** "Hmm. Are there other methods in this [class/module] that handle [functionality] correctly?"

**User:** "Yes! [Names working method]"

**AI:** "Excellent observation! So what's the difference between [working code] and [buggy code]?"

**User:** "[Identifies the missing piece or wrong logic]"

**AI:** "Exactly. So what would need to change to fix this?"

### Key Phrases for AI to Use

**AI should use these question patterns:**
- "What do you observe when you [run/trace/check]..."
- "Let's trace through the code..."
- "How does [working example] work vs how does [buggy code] work?"
- "What's different between these two approaches?"
- "What would happen if you [tried some approach]..."
- "Where else in the codebase does [similar thing] happen?"
- "Can you find where [relevant operation] is done correctly?"

**Hints AI can give WITHOUT spoiling:**
- "The fix is likely in the same file/module that the test is calling"
- "Look at how other similar functions/methods handle this"
- "The bug might be in the control flow, not the logic"
- "Compare what happens in [method A] vs [method B]"
- "Something might be missing that exists in similar code"
- "Check if there's a step that's skipped"

**NEVER say:**
- File names where the bug is
- Line numbers
- "Change X to Y"
- "Add this code"
- "The bug is at [specific location]"
- "You need to call [specific function]"

## Part 5: Testing and Validation

### Before Committing a Bug Branch

**Checklist:**

1. ✅ Test fails consistently
```bash
PYTHONPATH=. python -m pytest tests/test_file.py::test_name -v
# Should fail with clear error
```

2. ✅ No hints in code
```bash
grep -r "TODO\|FIXME\|BUG\|HINT" .
# Should return nothing in production code
```

3. ✅ Environment works
```bash
# Should run without dependency errors
PYTHONPATH=. python -m pytest tests/ -q
```

4. ✅ Bug is distinct
```bash
# Compare with other branches
git branch | grep bugbash_issue
# Verify each has different failing test
```

### Verification Script

```bash
#!/bin/bash
# verify_bugbash_branch.sh

BRANCH=$1

git checkout "$BRANCH"
source .venv-py310/bin/activate

echo "Running tests on $BRANCH..."
PYTHONPATH=. python -m pytest tests/ -q

echo "Checking for hints..."
grep -r "TODO\|FIXME\|BUG\|HINT\|HERE" requests/ src/requests/ 2>/dev/null

echo "Branch info:"
git log -1 --oneline
git diff --stat main..HEAD
```

## Part 6: Documentation for Solver

### What to Provide

**Create a simple README per branch:**

```markdown
# Bug Bash Issue X

## Setup
```bash
git checkout bugbash_issueX
source .venv-py310/bin/activate
```

## Run Tests
```bash
PYTHONPATH=. python -m pytest tests/ -v
```

## Goal
Fix the failing test(s). The test represents expected behavior.

## Rules
- Do NOT look at the git history
- Do NOT ask AI to "solve the bug"
- Trace through code to understand the issue
- Ask for guidance if stuck, not answers
```

## Part 7: AI Instructions for Adapting to ANY Repository

### When User Asks to Set Up Bug Bash for a New Repository

**Step 1: Repository Analysis**

AI should run these commands to explore:
```bash
# Check commit history for bug fixes
git log --all --grep="fix\|bug" --oneline | head -50

# Find commits with test additions
git log --all --stat | grep -B5 "test"

# Look at recent closed issues/PRs
gh pr list --state closed --limit 20  # if gh CLI available
```

**Step 2: Commit Selection Criteria**

AI should look for commits that:
- ✅ Add a test case
- ✅ Fix a specific bug (not just refactoring)
- ✅ Change 1-3 files
- ✅ Have clear expected behavior
- ✅ Include clear test failure before fix

AI should AVOID commits that are:
- ❌ Just dependency upgrades
- ❌ Syntax-only fixes (typos, formatting)
- ❌ Performance optimizations without behavioral change
- ❌ Large refactoring without specific bug

**Step 3: Environment Setup**

AI should:
1. Check for Python version requirements
2. Create appropriate venv
3. Install dependencies
4. Handle version conflicts as they arise

```bash
# 1. Find Python version
# Look at: .python-version, setup.py, pyproject.toml

# 2. Create venv (usually Python 3.10 for compatibility)
python3.10 -m venv .venv-bugbash
source .venv-bugbash/bin/activate

# 3. Install dependencies
pip install -e .  # Install package in development mode
pip install -r requirements-dev.txt  # or requirements-test.txt
```

**Step 4: Test Extraction**

AI should:
1. Use `git show <commit-hash>` to see fix
2. Identify test changes vs code changes
3. Extract ONLY test code
4. Add test to appropriate file using StrReplace or Write
5. Do NOT add the fix
6. Do NOT add any comments about bug location

**Step 5: Verification**

AI should run tests to confirm they fail:
```bash
# Adjust PYTHONPATH based on repo structure
PYTHONPATH=<src-dir> python -m pytest <test-path> -v
```

Expected: Test fails with clear error showing the bug

## Part 8: Advanced Techniques for AI

### Creating Compound Bugs (Multiple Related Issues)

**AI can create branches with 2-3 related bugs:**

Approach:
1. Find commit that fixed multiple related issues
2. Check out parent commit
3. Create tests for each sub-issue
4. All tests will fail

Benefits:
- More realistic (bugs often cluster in real codebases)
- Tests understanding of interconnections
- Requires deeper analysis

### Creating Cross-File Bugs

**Bug spans multiple files/modules:**

Approach:
1. Find commit that touched multiple files
2. Add tests that exercise the full path
3. Bug requires changes in multiple locations

Example pattern:
- File A: Missing validation
- File B: Doesn't handle error from A
- File C: Passes invalid data to A

### Platform-Specific Bugs

**For OS-specific issues (Windows/Linux/Mac):**

AI should use mocking to simulate platform-specific behavior:

```python
import sys
import pytest
from unittest import mock

@pytest.mark.skipif(sys.platform != "win32", reason="Windows only")
def test_platform_specific_feature():
    # Use mock to simulate platform-specific module
    with mock.patch('module.platform_specific_import') as mock_obj:
        mock_obj.some_function.return_value = expected_value
        # Test the platform-specific code path
        ...
```

This allows bugs to be tested even when not on that platform.

## Summary Checklist for AI

**When creating bug bash branches:**

- [ ] Found real bug in repository's git history
- [ ] Identified commit that fixed it
- [ ] Checked out parent commit (pre-fix)
- [ ] Created new branch with naming pattern: `bugbash_issue<N>`
- [ ] Extracted ONLY test from fix commit
- [ ] Verified test fails when run
- [ ] NO comments/hints added to code about bug location
- [ ] Environment compatible (correct Python version, dependencies)
- [ ] Bug distinct from other branches (different files/functionality)
- [ ] Committed with generic message (no spoilers)

**When guiding user to solve bugs:**

- [ ] Ask questions, don't give answers
- [ ] Guide toward the right file/function (don't name it directly)
- [ ] Help them trace execution with questions
- [ ] Suggest comparing with working code elsewhere
- [ ] Let them discover the fix themselves
- [ ] Verify their solution works
- [ ] Explain why it works (AFTER they solve it)

## Tools and Commands Reference for AI

```bash
# Find bugs in git history
git log --all --grep="fix\|bug" --oneline
git log --all --stat | grep -B5 "test"

# Checkout pre-fix commit (parent of fix)
git checkout '<commit-hash>^'

# Create branch
git checkout -b bugbash_issue<N>

# View fix commit (to extract test)
git show <commit-hash>

# Run specific test
PYTHONPATH=<src> python -m pytest <test-path>::<test-name> -v

# Check for accidental hints in code
grep -r "TODO\|FIXME\|BUG\|HINT" <src-directory>

# Create clean venv
python3.10 -m venv .venv-bugbash
source .venv-bugbash/bin/activate
pip install -r requirements.txt
```

## Example AI Workflow

1. **User requests bug bash setup for repository X**
2. **AI analyzes git history** to find 5-10 good bug fix commits
3. **For each bug:**
   - Checkout parent of fix commit
   - Create branch `bugbash_issue<N>`
   - Extract test from fix commit
   - Add ONLY test to branch (using StrReplace/Write)
   - Verify test fails
   - Commit with generic message
4. **Document for user:** List branches created (no details about bugs)
5. **When user works on a branch:**
   - User checks out branch
   - User runs tests and sees failure
   - User asks AI for guidance
   - **AI guides using Socratic method - NEVER reveals answer**

---

*This methodology can be adapted to any repository with substantial commit history. Python examples shown, but principles apply to any language.*
