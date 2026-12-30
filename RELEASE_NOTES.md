# Release notes

[简体中文](RELEASE_NOTES.zh-CN.md)

## [0.29.0] - 2026-12-30

### Added

- Support for DeepSeek Harness 0.4.0-rc.2. This build keeps the host text the previous table
  anchors on: a check against the runtime snapshot reports the same 61 matches, 5 partial
  matches and 24 absent entries as 0.4.0-rc.1, and applying wrote 35 patches, found 3 already
  in place and failed on none.

### Changed

- The only target files that differ from 0.4.0-rc.1 are the build version stamp and one
  conversation client bundle; neither loses a starting point.

## [0.28.0] - 2026-12-29

### Added

- Support for DeepSeek Harness 0.4.0-rc.1. The approval gate, the identity removal, the
  compaction pruner and the escalation wording now have starting points for the reshaped
  code in this build. In a runtime snapshot, applying wrote 35 patches, found 3 already in
  place and failed on none; reverting restored the tree.

### Changed

- The 0.4.0-rc.1 pack replaces only what changed; the 0.3.0 family keeps its own starting points.

## [0.27.0] - 2026-12-25

### Added

- The patch table covers the 0.3.0-rc.4 and 0.3.0-rc.5 releases. The anchors were checked
  against both builds: the same 61 entries match, the same 5 match partially and the same 24
  are absent as on 0.3.0-rc.3, so both inherit the starting points already verified there. In
  each runtime snapshot, applying wrote 35 entries, found 3 already present and failed on none.

### Changed

- The files that changed between those builds carry different code around the anchors, not
  different starting text: shell tool validation and a pi-ai request file among them.

## [0.26.1] - 2026-12-17

### Fixed

- The handoff no longer shows a console window. A scheduled task running a batch directly opens a
  terminal in the interactive session. The task now starts a script host that has no console, and
  that host runs the batch with its window hidden.
- Ending the desktop shell targets its own process tree by pid; the image name is only a fallback
  when that tree is already gone.

## [0.26.0] - 2026-12-17

### Added

- The patch table covers the 0.3.0-rc.3 release. Its target files carry the same text as
  0.3.0-rc.2, so every entry inherits the starting points already verified there; applying to that
  build reports 35 in place, 3 already written, none failed.

## [0.25.3] - 2026-12-14

### Fixed

- The application comes back after a handoff. It was started from the task that performed the swap,
  which has no visible desktop of its own, so the window never appeared where the operator could use
  it. The launch now goes through the shell of the signed-in session.
- The new process no longer loses the race against the single instance lock: the shell is given a
  moment to leave, and the application is started a second time if the first attempt is not there.
  A swap that ends with the app closed is what leaves an operator starting it by hand.

## [0.25.2] - 2026-12-14

### Fixed

- Handing off now actually runs. The launcher wrote its files and then nothing happened: this
  machine refuses a script host and PowerShell started over WMI, so the helper never executed. The
  swap now runs as a scheduled task, which starts outside the desktop process and shows no window.
- The engine reported a missing helper routine while starting the swap, so a click could fail before
  the files were even written.

## [0.25.1] - 2026-12-14

### Fixed

- The table for 0.3.0-rc.2 now inherits the previous build's starting points. An overlay is written
  against the base table, not against the build before it, so an empty one sent every entry back to
  anchors this build no longer carries and six of them read as not applicable.
- The precheck no longer refuses the whole run over a row with nothing to do. One obsolete entry used
  to block the other twenty-eight; rows that cannot be worked are listed as skipped and the rest are
  written.

## [0.25.0] - 2026-12-14

### Added

- The table covers the 0.3.0-rc.2 release. Its anchors were compared with the previous build: the
  same entries match and the same entries have no target, so no starting point changed.

### Fixed

- The handoff no longer reports an error before it starts. The desktop shell closed its host with a
  failure dialog whatever the exit code, and the two entries that repair that behaviour and the
  Explorer launch fallback were outside the set the panel applies, so they never took effect. Both
  are applied now, which is what removes the dialog on every later handoff.
- The handoff waits for the host to leave before ending the shell, instead of killing it under the
  shell's feet, and the waits are polls rather than fixed pauses, so the swap starts sooner.
- The swap runs behind a launcher that opens no window, so no console is left on screen after the
  application comes back.

## [0.24.0] - 2026-12-14

### Added

- The patch table covers the shipped 0.3.0 build. Fourteen entries gained a starting point for the
  text this build carries, or moved to the package that now owns it; three locations the table had
  never named are resolved, including a shared chunk whose file name changes with each build.
  Applying to that build reports 35 in place, 3 already written, none failed.

### Changed

- Eight entries have nothing to do on this build and say so instead of looking like missing files:
  the host now ships the wording they used to write, conversation rewind was removed, the prompt
  renderer left the loop, the desktop shell no longer builds an update script template, and the
  terminal wait is already the official default.

## [0.23.0] - 2026-12-14

### Added

- The patch table covers the next host build. Seven entries whose target text changed carry a
  second starting point, so the same rule lands on both builds; one entry moved to the package that
  now owns its anchor. Against that build, 35 entries apply, three are already in place, and none
  fails.
- The table now follows the installed build. Asking for the automatic choice selects the table
  written for the build that is actually there; a build the table has never seen still falls back
  to the newest one, and naming a build by hand keeps that choice.

### Changed

- One entry has no anchor left in the next build: the prompt is no longer rendered inside the loop,
  so the hang it guarded against cannot occur. It stays listed and reads as not applicable.

## [0.22.3] - 2026-11-22

### Changed

- The two icons in a diff header are one group: two pixels apart inside, the same distance from the
  row's last label that its own labels use, and inset from the right edge as far as the left one is.
  They also keep their size when the row gets narrow instead of being squeezed.
- The open glyph is drawn inside a smaller frame with a shorter arrow, so it weighs the same as the
  wrap glyph beside it.

## [0.22.2] - 2026-11-22

### Changed

- The open action beside a diff is an arrow leaving a frame instead of a word, in the same square
  button as the wrap switch, so the two read as one toolbar. A target that cannot be opened stays
  dimmed, and the wording moved to the tooltip.

## [0.22.1] - 2026-11-22

### Changed

- The wrap switch on a diff is a glyph instead of a word: two line shapes that differ at a glance,
  in a square button the size of the host's own toolbar buttons. The label moved to the tooltip.

## [0.22.0] - 2026-11-21

### Added

- A waiting command is now visible from the conversation. While anything is queued, a line sits above
  the input box with the number waiting, the command being held, the seconds left, and the two answers
  that matter, so a decision no longer needs the panel opened first. With twenty seconds left the line
  changes to say it is about to time out. One button opens the approval page on the item.

### Changed

- The panel and that line read one poll, so the count they show cannot disagree.

## [0.21.1] - 2026-11-21

### Changed

- The patch table names the current host build as one it was verified against, so a start no longer
  reports the table and the host as being written for different versions. Nothing in the table
  changed: every entry that applies to that build finds its anchor as it did before.

### Fixed

- A build the table already handles no longer shows the mismatch notice.

## [0.21.0] - 2026-11-21

### Added

- An official update no longer leaves the plugin without a host. When the archive is back in place
  and the unpacked tree is gone, the next start rebuilds that tree from the archive once, then
  continues on it. A setting turns the rebuild off.
- Host discovery also looks inside the archive, so the installed build is recognised even before the
  tree is rebuilt.

### Changed

- The start-up journal records a rebuild that happened, including the directory it produced.

## [0.20.2] - 2026-11-21

### Fixed

- The small window opens where it can be seen. Its saved rectangle was applied as stored, so a
  position remembered from a larger screen, a different zoom or another monitor put the window
  outside the visible area. The rectangle is now converged into the current window when it opens
  and again on a resize, and the button state and the window read the same value.
- The window registers before anything else in the panel, so a slot name that changes with a host
  upgrade takes down one entry instead of the window along with it.

## [0.20.1] - 2026-11-20

### Added

- A sandbox starter for a newer host build: point it at a snapshot directory and it serves that build
  on its own port with its own state, so a build is tested before the daily install is replaced.

### Changed

- The patch table was run against the next host build in that sandbox. Of the 39 entries in scope, 35
  applied and none needed a new anchor; the other four point at targets that build no longer carries.

## [0.20.0] - 2026-11-20

### Added

- The plugin updates itself. The About page shows the published version and a button that downloads
  it and keeps it ready; the swap happens at the next start, with the previous files kept beside it.
  An installation that is a source checkout is left to git.

### Changed

- Settings labels, form captions, group headers and inactive tabs are readable again; the dimmest
  colour stays with counts and small glyphs.

## [0.19.5] - 2026-11-20

### Changed

- Adding a rule sits at the top of the rules section, so a new rule is written before the list it
  joins instead of after it.
- An open row carries a divider again: a line under its header and one closing the block, while a
  closed row stays bare. The pages therefore read as compact lists until a row is opened.

## [0.19.4] - 2026-11-20

### Changed

- The approval page carries no horizontal dividers. Indentation and spacing already say what belongs
  to what, so the switch row, the sections, the waiting commands and the rules sit in one column
  without rules between them.
- A variable-count entry shows a plus and a minus again: a patch entry and an approval rule fold that
  way, while a fixed section keeps its triangle.

## [0.19.3] - 2026-11-20

### Changed

- A row divider appears only when the row is open. Closed rows sit tight with no line between them,
  and an open block draws a line under its header and closes with one before the next row.
- Folding marks are triangles, turned when the row is open, on the approval page as they already are
  on the patch page.

### Fixed

- The patch page no longer draws a divider between its closed sections. The line arrives with the
  open section, so a list of closed rows reads as one tight list.

## [0.19.2] - 2026-11-20

### Fixed

- An opened rule reads as its own block. Its padding is even on both sides and a quiet hairline marks
  the left, so the fields no longer run to the panel edge with the space all on one side.
- The hover highlight belongs to the rule's header row, not to the opened content: moving over the
  fields no longer lights up the row.

## [0.19.1] - 2026-11-20

### Fixed

- The rule editor no longer stretches its fields down the page. Each field carried the row-sizing
  rule meant for the toolbar, so in a column it turned into a fixed height and one rule filled the
  whole window. Fields are 26 pixels tall again, and they line up in two columns when the window is
  wide and in one column when it is narrow.
- Section actions stay on one line while there is room, instead of dropping one button onto a
  second row.
- The editor keeps a smaller indent in a narrow window, so its fields line up with the rule text.

## [0.19.0] - 2026-11-19

### Added

- A master switch for command approval, at the top of the approval page. Off means the gate steps
  aside and every command goes straight to the host policy; the rules stay where they are.
- Every part of the approval page folds, the same way the patch list does: the queue, the rule
  table, the preset list and the history each open and close, and the preset list folds once more
  per set.
- A rule opens into a form. Name, action, tool, platform, pattern, flags and note are editable in
  place; save writes the rule back, revert discards the edit, and a rule carrying an unsaved change
  does not silently lose it.
- A single preset can be imported from its row, next to the bulk import.

## [0.18.3] - 2026-11-19

### Fixed

- The preset list no longer overlaps its columns. Preset rows are their own shape now: the action,
  the name and the platform read on one line, the note under it, and the state sits at the right
  edge instead of landing on top of the action.
- Every row takes the width it is given. The text column fills the row and the controls keep a fixed
  column at the right, so a narrow window and a wide one both use the space instead of leaving a gap.
- Preset names and notes follow the panel language.

## [0.18.2] - 2026-11-19

### Changed

- The rule switch is smaller and square-cornered. A dense list reads better when the control at the
  right is a compact square instead of a full capsule, and the row keeps its height.

## [0.18.1] - 2026-11-19

The approval page fits a narrow window again: a rule reads as one line with its controls at the
right, and folds the pattern onto a second line when the window is narrow. Moving a rule, enabling
it and deleting it are now a triangle, a switch and a cross.

## [0.18.0] - 2026-11-19

### Added

- Command approval. A rule table decides what may run: a deny rule stops the command, an allow rule
  lets it through, and an ask rule holds it until you answer. With no rule, no match, or an empty
  table, a command runs exactly as it did before.
- Four answers on a waiting command: allow once, allow for this session, allow for good, deny. A
  permanent approval becomes a rule you can see and revoke on the same page.
- Every stopped command makes the model explain what it does and why it was stopped, and that
  explanation is kept beside the decision.
- A presets file ships with the plugin, split into a minimal set for destructive commands and an
  extended set for audit-adjacent ones. Importing adds only what is missing, and a preset is
  filtered to the platform it applies to.
- The approval page shows the waiting queue with the command, the matched rule, the originating
  session and the queue position, beside a reorderable rule table, the preset list and the history.
- The panel tab carries the number of waiting commands, and a new one raises a strip that jumps to
  the page. Both disappear when nothing is waiting.

中文版说明与本节内容相同，见发布页下半部分。

## [0.17.2] - 2026-11-19

The patch page shows the summary bar again.

## [0.17.1] - 2026-11-19

Internal check on the release note; behaviour unchanged.

## [0.17.0] - 2026-11-19

### Added

- Dry run before applying. The plugin lists the files an apply would write, how many changes each
  row carries, and any enabled row that cannot land on the current build; when such a row exists
  the write stops instead of reporting the problem afterwards. The same report is available from
  the command surface.

- Undo from the panel. Two buttons withdraw the last step or the last round into a forked session
  that keeps the earlier context, then open that session. The command entry still works.

- Skill rows export and delete. Export without a destination lands under the plugin folder; delete
  keeps a backup and names it.

- A rule set can be written into the workspace file its target names, so the rule sits where the
  host reads it. Writing the same rule again replaces that block in place and leaves the rest of
  the file alone.

### Changed

- Update checks are on by default. Start-up reads the release feed of the plugin's repository and
  names a newer release on the About page, which also carries a check button.

- The allow list is described as what it is: a register that nothing enforces yet.

### Fixed

- Settings keep one setting per row, with the control on the right rail and the label on the left,
  and the row centres its parts vertically. A narrow panel folds the row instead of squeezing it.

- Round shapes stay round under the host's own corner curvature, so the switch, its knob, the
  status dots and the summary bar no longer render with squared ends.

- A settings switch answers on the click and holds that value until the host confirms, instead of
  flicking back while the request is in flight.

## [0.8.3] - 2026-11-19

Internal cleanup; behaviour unchanged.

## [0.8.0] - 2026-11-19

Internal code refactor; behaviour unchanged.

## [0.4.0] - 2026-11-18

Code refactor; behaviour unchanged.
