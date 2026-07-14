# Example: Design Critique

Worked example of critique format and severity ranking (see `references/19-usability-heuristics.md` and `checklists/heuristic-evaluation-checklist.md`). Subject: a hypothetical settings page for managing API keys.

## Findings, most severe first

**1. No confirmation before revoking an API key (severe).**
Clicking the trash icon next to a key immediately revokes it — no confirmation, no undo. Any integration using that key breaks instantly with no recovery path. This is an irreversible, high-blast-radius action styled identically to low-stakes actions elsewhere on the page (e.g., renaming a key, which is instant and appropriately so). Fix: require an explicit confirmation naming the key and warning about breakage, per `references/06-interaction-patterns.md`.

**2. New key's full secret is shown once with no persistent way to know it was ever displayed (moderate).**
After creating a key, the full secret appears in a one-time modal. If the user closes it without copying (a plausible slip, especially on a first-time flow), there's no indication afterward that a secret was even generated versus never shown — the key list looks identical either way. Fix: after the modal closes, show a persisted note like "Created just now — if you didn't copy the secret, revoke and create a new one," so the user has a recovery path instead of silent uncertainty.

**3. Status of "last used" relies on relative color alone (minor–moderate).**
Keys unused for 90+ days are shown with a muted gray row background to suggest staleness, but there's no text or icon confirming this — a colorblind user or anyone skimming quickly gets no signal at all. Fix: add a small text label ("Not used in 94 days") per `references/08-color-and-accessibility.md`.

**4. "Copy" button gives no feedback on click (minor).**
The copy-to-clipboard icon next to each key ID doesn't visibly change state after being clicked, so a user has no way to confirm the copy succeeded short of pasting it somewhere to check. Fix: brief inline confirmation (icon swaps to a checkmark for ~1.5s), per `references/14-feedback-and-notifications.md`.

## Not flagged (checked, no issue)

Empty state (no keys yet) correctly explains what an API key is for and offers a clear "Create key" CTA — this is a reasonable first-run empty state and doesn't need changes.
