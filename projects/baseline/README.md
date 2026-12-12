# Baseline

**In active development · Built and maintained by Adekola Durodola**

I’m building Baseline for founders doing their first security review. A founder might know their company uses Google Workspace but have no idea whether every administrator needs a second factor to sign in. Baseline starts with that question and helps the team follow it through to a checked result.

![Baseline showing three suggested actions for Fictional Acorn Studio, including a review of administrator sign-in](overview.jpg)

### From question to action

1. **Check the setting.** Open the administrator sign-in review, inspect the setting in your provider, and record what you found. If you haven’t checked yet, choose **Not sure**.
2. **Give the gap an owner.** If the setting needs attention, open the follow-up in **Action plans**. Assign someone and agree on a due date.
3. **Record the recheck.** After the change, revisit the setting and record the result. The next person can see what was checked.

### What I’m contributing

I design the review workflow and build and test the local Node.js and SQLite app with help from Codex. I’m refining what a first-time user sees after answering a question. One design choice is to show unanswered questions separately from confirmed gaps, so a founder can tell what to investigate and what to fix.

I also maintain a first-run test that creates a workspace, saves an action, restarts the app, and checks that the saved action appears in the export. It tests a promise that matters to a founder who runs Baseline on a laptop and comes back to it a week later.

### Report a security issue

Email [baseline@adekoladurodola.com](mailto:baseline@adekoladurodola.com) with the affected feature, version and impact. Keep passwords, recovery keys and customer records out of the report.

[More of my security projects](../../README.md)
