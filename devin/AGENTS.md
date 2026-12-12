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

- Never commit directly to `main`. Create a branch, commit, push, and open a
  PR with `gh pr create` — the user reviews and merges. Branch names are
  free-form (e.g. `vault-tls`, `feat/harbor`).
- Applies to all repos: platform-gitops, apps-gitops, dotfiles, k8s-gitops.
- Branch protection isn't available (private repos, free tier) — the PR
  habit is by convention only.

## Skills

- New skills go in `~/src/dotfiles/devin/skills/<name>/SKILL.md` (this repo),
  NOT `.devin/skills/` inside project repos. Commit and push here.
