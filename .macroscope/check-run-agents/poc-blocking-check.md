---
title: PoC Blocking Check
input: full_diff
conclusion: failure
requiredStatusCheck: true
include:
  - "README.md"
maxBudgetPerRun: 2
---

# PoC Blocking Check (MC-02 test setup)

This is a test-only Check Run Agent for PoC MC-02 on ulwan66/test-repo.

Rule: if the pull request diff adds any line containing the exact marker `POC-MC02-TRIGGER`, report exactly one finding with severity `failure` on that added line, titled "PoC MC-02 trigger present", and conclude this check as failure. Do not report any other findings.

If the diff does not add any line containing `POC-MC02-TRIGGER`, report success with no findings.

Do not modify the pull request. Do not approve or merge anything.
