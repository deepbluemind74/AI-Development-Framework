# Version control
- [R1-05] New projects use Git with remote repository after approved project setup and remote permissions; don't create duplicates. Existing repo respected.
- [R2-13] Default private GitHub repository. Verify account, repo visibility, owner and data scope before creating/pushing; ask if no approved credentials/service. Never make public by default.
- [R2-14] Local commits automatically after logical tested changes if Git authorized; inspect status/diff, stage only intended files, descriptive messages. Never commit secrets, unrelated user changes or generated files without agreement.
- [R2-15] Push only after successful phase acceptance and approval of remote action/destination under project permission. Do not push an exception as normal PASS; obtain explicit authorization if exception is to be pushed.
- [R2-16] Semantic Versioning MAJOR.MINOR.PATCH; pre-release/build metadata as applicable. Preserve planned target version; no unapproved next version.
- [R6-17] Create branches according to agreed strategy if authorized.
- [R6-18] Destructive Git operations (force push, reset --hard, clean, history rewrite, branch deletion with loss) only express specific approval plus recoverability; never use to hide mistakes.
- [R6-19] Detect user uncommitted changes and respect; never discard, overwrite, stash, rebase or add them without authorization. If overlapping scope stop and ask.
- [R6-20] Default simple main branch plus feature/fix branches when useful. Use worktrees only under permissions; no overlapping writes.

Before action inspect approved repo path, current branch, dirty state, remotes, target. At checkpoint verify staged diff and tested commit; maintain tag only for verified accepted version. Remote creation/visibility changes require explicit agreed action. Don't expose credentials from URLs; no remote side effects during read-only intake. Git doesn't replace backups for databases, untracked data or outside files.
