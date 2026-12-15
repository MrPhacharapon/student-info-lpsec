# Repository Rules — LPSEC Student Information System (ปกศ 2569)

## 1. Git & Deployment Workflow (No VS Code Required)
- **Feature Branch Autonomy:** Antigravity manages `git checkout -b`, `git add`, `git commit`, and `git push` on **Feature Branches** automatically without requiring the user to open or use VS Code.
- **End-to-End Preview Preparation:** After modifying code on a Feature Branch, Antigravity automatically runs all test suites, commits and pushes the Feature Branch, and provides the local or Vercel Preview link for the user to verify directly in the browser.
- **Production Gate (`main`):**
  - ⛔ **NEVER merge into `main` or deploy to Production automatically.**
  - Always wait for the user's explicit approval command in chat (e.g., `"ship it"`, `"อนุมัติขึ้น Prod"`) before merging a Feature Branch / Pull Request into `main`.

## 2. Data Safety & PDPA Guardrails
- **Live Database Protection:** Keep backend write operations fail-closed (`ENABLE_WRITES != true`) in Phase 1 unless explicitly approved by the user.
- **Zero-PII Policy:** Never commit real student Citizen IDs, raw SET Excel files, passwords, tokens, or secrets into Git history, logs, or documentation.
