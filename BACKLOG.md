# session-colour — backlog

- **1.** Replace the status line, the identity hooks and the wrapper's `/color` with one mod.

Next item number: 2.

---

## 1. Replace the status line, the identity hooks and the wrapper's `/color` with one mod

**What.** A mod shipped in this package. At `session.start` it claims the
folder's colour and sets the prompt bar to it with `$.theme.set`
(`promptBorder`). It draws the status rows with `$.ui.status` or an
`AbovePrompt` row. At `session.end` it releases the colour when the folder's
last session ends. It replaces `hooks/statusline-project.sh`,
`hooks/session-identity.sh`, `hooks/session-identity-end.sh`, the
`statusLine` setting, and the `/color` argument `bin/claude-session` passes.

**Why.** No shell hook field reaches the prompt bar colour (the note at the
end of `session-identity.sh`), so the wrapper passes `/color` before launch
and the status line looks the colour up in the registry. A mod sets it
directly, including in a session started without the wrapper.

**To do.**
1. Check whether `$.ui.status` can hold the two or three rows the status
   line draws, or whether they need an `AbovePrompt` row.
2. Decide what the colour registry becomes. Sessions in one folder share a
   colour, so something read across sessions is still needed: `$.store`, or
   the registry file through `$.fs`.
3. Decide whether `bin/claude-session` keeps any job once it no longer
   passes `/color`.
4. `install.sh` installs the mod with `claude plugin marketplace add` and
   `claude plugin install`, as claude-mods' `id-notes` does. Installing over
   an older build deletes the three hooks, their `SessionStart` and
   `SessionEnd` registrations, and the `statusLine` setting.
