# Commit attribution

Before committing, check `git var GIT_AUTHOR_IDENT` and `git var GIT_COMMITTER_IDENT`.
Use the contributor's verified GitHub email or GitHub-provided noreply address.
Never derive a GitHub email from a machine's login name.

When working for the signed-in repository owner (`jellewijma`), use Jelle Wijma
and `28100686+jellewijma@users.noreply.github.com` if the environment supplies
a placeholder identity. Set overrides locally in this clone. Preserve other
contributors' authorship.

Before pushing or squash-merging, check the author, committer and any
`Co-authored-by` lines for the outgoing commits and the final merge message.
