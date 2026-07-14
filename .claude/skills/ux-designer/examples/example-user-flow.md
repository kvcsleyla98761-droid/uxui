# Example: User Flow

Worked example showing the expected level of detail for a mapped flow (see `references/04-user-flows.md`). Task: "Let a project owner remove a teammate from a project."

## Framing

- **Who**: a project owner, viewing the project's member list.
- **Moment**: they've decided someone should no longer have access — could be routine offboarding or a conflict situation, so the tone must stay neutral either way.
- **Success**: the teammate no longer has access, the owner has clear confirmation it happened, and the removed person's prior contributions (comments, assigned tasks) aren't silently deleted.

## Flow

```
1. Entry: owner opens Project → Members tab, sees member list with role + "..." menu per row
2. Owner clicks "..." → "Remove from project" on a member row
3. Confirmation dialog opens:
   - States the person's name explicitly ("Remove Priya Shah from this project?")
   - Explains consequence: "They'll lose access immediately. Tasks assigned to them will
     become unassigned, not deleted."
   - Two actions: "Remove" (destructive style) / "Cancel"
4a. Owner clicks Cancel → dialog closes, no change, focus returns to the "..." button
4b. Owner clicks Remove →
   - Row is optimistically removed from the list with a brief inline transition
   - Toast appears: "Priya Shah removed from this project. Undo" (undo window: 8s)
   - Any tasks assigned to Priya move to "Unassigned" in the task list
   5b-i. Owner clicks "Undo" within window → membership restored, toast confirms
         "Priya Shah re-added", assigned tasks are NOT automatically re-assigned
         to her (flag this as a product decision to confirm — auto-restoring task
         assignment may not be expected)
   5b-ii. Request fails (network/server error) → row reappears in list, error toast:
         "Couldn't remove Priya Shah — try again." No silent partial state.
5. Removed member (if they have an active session) sees project disappear from
   their list on next load; if they're actively viewing the project when removed,
   they see an inline notice: "You no longer have access to this project" with a
   redirect to their dashboard, not a broken/blank screen.
```

## Notes carried into design

- Confirmation names the person explicitly — "Remove this member?" without a name is a common shortcut that reads as careless for a consequential action.
- The undo pattern (per `references/06-interaction-patterns.md`) is used here because removal is reversible within the window; a permanent, unrecoverable removal would instead warrant an upfront confirm without undo.
- The actively-viewing-member case is easy to miss in a flow map focused only on the owner's perspective — flagged explicitly because leaving it undesigned would produce a broken/blank screen for that person.
