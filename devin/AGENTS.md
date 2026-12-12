# Global rules

## Command style

- Never write commands containing placeholder secrets/values (e.g. `<PAT>`,
  `<password>`). Use interactive prompts so the user can paste secrets without
  them appearing in shell history or the transcript:

  ```bash
  read -s -p "Label: " VAR && echo
  some-command --secret "$VAR"
  ```

- The user prefers running commands themselves in their own terminal; provide
  copy-pasteable steps rather than executing where possible. When they say
  "one step at a time", give exactly one step and wait.

- Give each command its own fenced code block — never put multiple commands in
  one block and never append comments/notes inside a code block, since the
  user copy-pastes blocks verbatim and trailing text breaks them.

- The user manages kubeconfig files themselves (Lens creates copies like
  `~/.kube/local-cluster-*.kubeconfig`). Do not assume `~/.kube/config` is the
  active kubeconfig.

## Git workflow

- Make changes in the working tree and discuss them with the user FIRST —
  do NOT commit or open a PR per edit. The user reviews diffs in their IDE.
- Commit in logical batches once the user is happy (they'll say "commit",
  or it's a completed unit of work). Then branch → push → `gh pr create`;
  the user merges. Branch names are free-form.
- Applies to all repos: platform-gitops, apps-gitops, dotfiles, k8s-gitops.
- Branch protection isn't available (private repos, free tier) — the PR
  habit is by convention only.

## Skills

- New skills go in `~/src/dotfiles/devin/skills/<name>/SKILL.md` (this repo),
  NOT `.devin/skills/` inside project repos. Commit and push here.
