# Cell changelog

## 4.2.8 - 2026-12-26 07:06 PST (Pacific)

### Workspaces & terminals

- Arrange browser work in persistent split panes and tabs, with workspace navigation and layouts adapted to smaller screens.
- Keep terminal panes attached and preserve typed input while session catalogs refresh or dock focus changes.
- Enter composed Unicode text in browser terminals and read a frozen copy of terminal output without changing live input.
- Open a new terminal from every browser dock layout and check launch capabilities before submitting it.
- Recover unavailable launch directories before starting work instead of leaving a failed session behind.
- Review and publish native workspace snapshots for display through the connected server.
- Track bulk workspace closes in the background, review remote failures, and retry failed closes while other workspaces finish closing.

### Agents & automation

- Review credential-backed session launches in the desktop app and carry approved credentials through the private worker launch path.
- Check worker adapter readiness and keep launch approvals tied to the reviewed request and selected host.
- Review browser work against the loaded native page, with explicit approval before sharing page content.
- Check Team prerequisites and workspace isolation, then inspect each attempt's process output and report independently.

### Fleet & remote access

- Preserve enrolled worker data when changing server releases and retain terminal history for approved session launches.
- Preserve saved Jump Host preferences when opening an existing configuration.
- Verify access to a saved Jump Host from the browser and reject results if its configuration changes during verification.

### History & search

- Browse bounded native Audit records and identify gaps caused by age-based retention.

### Notes & files

- Read loaded native documents and Markdown through the connected server with bounded content access.

### Tools & integrations

- Review Tool Builder drafts in their native pane and keep trial, customization, and activation actions tied to the exact reviewed candidate.
- Review edits to loaded Music compositions, explicitly approve MIDI imports, and save projects and replacements atomically.
- Share bounded native score excerpts and inspect existing tool panels through their owned connections.

### Interface & accessibility

- Page through Projects in browser Settings and retain the selected workspace project while changing pages.
- Keep browser navigation, native panel selections, and recovery controls consistent with their current connection and records.
- Recover expired browser sign-ins in place and retain terminal state when a connection closes.

### Performance & reliability

- Bind native control requests to the current connection and process, and invalidate stale registrations after reconnects.
- Improve Linux server recovery checks and keep desktop-only credential review out of standalone Fleet builds.
- Reduce browser terminal repaint work while keeping resized terminal canvases current.
- Publish Cell download and changelog aliases while preserving existing update links.

## 4.2.7 - 2026-12-25 09:33 PST (Pacific)

### Workspaces & terminals

- Close a group of workspaces or all workspaces on a computer directly from the navigator menu.
- See live closing and failure counts while queued closes finish, including after dismissing Review Workspaces.
- Fix a crash when closing terminal previews in Review Workspaces, including the final review card.
- Preserve nested workspace split sizes and open the exact terminal selected from a host in the browser.

### Agents & automation

- Coordinate teams across enrolled private Linux hosts, with separate agent roles, dependencies, execution limits, and checked handoffs.
- Review team plans and follow their progress in the browser, or start a single agent or terminal directly from a selected host.

### Fleet & remote access

- Follow server installation progress and inspect the last completed stage when maintenance fails.
- Reinstall server software while preserving data, and preview repository cleanup before explicitly selecting folders for removal.
- Close managed sessions safely before remote software updates and keep maintenance available while sessions drain.

### History & search

- Keep the matching phrase visible in retained terminal history excerpts when surrounding output is unusually large.
- Preserve history selections, search positions, and output pagination while reloading or retrying offline.

### Notes & files

- Verify browser downloads against the selected note attachment and preserve keyboard focus when choosing patch files.

### Interface & accessibility

- Restore browser Projects settings and recover About and credential setup after server authority changes.
- Keep keyboard tab actions, row selections, and pagination controls aligned with the records currently shown.
- Hide retired commands from terminal-first command discovery.

### Performance & reliability

- Keep browser refreshes steady and prevent overlapping background requests from replacing newer results.
- Improve remote session recovery, resource monitoring, and validation of worker execution observations.
- Keep credential material out of native terminal launch checks.

## 4.2.6 - 2026-12-23 00:04 PST (Pacific)

### Workspaces & terminals

- Browse local and server-owned terminal sessions in Sessions, with host, agent, and attention filters.
- Open server-owned terminals in native workspaces and reconnect to the original execution after a disconnect.
- Keep confirmed stopped, exited, and failed session outcomes visible, and recover rejected launch drafts without losing retry details.
- Preserve completed sessions and saved command receipts during server maintenance and session retirement.

### Agents & automation

- Choose and review explicit model settings when creating a Definition in the browser Library.
- Use an optional coordination board alongside terminal sessions, with independent history pagination and posting drafts.
- Start new work in Sessions instead of legacy Rooms, routines, and workflow launchers.
- Improve browser session recovery and Codex access to the tools assigned to a run.
- Browse and search server-owned Memory in the native Library, with read-only records and clear connection and stale-data status.

### Fleet & remote access

- Let Agent Server hosts renew Codex credentials through their own AWS profiles, with organization-specific sign-in supplied separately.
- Sync and renew a selected local Codex credential profile when using Mac-managed credentials, and check adapter compatibility during host maintenance.
- Stop active Agent Server runs from Remote Hosts and see specific server sync blockers and worker maintenance failures.

### History & search

- Match whole ticket identifiers precisely, including copied ticket dashes; browser search uses this precision when supported by the server.
- Honor quoted phrases, multiple search words, and directory filters consistently in native history search, and rank direct task matches ahead of incidental mentions.
- Preserve file references during deeper transcript searches, identify incomplete result pages, and retry failed searches with the same query.

### Interface & accessibility

- Simplify Agent Server navigation and reveal record types, details, diagnostics, and maintenance controls when needed.
- Align browser page spacing and directory selectors with the surrounding workspace forms.
- Align disclosure sections and segmented controls consistently across macOS panels.
- Keep browser notices in a stable position and suppress brief connection-status flashes.

### Performance & reliability

- Reuse the SSH connection when opening Agent Server workspaces to reduce connection setup.
- Keep the newest coordination board response when reads overlap or hosts change.
- Refresh Agent Server browser assets reliably after upgrades and allow large asset downloads to continue while making progress.
- Validate workflow schemas and routine inputs before accepting orchestration state.
- Reject incompatible or mismatched remote session replies before caching them, and keep browser session selections tied to their original host.

## 4.2.5 - 2026-12-19 15:16 PST (Pacific)

### Agents & automation

- Create and edit execution Profiles in the browser Library, review changes before saving, and archive Profiles with a confirmation step.
- Re-pin Definition drafts to a reviewed Profile revision and inspect the changes before saving.
- Guide the first room setup in the browser when no room has been created yet.

### Fleet & remote access

- Check remote server software against this Cell app, update it from the host screen, and distinguish installed files from running service readiness.
- Keep remote host checks explicit, make Agent Server easier to find, and simplify the remote workspace launcher.

### Interface & accessibility

- Match the browser's default light theme and Cell branding to the native app, retain Dark and Solarized options, and improve navigation on narrow screens.
- Group release history into recurring product themes in the About window and public changelog.

## 4.2.4 - 2026-12-18 21:45 PST (Pacific)

### Agents & automation

- Attach reviewed Knowledge evidence to room submissions, manage owner-reviewed Memory context spaces, and preserve complete room message requests.
- Create disabled routines from reviewed workflows and create Library definitions from reviewed profiles.
- Open room creation from command search and preserve required notices in standalone Linux packages.

### Fleet & remote access

- Preserve remote terminal routing and verified history ownership through reconnects, and improve browser terminal paste, Delete, Ctrl, and Shift-Tab handling.

### History & search

- Search complete session transcripts, exclude internal approval reviews from history, and show session timestamps during workspace review.

### Notes & files

- Review retained unified patch artifacts and preview verified PNG note attachments in the browser.

### Performance & reliability

- Keep memory protection polling off the main thread so the desktop remains responsive.

## 4.2.3 - 2026-12-17 13:05 PST (Pacific)

### Workspaces & terminals

- Restore saved browser workspace layouts and split proportions in read-only sessions, explain when another viewer holds terminal input, and require a focused tab before splitting.
- Keep recorded output available when switching back from the screen view and improve discovery of retained history.

### Agents & automation

- Preserve verified routine firings when retrying the next page, clarify recorded task and run states, and show agent definition revisions in Usage.

### Notes & files

- Preview verified plain-text note attachments and keep directory filters, results, and page cursors consistent when a refresh fails.

### Interface & accessibility

- Open supported review forms from command search and keep legacy import destinations outside the source directory.

### Performance & reliability

- Reduce terminal stalls and excess CPU use during process tracking and stalled agent connections, and refresh outdated desktop agents after installation.

## 4.2.2 - 2026-12-16 23:55 PST (Pacific)

### Workspaces & terminals

- Reduce repeated work when refreshing Workspace Navigator cards, including split panes, session history, remote host labels, and scan cues.
- Handle colliding short directory labels and ignore invalid terminal timer readings.
- Warm upcoming Workspace Review previews in the background while preserving workspace attention state and terminal grid layout.

### Agents & automation

- Improve recovery when the browser routine inspector's worker or selected run changes, and bundle the Fleet service as an optimized build.
- Filter recorded worker usage by agent definition and limit browser search to tasks.

### Interface & accessibility

- Move the macOS permissions reminder out of the initial launch callback and avoid duplicate permission probes.

## 4.2.1 - 2026-12-16 05:45 PST (Pacific)

### Workspaces & terminals

- Filter the Navigator to active or inactive workspaces, configure activity categories and Ready lookback windows up to four weeks, and review only the filtered results.
- Wake saved terminals when reviewing restored workspaces, show loading and connection recovery in the preview, and keep Close unavailable until the preview has loaded.
- Keep reviewing workspaces while earlier closes finish, and close their terminal jobs more reliably.

### Agents & automation

- Inspect the recorded credential and budget decision for a selected run in the browser without exposing secrets or treating historical decisions as current permission.
- Keep browser room renames tied to the reviewed room and improve recovery when its context changes.

### History & search

- Speed up session history searches, including Unicode text, reduce repeated work when reading session titles, progress, and terminal activity, and prevent oversized text limits from crashing history cleanup.

### Performance & reliability

- Prevent a startup crash when Navigator activity loads while the workspace canvas is opening.
- Reduce temporary memory use while streaming agent events and recover missing enabled memory-protection helpers in the background.
- Show Linux dependency notices and reproduced build provenance in About, and keep the browser terminal codec aligned with the packaged server.
- Refresh bundled Fleet security dependencies and improve server-tool build caching and completed-test cleanup.

## 4.2.0 - 2026-12-15 06:22 PST (Pacific)

### Workspaces & terminals

- Restore saved browser workspace layouts, attach to ready terminals, search retained terminal output, and inspect saved terminal screens after reconnecting.
- Keep workspace navigation responsive during restore and refresh by deferring work for hidden panels.
- Offer Retry and Skip when a workspace review cannot confirm closure, and explain when stopped terminals may appear blank.

### Agents & automation

- Browse exact Agent Library revisions and edit saved personas with guarded recovery. Keep disabled entries visible for inspection without enabling execution.
- Review workflows and routines in Agents, inspect their recorded outcomes, and keep server-owned timers and alarms running while clients are disconnected. Create one-time alarms in Clock.
- Inspect reported checks for the selected run attempt in the browser, and inspect recorded credential bindings through the authenticated server API and CLI without exposing secrets.

### Fleet & remote access

- Add a standalone Linux server and CLI with worker-owned terminals, durable command recovery, and private connections between services.
- Search current server records, open verified artifact text, and inspect worker attention, resource usage, recovery details, and server provenance from the browser.

### History & search

- Keep history search responsive while transcript coverage is checked, and preserve readable panel buttons and icon-only layouts when the theme changes.
- Show matching session history when workspace search finds no workspace matches, and show session metadata matches without waiting for transcript search.

### Notes & files

- Create and edit server-backed Notes, browse attachments, search content, and review native archive imports before copying data.

### Tools & integrations

- Update the bundled Browser Bridge for current Chrome and Playwright MCP, and distinguish an available update from an update awaiting Reload in Chrome.

### Interface & accessibility

- Offer an optional Getting started tour with reviewed server-backed setup actions.
- Make browser clicks more reliable after scrolling and reject obscured targets. Improve phone detail drawers, pane selection, copying, and in-pane search.

### Performance & reliability

- Keep Slack workspace and sign-in origins user-approved, and strengthen release privacy checks.

## 4.1.2 - 2026-12-11 03:12 PST (Pacific)

### Fleet & remote access

- Group Fleet task history by status with search, and preserve the last verified execution status when a refresh fails.

### History & search

- Open sessions directly from history rows, the search bar, or recent searches. A single matching thread can launch directly, and combined workspaces select the correct terminal pane, including maximized splits.
- Scan recent searches with last-used times and individual removal. Keep the session you actually opened among saved matches, and show the menu immediately while launch targets are checked.
- Find sessions by ID or agent key, copy session IDs from row menus, choose results with the arrow keys and Return, and search older sessions from an empty result without losing your query or filters.
- Keep completed search results stable during background refreshes. Clear old results and show progress for new queries, explain session and thread counts, and keep linked children beneath their parent when sorting.
- Keep transcript searches and workspace refreshes responsive as history grows, and reuse transcript search results while the index is unchanged.
- Keep history rows readable in narrow panes with stacked metadata, a compact sort menu, and shorter filter labels.

### Performance & reliability

- Preserve existing settings, workspaces, and Fleet state through the Cell data-folder migration.

## 4.1.1 - 2026-12-10 03:04 PST (Pacific)

### Fleet & remote access

- Reconnect to saved AWS Pools through private Fargate connectors, and keep stale local certificates from blocking a verified connection.
- Recover expired AWS sign-in while setting up or reconnecting a pool, preserve saved deployments when metadata cannot load, and refresh unchanged pools without rebuilding their images.
- Start fresh in Fleet by archiving local tasks, drafts, results, and connection state while keeping project files and AWS infrastructure intact.
- Recreate missing result review worktrees and checkpoint previews from verified saved files, and keep retained operations tied to the worker image that ran them.
- Simplify the Fleet task sidebar and select AWS Pool by default for new tasks.
- Strengthen private pool recovery and cleanup, improve connector cost estimates, and verify app identity and source freshness before installation.
- Add Mac-side support for paired Fleet browsing, reviewed stop and cancellation requests, and task notifications.

### History & search

- Restore typing in session history search and open selected sessions immediately.

### Performance & reliability

- Reduce overhead when creating workspaces in quick succession.

## 4.1.0 - 2026-12-08 16:22 PST (Pacific)

### Fleet & remote access

- Keep AWS Fleet tasks in persistent shared tabs, with saved drafts, searchable task history, and a clear route back to submitted work.
- Read and copy completed task responses in the task panel, preview saved result files, and reopen downloaded results offline.
- Preserve cloud terminal output after a task finishes, and keep retained shells tied to their original task and worker.
- Improve task conversations, checkpoint recovery, and repository selection while protecting captured input from accidental changes or duplicate submission.
- Retain Fleet setup and connection drafts, show validation beside the affected fields, and resume preparation after recoverable failures.
- Guide older worker pools through private setup and tie repair actions to the configuration that was reviewed.

## 4.0.10 - 2026-12-07 01:08 PST (Pacific)

### Workspaces & terminals

- Stop hidden navigator polling, bound timeline drawing and retained caches, and avoid repeatedly copying workspace and directory data.
- Improve terminal EOF and shutdown handling, clipboard permission ordering, drag-and-drop recovery, and command metadata decoding.

### Fleet & remote access

- Bound remote process shutdown and diagnostic capture, preserve tunnel ownership when verification is inconclusive, and discard stale project checks.
- Respect the retry interval when cloud cost verification fails, and keep unavailable estimates explicit until verification succeeds.
- Batch worker status lookups while retaining each worker's task identity and ownership checks.
- Start eligible Fleet continuation actions with a three-second countdown, with the saved delay setting taking precedence.
- Require private connectivity before deploying new cloud worker pools, with an in-place recheck when setup is incomplete.
- Recover closed worker shells and stop expired shell requests from blocking later work, while preserving uncertain input without sending it again.

### Tools & integrations

- Cancel obsolete plugin actions, bound panel search results, preserve independently updated labels, and restore browser console clearing after process recovery.

### Performance & reliability

- Reduce launch and history stalls by deferring hidden views and moving audit retention, cleanup restoration, and history discovery off the main thread.

## 4.0.9 - 2026-12-06 03:09 PST (Pacific)

### Workspaces & terminals

- Keep collapsed inactive workspace groups from overlapping neighboring directory headings during updates and expansion.
- Give replacement terminal views fresh identities so remote previews can find them.

### Fleet & remote access

- Open new Fleet panels on AWS Pool and retain task history when switching pools.
- Retry failed or interrupted AWS tasks with their original instructions, reconnect older tasks to their original pool, and recover submissions whose acknowledgement was lost.
- Stream the live conversation and open the first worker shell directly.
- Make automatic continuation count elapsed time and expose the daily spending threshold in pool maintenance, with a $100 default for new pools.
- Prevent competing preparation paths and retain transfer progress across coordinator restarts and spending-threshold changes.
- Improve worker cancellation, recover full notification backlogs after coordinator restarts, and explain when a saved result cannot yet be verified. Recover worker shell operations after gateway timeouts and refresh worker information before sending the next shell request.

## 4.0.8 - 2026-12-05 07:53 PST (Pacific)

### Workspaces & terminals

- Add optional Stack Inactive Cards settings for Local Workspaces and Remote Hosts. Expand consecutive idle cards in place while keeping working, attention-needed, pinned, and selected workspaces visible.
- Keep workspace review responsive while stopping terminals with heavy output.

### Fleet & remote access

- Improve AWS worker readiness, repair, and task recovery flows.
- Keep remote tasks and result transfers moving across coordinator restarts and capacity limits.
- Update worker image security packages.

## 4.0.7 - 2026-12-03 20:03 PST (Pacific)

### Fleet & remote access

- Create a new task repository from its prompt without leaving the worker setup flow.
- Improve AWS worker authentication and support validated temporary credentials that omit an expiration time.
- Keep worker terminals available through task completion and retention, and open new shells after worker preparation.
- Improve worker result uploads, downloads, enrollment recovery, and failure reporting.

### Notes & files

- Keep the cursor in a note title while typing and saving inline edits.

## 4.0.6 - 2026-12-02 21:53 PST (Pacific)

### Workspaces & terminals

- Review workspaces with passive terminal previews, keep the ones you need, and confirm closure of finished sessions on Mac, iPhone, and iPad.
- Select the next workspace in its navigator group after closing a terminal, and improve terminal process cleanup and agent-session reliability.

### Fleet & remote access

- Improve AWS worker isolation, connection security, task progress, and recovery after interrupted setup or lost workers.
- Add editable daily AWS spending thresholds and improve cost estimates and historical spending reports.

### Notes & files

- Add a tabbed Note Editor with Markdown formatting, source editing, local version history, export, and more reliable draft recovery across devices.

### Tools & integrations

- Improve Studio precision and simulation behavior, and reduce repeated work during app builds.

### Interface & accessibility

- Make loading indicators, search, controls, status badges, and recovery screens more consistent and accessible across Mac panels.

## 4.0.5 - 2026-11-29 14:45 PST (Pacific)

### Agents & automation

- Add Supervisor rules, session monitoring, recovery history, and inline controls for recovering interrupted agent sessions and relieving host pressure.

### Fleet & remote access

- Recover saved AWS pools and interrupted image preparation, clarify readiness actions, keep background refresh quiet, and continue setup and task actions after a configurable countdown with visible execution progress.
- Improve agent, SSH, and jump-host reliability around cancellation, timeouts, connection cleanup, and bounded output.

### Notes & files

- Preserve more imported Notes content and Gemini session history, and report transcript read failures more clearly.
- Keep Markdown in its dedicated preview and register additional supported image formats as optional viewers.

### Tools & integrations

- Offer Build Steward 0.8.5 in App Plugins, with a Host column for local and remote builds, routing details, remote build-log output, and result-receipt paths.
- Improve Studio geometry and seam handling, drawing text layout and exact dashed strokes, terminal configuration validation, and build-resource provenance.

## 4.0.4 - 2026-11-28 18:51 PST (Pacific)

### Interface & accessibility

- Open About faster with a shorter release-note reel, and browse the full archive from the same window.

### Performance & reliability

- Keep Cell responsive while Fleet checks saved recovery records at startup and during attachment refresh.

## 4.0.3 - 2026-11-28 01:01 PST (Pacific)

### Fleet & remote access

- Set up or connect an AWS Pool from Fleet, track setup progress, recover expired AWS sign-ins, and see what is blocking a task before dispatch.
- Search Fleet logs, filter Activity by task, and compare two runs side by side. Activity keeps showing the last confirmed run state during reconnects.
- Review exact Fleet attempts, approvals, and verification receipts from paired Activity. Recover eligible tasks on another worker and review their saved Git changes in an isolated checkout.
- Use the Fleet sample project on this Mac or a provisioned worker, and check available capacity before choosing where to run.
- Pin and rename task tabs, reuse prompt templates, preview remote project folders, and reopen a task’s attached terminal.
- Repair stalled AWS Pool workers from Fleet, with improved automatic recovery during lease renewals and image updates.

### Performance & reliability

- Reduce processing overhead when opening and searching session history and when merging or exporting notes.

## 4.0.2 - 2026-11-27 11:12 PST (Pacific)

### Fleet & remote access

- Fix a loop where paired Mac workers repeatedly disconnected after the jump host accepted their connection.

## 4.0.1 - 2026-11-25 07:53 PST (Pacific)

### Fleet & remote access

- Browse, preview, and download project files from a Fleet task.
- See coordinator and computer capacity, active runs, and recent task actions in Fleet Activity. Open a computer in Desktops from the same view.
- Remove one or more projects from the Fleet list while keeping their workspaces and files. Restore them when needed.
- Keep the app responsive when a remote agent connection is torn down.

### Performance & reliability

- Reduce repeated work when loading Fleet activity and saved tabs, browsing session history, and refreshing workspace lists.

## 4.0.0 - 2026-11-25 00:38 PST (Pacific)

### Workspaces & terminals

- Open remote projects in the workspace canvas and get back to your saved dock workspace sooner at launch.

### Fleet & remote access

- Start Fleet tasks in a project directory on an enrolled computer. Follow them in shared activity and see launch errors and logs from the task tab.
- Open an existing Fleet agent terminal in a workspace panel so you can inspect or continue the session alongside your other work.
- Keep track of tasks on each computer during coordinator outages. See which computer owns a run, confirm stops after a lost connection, and recover queued prompts after reinstalling the computer’s Fleet runtime.
- Review runtime reinstalls and recover interrupted tool updates from Fleet maintenance. See which tasks or workspace files need attention before continuing.
- Keep saved prompts selectable and copyable. Cell saves new task drafts with the tab and can close a tab while stop or cleanup finishes.

### Tools & integrations

- Type directly into the spreadsheet search field again.

## 3.2.2 - 2026-11-22 13:25 PST (Pacific)

### Fleet & remote access

- See running and queued tasks in Fleet tabs, stop or cancel them in place, and reopen completed results after relaunching Cell.
- See why a computer cannot accept new tasks, recheck its readiness, and open the settings for the computer that needs attention.
- Keep Fleet drafts and attachments while choosing a project folder, and retry checks when the folder or computer changes.
- Review Fleet tool updates against the installed version, retry when active work clears, and repair the SSH terminal helper from Remote Hosts.
- Improve recovery of remote tasks and their results after a connection drops or a coordinator restarts.

## 3.2.1 - 2026-11-21 00:00 PST (Pacific)

### Workspaces & terminals

- Correct status updates for hidden terminals and explain where hidden terminals can be found.

### Fleet & remote access

- Work with Fleet projects by directory, keep conversation drafts and results through refreshes, and recover computer setup using current readiness checks.
- Improve directory suggestions, conversation search, and recovery when a setup phase or saved conversation is no longer available.

### Notes & files

- Preview saved PDFs, images, and office documents from your Mac in Cell Remote on iPhone and iPad, alongside Markdown, text, and HTML.
- Center document sheet search and add automatic fitting.
- Keep note drag handles active while reordering and show insertion positions.

## 3.2.0 - 2026-11-17 18:28 PST (Pacific)

### Workspaces & terminals

- Follow live sessions with optional summaries, message statistics, conversation previews, and Git history, with elapsed-time and last-update sorting.
- Clear stale navigator error badges when terminal state recovers, and improve responsiveness and reliability across shared app services.

### Fleet & remote access

- Set up Fleet with eligible agent defaults, verified Codex model access, and guided recovery for blocked sign-in, region selection, and earlier project preparation.
- Reopen saved Fleet work at its original run, review retained prompts and results through refreshes, and recover idle services and resolved worker interruptions.
- Improve Fleet terminal navigation and recovery, preserve workspace artifacts when conversation reads fail, and confirm destructive terminal actions before sending them.

### Notes & files

- Reorder notes with dedicated drag handles and a saved order, or move an older note into Today without changing its content or creation date.

### Tools & integrations

- Edit drawing text directly with a double-click, and follow image generation through queueing, approval waits, elapsed time, and actionable run failures.

### Interface & accessibility

- Improve keyboard navigation, VoiceOver labels, draft retention, and recovery across the browser, command palette, notes, projects, review panels, themes, and settings.

## 3.1.7 - 2026-11-16 04:30 PST (Pacific)

### Fleet & remote access

- Follow Fleet setup through a connected progress path showing completed steps, the current step, blockers, and verified readiness.
- Submit cloud tasks from the Fleet command line, follow their progress and approvals, review verified results, and share reviewed workflows with Cell.
- Improve Fleet setup and maintenance recovery, retain verified preparation and conversations across restarts, and preserve worker ownership and approvals through reconnects.

### History & search

- Browse conversation history with recorded event times, readable question replies, and a direct return from linked sessions.

### Performance & reliability

- Keep the navigator and Fleet more responsive during refreshes and identity checks, and preserve focus while editing plugin fields.

## 3.1.6 - 2026-11-13 21:43 PST (Pacific)

### Workspaces & terminals

- Choose how many workspace panes stay side by side before wrapping, with a new setting that defaults to eight panes.

### Agents & automation

- Preserve complete native agent replies, conversation recall, and checkpoints through recovery and pending session registration.

### Fleet & remote access

- Improve Fleet setup and approval recovery, retain current task progress, and continue accepted work when new dispatch is paused.
- Make Fleet stopping and lifecycle checks more reliable, preserve worker ownership across reboots, and bound cost inventory reads.

### Tools & integrations

- Improve native Kiro sign-in and Toolbox discovery, and isolate developer API authentication and event handling between connections.

## 3.1.5 - 2026-11-12 11:57 PST (Pacific)

### Workspaces & terminals

- Find panes with search, favorites, recents, and keyboard selection; save custom pane titles, protect panes from closing, and choose their display density.

### Agents & automation

- Start projects from launch, research, personal goal, and planner walkthrough templates, then refine their plans in chat.
- Improve project search, inline editing, timeline keyboard navigation, date dragging, undo and redo, and recovery after failed saves while preserving drafts and newer changes.
- Read saved Kiro conversations and workspace checkpoints, retain native token usage, and resolve Toolbox Kiro to its native executable.

### Fleet & remote access

- Add AWS execution pools to Fleet v2 as an experimental feature, with deployment controls, verified inputs, conversations, terminals, checkpoints, and result review.
- Improve Fleet setup, existing Codex adoption, native agent verification, cloud worker diagnostics, approval recovery, and task tracking while preserving saved work and credential ownership.

### History & search

- Search live sessions, filter timers, and copy visible session, goal, work, audit, Markdown, and timer summaries.

## 3.1.4 - 2026-11-10 17:28 PST (Pacific)

### Agents & automation

- Add an editable project portfolio and timeline, with larger goals, owners, dependencies, milestones, and undoable changes.
- Offer setup for more terminal agents, including Antigravity, ECA, Freebuff, and Hermes, with manual setup guidance for nanocoder, omp, qoder, and vtcode.
- Preserve agent model and prompt arguments during session restoration, while excluding authentication values from saved commands.

### Fleet & remote access

- Reuse verified existing host Codex for Fleet setup, and improve remote host, worker, and Fleet recovery while preserving project choices and continuing approved work.

### History & search

- Read verified OpenCode conversation history and resume selected native Kilo sessions.

### Notes & files

- Preserve Quick Note drafts and attachments when imports or handoffs fail, and retain sections when navigating linked Markdown.

### Interface & accessibility

- Make Quick Access more compact and open signal graphs with timestamped history.

### Performance & reliability

- Reduce startup work by loading Keyboard Map, Keyboard Shortcuts, and the Cell tour only when opened.

## 3.1.3 - 2026-11-10 06:53 PST (Pacific)

### Agents & automation

- Improve agent setup and session restoration, including saved Copilot and Gemini history and verified Goose and OpenCode sessions.

### Fleet & remote access

- Preserve literal model arguments and SSH connection drafts, and explain unavailable worker recovery.

### Interface & accessibility

- Give Cell flowing, pale internal compartments inspired by its workspace panes, with matching macOS, Cell Remote, and website icons.

## 3.1.2 - 2026-11-10 02:50 PST (Pacific)

### Fleet & remote access

- Retain older Fleet activity, keep progress readable during slow host operations, and recover unfinished computer setup from its original request.
- Simplify Fleet work discovery and offer reviewed cleanup of unused computer workspace pools.

### Notes & files

- Improve Notes sync consistency when an offline edit conflicts with a deletion.

### Interface & accessibility

- Give Cell a living-cell icon, keeping its muted blue, green, plum, and rust palette. Match Cell Remote's light, dark, and tinted appearances, and rename the wider Dock icon choice to Wide view.

### Performance & reliability

- Avoid repeated Quick Access layout and plugin-list rebuilding, and recover stale Memory Guardian registration when protection is enabled.

## 3.1.1 - 2026-11-09 09:56 PST (Pacific)

### Fleet & remote access

- Start Fleet work from a prompt, with an automatic project name when omitted. Prepare a computer before choosing a project, then register new projects on the prepared computer.
- Improve Fleet readiness and recovery: reuse verified provider configuration and existing Bedrock profiles, recognize prepared coordinators and equivalent checkout paths, and confirm task admission before reporting success.
- Show native progress and clearer recovery guidance throughout Fleet. Show required and available disk space in blocked setup reviews, refresh original setup status, and recover stale computer selections and saved reviews without repeating setup requests.
- Keep the selected SSH host header visible while scrolling its sessions and controls.

### History & search

- Make Audit Log recording coverage scrollable and collapsible, and open the correct workspace from an event.

### Notes & files

- Pin knowledge graph previews with a single click and open groups or categories with a double click. Hide note snippets that repeat the title.

### Tools & integrations

- Preserve execution columns in compact build lists and keep builds that bypass the queue visible to the build steward.

## 3.1.0 - 2026-11-08 04:12 PST (Pacific)

### Workspaces & terminals

- Add optional idle-terminal cleanup with configurable timeouts, keep-open exemptions, and optional saved drafts. Guard cleanup with fresh shell-only evidence and protect terminals that are in use.
- Move Workspace Launcher into Remote Hosts, preserving launcher drafts when switching sections and restoring existing launcher panes into the new location.
- Repair cyclic workspace folders during restore, retain duplicate-workspace recovery data, and count shared descendants once.

### Fleet & remote access

- Continue the original Fleet task or project after repairing its computer. Preserve preparation and configuration choices, restore coordinator state, and review bounded action and step diagnostics tied to the original work.

### History & search

- Add Audit Log to review durable workspace, terminal, agent, and remote-runtime events. Search metadata, filter by time and related work, and inspect recording coverage.

### Tools & integrations

- Make Marketing, Figma Recents, Outlook Triage, Slack Triage, and Zoom Triage panels opt in through Plugins. Preserve newer installed plugin packages when updating the app.
- Let repository plugins use the full panel width and share cached worktree metadata for checkout links. Recheck linked checkouts before opening their panels.

### Performance & reliability

- Keep Mermaid diagrams consistent while resizing, retire the Work Search panel, and strengthen build-cache and release-artifact verification.

## 3.0.0 - 2026-11-07 09:25 PST (Pacific)

### Workspaces & terminals

- Split every panel kind, opening a workspace beside panels that support only one instance. Reveal panel controls sooner and fit Quick Access to the current window width.

### Agents & automation

- View observed agent response waits, waits after tools, and tool durations in Activity, with trends by model, account, and region.

### Fleet & remote access

- Run Fleet through its independently reloadable Swift plugin. Start task drafts before choosing a computer, or start a project from a name and initial prompt. Review project configuration and sign-in changes, and resume saved preparation after repairs.
- Make Fleet startup and connection failures actionable, with bundled setup guidance and recovery that returns to the interrupted task.

### Notes & files

- Explore Knowledge topics in readable, collapsible trees. Review suggestions to consolidate topic aliases, preserve source evidence, and undo consolidation decisions.

### Interface & accessibility

- Cairn is now Cell. Update app menus, setup, bundled panels, and customer-facing text while retaining existing workspaces, preferences, credentials, and automatic updates.

### Performance & reliability

- Track swap usage and memory pressure in Signals, with alerts for sustained pressure. Refresh activity dashboards away from the main thread.
- Improve remote snapshot fitting, bounded transcript reads, Finder Open With registrations, and release artifact verification.

## 2.18.28 - 2026-11-05 17:15 PST (Pacific)

### Workspaces & terminals

- Improve computer preparation with reviewed setup, clearer prerequisite checks, and recovery that resumes interrupted work.
- Recover blocked computer resets, keep checkout drafts through setup repairs, and return to saved work when closing preparation.
- Reveal the current workspace in the navigator with Command-Shift-J.

### Agents & automation

- Open linked files from completed goals' findings and results.

### Fleet & remote access

- Open Fleet v2 from the View menu to run coding agents directly on SSH computers. Preserve project changes and agent sessions when transferring Fleet tasks between computers, with visible credential and sync status.
- Keep Fleet controls usable in narrow panels, preserve their accessibility, and restrict computer management to owner clients.

## 2.18.27 - 2026-11-02 18:03 PST (Pacific)

### Workspaces & terminals

- Keep new-work setup, project creation, and workspace selection inline, with clearer readiness guidance in narrow panels.
- Compact quick access with icons, shorter resource readings, and visible build counts.
- Reveal hidden panel headers after a sustained hover to avoid accidental interruptions.
- Restore the most recent workspace after closing a terminal, and reload its dock pane reliably.
- Prevent restored terminal statuses from sending a burst of old completion notifications after restart.

### Agents & automation

- Read, copy, and save completed goals' written findings alongside their linked files.
- Add computer storage maintenance controls and improve recovery after agent setup repairs.

### Fleet & remote access

- Repair interrupted workspace startup, preserve existing worker settings, and make recent service logs available during setup.
- Preserve individual Fleet controls for accessibility tools.

### Interface & accessibility

- Preserve the Cairn app icon when SVG rendering tools are unavailable.

## 2.18.26 - 2026-11-01 21:44 PST (Pacific)

### Workspaces & terminals

- Guide new work through computer selection, agent sign-in, project setup, and workspace readiness, with six starter projects.
- Preserve setup drafts and recover interrupted task, capacity, and workspace actions safely.
- Wrap crowded terminal panes into a scrollable grid while preserving terminal focus.
- Make session hover previews optional in workspace list settings.

### Agents & automation

- Simplify Goal Solver navigation, search, and folder creation while preserving drafts and graph position.

### Fleet & remote access

- Guide paired Mac build worker setup with clearer tool, storage, and signing checks.

### Notes & files

- Keep Knowledge page titles and reading navigation visible in compact panels.
- Improve Cairn Remote document reading, Goal Solver panels, and Notes and Knowledge updates.

## 2.18.25 - 2026-11-01 07:08 PST (Pacific)

### Performance & reliability

- Fix a startup crash that could prevent Cairn from opening after installing or updating.

## 2.18.24 - 2026-10-31 15:44 PDT (Pacific)

### Workspaces & terminals

- Customize the combined Quick Access pane while keeping automatic chat refreshes responsive.
- Create projects without workspace setup and get clearer guidance for checkouts saved on another computer.

### Agents & automation

- Keep goal work in persistent chats, preserve conversation names and participants, and improve task recovery.

### Fleet & remote access

- Improve remote build recovery and reclaim inactive worker caches safely.

### Notes & files

- Give the Knowledge graph more room to explore and improve note expansion on iPhone and iPad.

### Performance & reliability

- Monitor CPU, memory, storage, network traffic, and uptime for remote hosts.

## 2.18.23 - 2026-10-30 16:20 PDT (Pacific)

### Fleet & remote access

- Make targeted Fleet interruptions reject stale run and process identities before stopping an agent.

### Performance & reliability

- Reduce repeated build work, preserve compiler limits, and improve selected test routing to configured workers.

## 2.18.22 - 2026-10-30 00:40 PDT (Pacific)

### Workspaces & terminals

- Group remote workspaces by host and show compact navigator cards with task previews.
- Resolve terminal file links from the persistent shell's working directory.

### Agents & automation

- Preserve image attachments in Chat and improve progress and error reporting, agent package validation, and build queue visibility.

### Fleet & remote access

- Improve Fleet setup, saved task drafts, recovery guidance, and access to archived task history and verification results.

### Notes & files

- Add Back and Forward navigation in Knowledge, keep filters together, and preview notes and nested concepts beside the concept map.
- Make Notes easier to edit with a single click and improve links and keyboard handling in the editor.

### Tools & integrations

- Add a scoped goals overview and show compact commit ages in Git history maps.

## 2.18.21 - 2026-10-28 01:21 PDT (Pacific)

### Workspaces & terminals

- Update the terminal engine with fixes for split tabs, clipboard protection, window restoration, and terminal rendering.

### Fleet & remote access

- Clarify Fleet setup and keep its file pickers attached to the correct window.

### History & search

- Improve large session-history reading and memory search.

### Interface & accessibility

- Open clicked local file links directly in their associated app.

### Performance & reliability

- Show the running Cairn version, source revision, build age, and uptime in Signals.

## 2.18.20 - 2026-10-27 11:25 PDT (Pacific)

### Fleet & remote access

- Improve optional Fleet workspace recovery, preparation retries, checkpointing, and result review.

### Notes & files

- Animate completed Notes out of the list and respect Reduce Motion.

### Tools & integrations

- View build history and display plugin chart series with separate axes.
- Keep branch names and controls visible while scrolling commit maps, with clearer merge status and path counts.

### Interface & accessibility

- Turn connected displays off from Quick Access while keeping the desktop awake; restore brightness with keyboard or pointer input.

### Performance & reliability

- Monitor CPU pressure and network traffic with recent history, per-process readings, and adjustable bandwidth budgets.
- Reduce startup and About window layout work and improve build-cache reuse.

## 2.18.19 - 2026-10-25 19:16 PDT (Pacific)

### Workspaces & terminals

- Keep commit maps fitted to their panel when switching history views.

### Notes & files

- Exclude directories and files from treemap scans and adjust the scan cache limits.

### Tools & integrations

- Explore branch history with an interactive commit map, branch search, zoom, and commit details.
- Improve build-cache reuse and Video Editor module isolation.
- Update Cairn Friend to 0.1.75.

## 2.18.18 - 2026-10-25 09:40 PDT (Pacific)

### Notes & files

- Explore directory sizes with a cached treemap, including local folders and remote hosts, filters, and file details.
- Keep treemap navigation responsive and retain the current folder when refreshing a scan.

### Tools & integrations

- Improve Music Studio responsiveness and playback efficiency in dense projects.

### Performance & reliability

- Make build-cache reuse more reliable across worktrees and source changes.

## 2.18.17 - 2026-10-25 01:17 PDT (Pacific)

### Workspaces & terminals

- Improve responsiveness during terminal launches and agent recovery.

### Agents & automation

- Recover failed goal planning, show clearer errors, and give queued tasks a turn before retrying failures.
- Monitor goal progress and saved artifacts more clearly, and reuse compatible agent workers.
- Fix managed Pi agent launches and show resident agent errors correctly.

### Notes & files

- Open documents and Markdown previews in tabs, including multiple files at once, while preserving each document's position and unsaved work.
- Export the complete Notes database and reveal saved backups in Finder.
- Load paired iPhones more efficiently and recover Notes uploads after re-pairing.

### Tools & integrations

- Expand Music Studio with score notation and exports, MIDI import and export, retained recording takes, phrase comping, and project recovery.
- Follow score playback, link music editor views, and keep the timeline ruler visible while scrolling.
- Zoom the drum editor and click music fields to edit them without interrupting playback shortcuts.
- Fix microphone recording crashes in Music Studio.
- Update Cairn Friend to 0.1.74.

## 2.18.16 - 2026-10-24 06:57 PDT (Pacific)

### Tools & integrations

- Update Cairn Friend to 0.1.71.

## 2.18.15 - 2026-10-23 20:04 PDT (Pacific)

### Agents & automation

- Set up pi with guided Node installation, automatic discovery, sign-in, and model selection.
- Recover Goal Solver worker failures with bounded retries, visible diagnostics, and safer handling of older runtimes.

### Notes & files

- Receive clearer guidance for initial Notes setup and Keychain access.

### Tools & integrations

- Update Cairn Friend to 0.1.66.
- Install the tools needed for YouTube music imports with guided progress, cancellation, and automatic rechecking.

## 2.18.14 - 2026-10-23 01:25 PDT (Pacific)

### Agents & automation

- Arrange the Goal Solver dashboard with configurable summary, graph, work, and activity cards, and inspect evidence, worker progress, and recent history together.
- Start and stop the selected goal with clearer setup and readiness guidance, recover interrupted work, and reopen completed goals without disturbing other active goals.
- Control project learning and recall, save grounded session evidence to Knowledge, and review the impact of forgetting saved sources.
- Improve memory consent, source attribution, recall delivery, and recovery of interrupted forgetting.
- Receive faster Chat and Friend replies with local model prewarming and bounded response times.

### Fleet & remote access

- Strengthen remote workstation setup, resource limits, worker recovery, log reads, and authenticated jump connections.

### Tools & integrations

- Expand Friend conversation gestures, speech timing, walking, celebrations, and listening feedback, improve scene responsiveness, and provide updated downloads for all seven characters.
- Show active Music Studio tracks first with note previews and CPU usage, and clear stale meter readings when playback stops.
- Improve side-panel responsiveness, native module compatibility, and build progress reporting. Install Build Steward 0.6.15 for remote jobs and clearer build admission controls.

### Performance & reliability

- Sort resource monitor tables, adjust window layouts inline, and open signal details beside the workspace.

## 2.18.13 - 2026-10-21 22:20 PDT (Pacific)

### Agents & automation

- Plan and run Goal Solver projects in a native pane, with outcome-based goals, evidence graphs, timeline replay, and recovery of interrupted work.
- Run selected Chat tasks from scheduled reviews, and route bounded Chat and Friend conversations through local models.

### Fleet & remote access

- Discover enrolled workstations and their execution profiles, recover interrupted worker preparation and transfers, and view desktop previews through MCP.
- Strengthen native worker cancellation, restart recovery, and build-cache consistency.

### Notes & files

- Research in a native pane and save cited findings to Knowledge.
- Improve side-panel responsiveness and explain Knowledge account failures and recovery.

### Tools & integrations

- Add images and files to Friend conversations, show sent messages immediately, and improve conversational expressions, speech, gestures, clothing controls, and courtyard, lakeside, and woodland scenery.

## 2.18.12 - 2026-10-20 13:48 PDT (Pacific)

### Workspaces & terminals

- Improve portable workspace transfer validation, checkpoint recovery, and safe handling of changed source files.

### Notes & files

- Preserve forgotten session-evidence boundaries in Knowledge and recover large Standing Agent snapshots within response limits.

### Tools & integrations

- Keep Friend responsive while orbiting the camera, with continuous movement, improved listening reactions, calibrated environment lighting, and shared gestures for weighing options and expressing uncertainty.
- Copy Friend reply diagnostics, including the current error and identifiers needed to investigate an interrupted reply.

### Performance & reliability

- Reduce navigator, session-history, resource-history, and Notes synchronization stalls.
- Strengthen build-cache validation and artifact replacement so failed builds preserve previously accepted resources.

## 2.18.11 - 2026-10-19 21:24 PDT (Pacific)

### Workspaces & terminals

- Move a live terminal split into a new workspace while preserving its session, working directory, and remote execution target.

### Fleet & remote access

- Take control of live remote desktops with keyboard and pointer input, with more reliable SSH startup, retries, and display visibility.
- Copy remote desktop diagnostics or collect them through Cairn's developer API, including connection and frame status without credentials, screenshots, or typed input.

### History & search

- Preview a workspace's recent session history by hovering over its navigator entry, with the latest reply kept in view.
- Browse session prompts and inspect conversations and tool activity more easily; reduce history reload and startup stalls.

### Notes & files

- Preserve portable session evidence in Knowledge with scoped provenance, synchronization checks, and removal of forgotten evidence from stored archives.
- Start new quick notes with focus in the title, and improve release privacy checks while preserving existing stored memory scope identities.

### Tools & integrations

- Install optional tools from a signed catalog in Plugins, with download progress, cancellation, and verified packages.
- Expand Friend with downloadable character libraries, photographic environments, imported rigs and recordings, wardrobe and pose controls, and more natural expressions and gestures.
- Add opt-in local Friend extensions, improve character loading and avatar startup reliability, and orbit around a selected scene surface with Command-drag.

## 2.18.10 - 2026-10-18 07:07 PDT (Pacific)

### Workspaces & terminals

- Improve workstation terminal restoration and readiness checks, resume desktop viewing when it becomes visible, and reduce overhead when receiving full-width desktop frames.

### Agents & automation

- Show observed web activity and reply links when using a web-capable Cairn Chat agent, with clearer setup errors and reply retries.

### Tools & integrations

- Add downloadable natural English voices to Friend, with on-device speech, voice previews, adjustable pace and volume, replay, and pause/resume controls.
- Improve Friend's full-person rendering with seven character choices, portrait framing, camera controls, and restrained expressions and gestures that respond to the conversation.
- Export Friend conversations as compact HTML fragments, plain text, or JSON; select individual messages for export and print saved conversations.
- Preserve drafts, search conversations, adjust transcript text size, and keep reading position while replies arrive.
- Improve saved-memory controls with source details, save confirmations, visibility into facts selected for replies, and confirmation before edits that clear a conversation.

## 2.18.9 - 2026-10-18 02:42 PDT (Pacific)

### Fleet & remote access

- Improve persistent workstation setup, contained workspace preparation, and reviewed team placement within the existing engine budget. Keep managed workstation terminals in their prepared checkout.
- Add optional secure iPhone screen synchronization with reconnect recovery and SSH fallback.

### Tools & integrations

- Add Friend, a native companion panel with selectable characters, Chat-powered replies, and facial animation synchronized with speech.
- Expand Music Studio with downloadable SoundFont instruments and drum kits, instrument matching, editable recovered drum hits, and selectable audio rebuild ranges.
- Fix intermittent browser profile deletion failures and cancellation errors in agent requests.

### Performance & reliability

- Recover automatically from sustained memory pressure while preserving active work.

## 2.18.8 - 2026-10-17 08:25 PDT (Pacific)

### Agents & automation

- Strengthen agent-room recovery, queued workflow confirmation, and remote workstation setup.

### Fleet & remote access

- Simplify iPhone note capture and improve mobile terminal and connection recovery.

### History & search

- Improve session history search, workspace selection, and focused window placement.

### Notes & files

- Improve Notes ordering and calendar refresh while preserving editor identity and drafts.

### Tools & integrations

- Keep Music playback responsive during long audio rebuilds, preserve audio across clip splits, and improve output-device recovery and keyboard transport controls.
- Refine Video, Drawing, and Studio editing, including grouped duplicates, inherited materials, and compact workspace controls.

## 2.18.7 - 2026-10-16 15:30 PDT (Pacific)

### Workspaces & terminals

- Reuse agent workspaces for the same directory and improve mobile workspace recovery when a connection stalls.

### Tools & integrations

- Keep Music, Video, and Studio edits and exports attached to the project that started them, with smoother timeline and editing controls.
- Expand native browser document actions and improve recovery for queued work.

### Interface & accessibility

- Follow the Mac's light or dark appearance and refresh native panel styling when the system theme changes.

### Performance & reliability

- Improve panel, chat, Notes, Knowledge, and diagnostic performance while preserving drafts and session ownership.

## 2.18.6 - 2026-10-15 15:26 PDT (Pacific)

### Notes & files

- Preserve saved links and commands in Knowledge pages, improve source grounding, and keep incremental updates scoped to selected originals.
- Improve Knowledge repair benchmarks and separate reviews of subject support and parent relationships.

### Tools & integrations

- Add docked 3D Studio workspaces with shaded mesh editing, dimensioned primitives, and viewport navigation.
- Edit 3D transforms with rotation and scale gizmos and animation curves, with rendered frames aligned to the viewport.
- Reconstruct audio excerpts as editable instrument tracks and separate selected clips into aligned audio stems in Music Studio.
- Detect clip tempo, slice audio at transients, and reverse or normalize selected audio clips.
- Improve Music Studio timeline navigation, drag controls, and keyboard command availability.
- Open Cairn video, studio, sketch, and backup packages directly from Finder.

### Interface & accessibility

- Keep window manager controls usable in compact rows.

## 2.18.5 - 2026-10-15 00:49 PDT (Pacific)

### Workspaces & terminals

- Improve protected clipboard pastes, session binding, navigator refreshes, and worktree cleanup.

### Agents & automation

- Add a Marketing content workflow and tools for reviewing process improvements.

### History & search

- Browse session history by complete calendar days and reveal sessions in their workspaces.

### Notes & files

- Improve Knowledge sync recovery and compressed archive compatibility with iOS.
- Improve Knowledge subject consolidation and grounding, with tools for auditing the complete store.

### Tools & integrations

- Add Clock timers and alarms, with countdowns and timer controls in Quick Access.
- Add Music Studio with audio recording, MIDI editing, mixing, and shared agent commands.
- Add a native video editor with timeline editing, effects, keyframes, and recovery history.
- Add Cairn Studio for vector drawing, 3D scenes, animation, and compositing.
- Add browser extensions owned by each browser profile.
- Improve drawing gradient fills, SVG import, compound contours, and responsive appearance editing.

## 2.18.4 - 2026-10-14 00:25 PDT (Pacific)

### Workspaces & terminals

- Remove legacy terminal display links involved in freezes when displays change.
- Handle terminal transport shutdown without crashing the app.
- Group split workspace terminals by directory and host, with clearer session activity and keyboard selection.

### Fleet & remote access

- Improve remote frame delivery and mobile reconnection identity validation.

### Tools & integrations

- Preserve drawing geometry through rotation, shear, scaling, resizing, clipboard operations, and SVG export.
- Add native layer mask painting and keep queued brush strokes tied to their original drawing context.

## 2.18.3 - 2026-10-13 12:06 PDT (Pacific)

### Agents & automation

- Browse, back up, disable, and restore installed agent skills; create selective portable backups with reviewed restoration.

### Fleet & remote access

- Improve remote host recovery and terminal delivery, including reconnect behavior for Cairn Remote.

### History & search

- Improve session history with transcript search, quick filters, daily navigation, follow-up signals, and saved personal reviews.

### Notes & files

- Connect the Knowledge map and reading view, improve Slack research recovery, and keep project plans in dedicated dock panels.

### Tools & integrations

- Add a native Document Editor with layers, artboards, vector paths, text, images, brushes, masks, reusable components, and PNG, PDF, and SVG export.
- Preserve drawing history, recover unsaved edits, and review agent-generated images before inserting them into a drawing.
- Build and customize local tools with configured agents, verified candidate versions, and retained accepted versions.

### Interface & accessibility

- Fit Quick Access and Signals into narrow panels, add Lock Now, and improve control accessibility.

### Performance & reliability

- Reduce Dock layout stalls and improve hang diagnostics; keep terminal focus clicks from reaching mouse-reporting applications.
- Improve voice permissions, workspace organization, background About scrolling, and build queue progress.

## 2.18.2 - 2026-10-11 07:04 PDT (Pacific)

### Agents & automation

- Preserve chat context, reject placeholder replies, and deliver durable pi subagent updates to the originating conversation.
- Add daily and weekly workspace reviews with cited session evidence, saved decisions, lessons, experiments, and exploration questions.
- Track project goals, progress, deadlines, and host readiness from a native project view.

### Fleet & remote access

- Continue worker conversations from cached remote sessions, load diffs on demand, and bind merges to the reviewed revision.
- Inspect Linux agent desktops from a native fleet viewer.

### Notes & files

- Organize Knowledge automatically with configured agents while preserving complete originals, source citations, and processing history.
- Improve shared host recovery and preserve complete Knowledge transfers across reconnects.

### Interface & accessibility

- Add native voice input for chat messages, thread replies, and terminal text, with recoverable drafts, reliable permission handling, and protection against delayed send results.

### Performance & reliability

- Reduce launch stalls by preparing symbol resources in the background and deferring tooltip setup.

## 2.18.1 - 2026-10-10 18:11 PDT (Pacific)

### Agents & automation

- Queue chat follow-ups until the current response finishes, including chats with long histories.
- Add configurable, bounded turn routing that selects available runtimes and preserves explicit agent choices.
- Discover and run governed Cairn commands from native chats, retaining uncertain outcomes for review.
- Select past sessions for Spaces, let admitted agents cite selected turns, and show owners retrieval history.
- Promote reviewed room memories into Spaces, inspect saved copies, and remove access to promoted memories.

### Fleet & remote access

- Strengthen remote team preparation with pinned coordinator routes, reviewed peer enrollment, and return-route checks before worker activation.

### Notes & files

- Apply Notes changes without reloading the full collection and move note reads and updates off the main actor.
- Add structured Records to Knowledge with typed fields, linked collections, reviewed changes, and Space access controls.

## 2.18.0 - 2026-10-10 01:45 PDT (Pacific)

### Workspaces & terminals

- Preserve live workspace directories, session diffs, and active history summaries, including repositories with spaces in their paths.

### Agents & automation

- Draft reviewed engineering teams from a chat, place work across enrolled computers, and choose a coordinator using measured availability.
- Transfer verified source into managed workspaces, follow dependent handoffs, retry independent work, and review results before integration.
- Keep response details hidden by default with a separate saved setting. “Work connected” explains the chat/work link; error codes appear with details, and useful errors retain their time and expire.
- Distinguish Pi process failures from response-reader failures, retaining bounded diagnostics in the run result.
- Preserve completed chat replies in progress after reopening or reusing a session, and keep an older reply from satisfying a newer attempt.

### Fleet & remote access

- Recover remote work after login, network return, offline wake, or host retirement, with saved execution files to follow progress.

### Notes & files

- Configure owned Knowledge Spaces and give admitted agents access to reviewed Library memories, scoped originals, and their graph connections through existing access controls.
- Browse clearer Knowledge groups, categories, original notes, and connections, including a note-links lens and more complete agent retrieval.
- Grow Quick Note after layout to avoid reentrant resizing, and keep web document accessibility reads on the main actor.
- Improve Notes exports, attachment Undo, document pagination, Markdown history, and heading anchors.

### Tools & integrations

- Handle mixed-case browser permission hosts, literal local-file path characters, searches, and screenshot history across fragment navigation.
- Improve shortcut searches and selection, accessible chart values, spreadsheet row/column selection, and long CSV records.

### Performance & reliability

- Strengthen test selection, installation promotion validation, incremental module handling, and bundled plugin recovery.

## 2.17.0 - 2026-10-08 12:20 PDT (Pacific)

### Workspaces & terminals

- See compact build details and workspace glance labels, and restore saved single-pane terminals reliably.
- Use arrow keys to move between workspace tabs in the web client.

### Fleet & remote access

- Improve remote worker mission checks, evidence handling, and bounded lock waits.

### Notes & files

- Explore Knowledge concepts with clearer category groups, connections to published pages, original-source context, and visit history. Agents can search original notes and retrieve published page links.

### Tools & integrations

- Capture browser screenshots at selected sizes, save comparison PNGs, and adjust color tolerance.
- Manage watched browser assets and overrides in the native Inspector, including source details and filtering.

## 2.16.9 - 2026-10-07 18:44 PDT (Pacific)

### Workspaces & terminals

- Keep chat turns recoverable, stream Pi activity to the terminal, and close the selected pane with Command-W.

### Notes & files

- Browse Knowledge pages and concepts together, preserve your browsing scope, and filter source activity with saved custom date ranges.
- Save and close inline Notes with Shift-Return, prevent Quick Note clipping, and improve attachment filename validation.
- Open file and document references from chats and Notes, remember recent viewer files, and recover Markdown tables separated by blank lines.

### Tools & integrations

- Capture browser screenshots, compare them with saved baselines at the current or saved size, and rotate responsive viewport presets.
- Show build summaries and process details in Signals, and make clicks reliable across its rows and columns.

## 2.16.8 - 2026-10-06 23:19 PDT (Pacific)

### Workspaces & terminals

- Keep workspace menus reliable by moving existing menu items instead of copying them.

### Agents & automation

- Restore scheduled chats and show where each scheduled message will be sent.

### Fleet & remote access

- Improve remote workspace launch acknowledgements and recovery of interrupted worker preparation.

### Notes & files

- Explore Knowledge with a complete map, directed connections, compact page and source tables, and a single Back trail.

### Tools & integrations

- Keep browser asset overrides across relaunches, with individual controls for enabling saved overrides.
- Inspect and compare browser resource timings, block selected requests, and configure consented proxy routing per profile.

## 2.16.7 - 2026-10-05 11:47 PDT (Pacific)

### Agents & automation

- Promote Agent Hooks to its own settings section and clean up relative URL display.

### Notes & files

- Catch Knowledge up faster with timed, bounded parallel workers that preserve explicit intent across directory changes.
- Preview spreadsheets and rich documents inline alongside existing document types.
- Improve Notes date handling, quick-entry shortcuts, and link-click delivery to the native title.

### Tools & integrations

- Default the browser agent control to on, and smooth out the web browser tab strip with rounded bezel buttons.

### Interface & accessibility

- Refresh model rates and flag partial costs so usage reads accurately.

## 2.16.6 - 2026-10-05 05:19 PDT (Pacific)

### Fleet & remote access

- Preserve remote workspaces and terminal layouts through SSH reconnects, and improve chat recovery diagnostics.

### History & search

- Keep work-search results readable when saved timestamps require precision rounding.

### Notes & files

- Search and read original Knowledge sources before analysis finishes, with clearer processing status and citations.
- Explore Knowledge connections through searchable collection maps, discoveries, and original source evidence.
- Speed up large Knowledge updates, organize routine task imports, and improve transfers to paired devices.

### Tools & integrations

- Add docked browser developer tools, an interactive console, browser identity controls, and an Outlook web client.
- Create browser panes in the background and let authorized agents read page content through native document access.

## 2.16.5 - 2026-10-04 14:18 PDT (Pacific)

### Notes & files

- Show Knowledge update stages, batch sizes, elapsed time, and response progress.
- Recover Knowledge updates automatically with smaller batches after timeouts or invalid responses.
- Tighten Notes list spacing and make Tab move from the title to the body, then save and close the note.

## 2.16.4 - 2026-10-03 23:52 PDT (Pacific)

### Workspaces & terminals

- Support native Codex question forms and saved terminal screen history for connected mobile clients.

### Agents & automation

- Improve chat send ownership, draft recovery, and local responses.

### Notes & files

- Maintain Knowledge from Notes automatically, with clearer source choices, workspace discovery, and maintenance status.
- Keep Knowledge usable in small panes and preserve corrections during maintenance.

### Interface & accessibility

- Show release dates and times in Pacific time in the About changelog and published release notes, including recovered times for past releases.

## 2.16.3 - 2026-10-03 22:01 PDT (Pacific)

### Agents & automation

- Keep chat messages attached to their original conversation and recover drafts when a send is rejected.

### Notes & files

- Keep Knowledge in a dedicated workspace pane with Chief of Staff as the default assistant.
- Prepare Notes work in the background and dismiss expanded notes by clicking outside them.
- Open PDFs and images directly in Cairn and keep browser tab close controls visible.
- Add an iOS Home Screen widget for recent notes and make note creation consistently available.
- Improve iOS Notes responsiveness, terminal font controls, and access to Knowledge and Document Viewer.

### Interface & accessibility

- Schedule Stay Awake for selected days and times.

### Performance & reliability

- Improve large agent launches, workspace recovery, remote cleanup, and memory protection setup.

## 2.16.2 - 2026-10-03 02:01 PDT (Pacific)

### Notes & files

- Add a Knowledge library with source citations, connections, corrections, and Markdown export.
- Open and mark up PDFs and images in the native Document Viewer.
- Expand Mermaid diagrams into a separate window with pan and zoom, and scroll smoothly over inline diagrams.
- Choose where new Markdown previews open from workspaces and Notes.

### Interface & accessibility

- Show clearer UI Automation permission guidance.
- Move Stay Awake and Walk-Away Lock into the Cairn application menu.
- Improve About window scrolling and percussion, and fix command-line configuration parsing.

### Performance & reliability

- Add memory protection controls and guidance for reducing memory pressure.

## 2.16.1 - 2026-10-02 21:59 PDT (Pacific)

### Agents & automation

- Switch between chats in place and use one creation flow for new chats and missions.
- Preserve your reading position when resizing a chat.
- Improve agent package updates, routine shutdown, and session history recovery.

### Fleet & remote access

- Strengthen remote connection handling, clipboard delivery, and window lifecycle reliability.

### Notes & files

- Render Mermaid diagrams, GitHub alerts, and emoji shortcodes in Markdown previews.
- Improve Markdown outline navigation and links to headings.
- Make local file paths in Notes clickable.

### Interface & accessibility

- Keep the About changelog within its window and add a percussion finale.

## 2.16.0 - 2026-10-02 14:10 PDT (Pacific)

### Workspaces & terminals

- Add blank pane chrome and reclaim title bar space.
- Restore live sessions after a reboot while preserving the selected Codex account.

### Fleet & remote access

- Improve remote connection recovery, panel focus, and action delivery.

### History & search

- Improve History, Search, command shortcuts, and draft recovery.

### Notes & files

- Find text in Notes and native plugin panels, and adjust Notes text size and compact headers.
- Fix intermittent Notes click failures and lost local agent requests.

### Tools & integrations

- Add a Web Browser panel with tabs, separate profiles, private browsing, bookmarks, history, downloads, and site permissions.
- Guide panel setup from first use to the first result, including Figma, account panels, First Mate, and Poteto Mode.
- Strengthen browser, plugin, and saved-layout reliability.

## 2.15.7 - 2026-10-01 18:55 PDT (Pacific)

### Workspaces & terminals

- Keep pinned panels in sync when workspace folders or navigator selections change.
- Add a Dock auto-hide toggle and double-click pane title bars to zoom.

### Agents & automation

- Group Agent Overview cards, add visit history, and open the exact remote workspace.
- Add local health checks and event automations.

### Notes & files

- Preserve typing during Notes autosave and restore native Cut, Copy, Paste, and Return behavior.

### Tools & integrations

- Load Git history progressively and cache project activity for faster navigation.

### Interface & accessibility

- Add consistent visual cues to workspaces and Notes, with controls to adjust them and filter Notes.
- Add Screen Recording access to System Permissions and simplify the Help menu.

## 2.15.6 - 2026-10-01 10:42 PDT (Pacific)

### Workspaces & terminals

- Let dock panels shrink vertically to their title bars.
- Clarify when phone push notifications are unavailable.

### Agents & automation

- Add Agent Overview for local and remote sessions, with direct navigation to active work.
- Simplify morning summary schedules with local time zones and a Run Now action.

### Fleet & remote access

- Improve connection checks and remote terminal repair.

### Notes & files

- Support double-click title editing and links in expanded Notes titles.
- Add read-only Notes tools and worker job controls for connected agents.

### Interface & accessibility

- Reorganize macOS menus around workspaces and expand the guided Tour of Cairn.

### Performance & reliability

- Reduce transcript memory use and redundant workspace updates.

## 2.15.5 - 2026-10-01 01:50 PDT (Pacific)

### Notes & files

- Add file navigation history to Markdown previews.
- Fix paste in the native Notes editor.

### Interface & accessibility

- Improve the About window's scrolling and layout.

### Performance & reliability

- Fix an About window timer that could keep running after the window closed.

## 2.15.4 - 2026-09-30 16:41 PDT (Pacific)

### Agents & automation

- Add scheduled Chat reports for todos.

### Fleet & remote access

- Fix a crash when scanning a worker invite QR code with a macOS camera.

### Notes & files

- Add diagnostics for markdown preview opening and panel closing.

## 2.15.3 - 2026-09-30 13:33 PDT (Pacific)

### Workspaces & terminals

- Improve changelog scrolling, navigator focus, and terminal Shift-drag guidance.

### Agents & automation

- Keep room replies in order and capture Pi answers reliably.
- Respect the configured Codex launcher when forking a session and allow cancellation during merged worktree cleanup.

### Fleet & remote access

- Fix camera permission requests in signed Cairn builds so Become a Worker can appear in macOS Camera settings.

### Notes & files

- Improve Notes editing, selection, and keyboard focus.

## 2.15.2 - 2026-09-30 11:43 PDT (Pacific)

### Fleet & remote access

- Add camera permission guidance to Become a Worker and macOS Permissions, with a shortcut to Camera settings.
- Open Sharing settings directly when setting up Remote Login.
- Fix worker enrollment when the Mac's SSH host key file is unavailable.

## 2.15.1 - 2026-09-30 09:05 PDT (Pacific)

### Notes & files

- Add clickable links to Notes and a todo review trigger template.

### Tools & integrations

- Improve reliability of bundled plugin panels and remote panels.

### Interface & accessibility

- Keep automatic update preferences across launches.
- Make Settings searchable by section and improve matching for translated controls.
- Improve setup tour navigation, smaller diff review windows, and accessibility in the terminal sidebar and split view.
- Make the New Tab Group host menu easier to find and confirm completed macOS permission setup.

### Performance & reliability

- Speed up workspace navigation, worktree status checks, and Notes syncing.

## 2.15.0 - 2026-09-30 03:28 PDT (Pacific)

### Agents & automation

- Show task requests and outcomes in the Tasks list and Claude tool activity during long room runs.

### Fleet & remote access

- Pair a Mac as a build worker and run isolated build jobs through the worker fleet.
- Show cloud server rooms in Remote Hosts and let you attach remote sessions to a workspace.
- Connect to remote Macs and improve Remote Hosts with passwordless SSH guidance, a forget-host action, and private web previews.

### Tools & integrations

- Add Git History and Session Digest panels for reviewing repository changes and recent sessions.
- Let Web Preview open local HTML files while preserving normal browser handling for web links.

### Interface & accessibility

- Add automatic update preferences to Settings.
- Make the command palette faster and improve matching, result layout, and empty states.
- Refine panel and plugin styling, terminal tab controls, and accessibility behavior for reduced motion and transparency.

### Performance & reliability

- Fix recent main-thread hangs and improve workspace, plugin, and remote-session reliability.
- Speed up app builds and bundled plugin assembly.

## 2.14.0 - 2026-09-28 16:42 PDT (Pacific)

### Workspaces & terminals

- Save workspace state away from the main thread and preserve the latest state when quitting.

### Agents & automation

- Recover external-agent launches when a saved room has stale host or runtime settings.

### Notes & files

- Add Settings controls for Markdown and HTML file associations, and open HTML files from Finder in Web Preview.
- Keep Notes title rows steady when expanded while showing the complete title inside the note.

### Tools & integrations

- Let Build Steward, Worktree Manager, and Unlazy Progress panes stay pinned to a directory while you switch workspaces.

### Interface & accessibility

- Add Help > Tour of Cairn, a guided introduction to workspaces, panels, agents, shortcuts, and themes.
- Offer Walk-Away Lock PIN setup during first run and move lock controls into the Devices menu.
- Refresh the stones icon with mineral colors and let you choose a close-up or landscape Dock icon.
- Make the About window resizable and add a link to browse release notes online.

## 2.13.7 - 2026-09-28 09:18 PDT (Pacific)

### Workspaces & terminals

- Add display modes for the Pane Library menu and switcher, with adaptive columns in the pane switcher.
- Prevent malformed terminal status timestamps from crashing Cairn.

### Agents & automation

- Keep repeat Chief of Staff missions working when a room reuses workspace references.

### Fleet & remote access

- Speed up Unlazy directory loading and keep remote workspace switches responsive under heavy terminal output.
- Keep remote panel actions consistent across retries and disconnects.

### History & search

- Render images in Session History and pin the timeline axis.

### Notes & files

- Move the Notes view mode picker into the overflow menu and make Notes cards single-open.

### Tools & integrations

- Add Per Worktree build mode, a worktree column in Build Steward lists, and optional low-impact scheduling for queued builds.
- Replace the Worktree Manager linked-workspaces section with inline activity counts.
- Show progress and clearer results when merging worktrees.
- Center the plugin loading indicator and clarify Agent Updates history.
- Let Daily Triage retry after a cancelled connection and prevent disconnected accounts from restoring stale credentials or results.

### Interface & accessibility

- Recolor the Cairn stones icon from terracotta to cool-neutral grey.
- Unify native panels around the Resource Monitor style and add an app icon watermark to About and First Run backgrounds.
- Show Bedrock account usage in the Activity dashboard.
- Restore Keyboard Map and All Keyboard Shortcuts menu setup.

### Performance & reliability

- Automatically respond to build overload while preserving saved build ordering and settings.
- Fall back to local helper builds when the remote worker is unavailable, and offload Linux Zig helpers through verified worker artifacts.

## 2.13.6 - 2026-09-27 20:04 PDT (Pacific)

### Agents & automation

- Tighten chat diagnostics, credential selection, and dispatch progress handling.

### Fleet & remote access

- Improve First Mate permission links and approval handling, and record linked reviewer results from fleet events.
- Prevent repeated remote panel mutations when concurrent action retries arrive.

### History & search

- Expand Session History with a timeline and conversation view for investigating earlier sessions.

### Notes & files

- Add a Markdown Preview dock panel and support opening Markdown files in Cairn.

### Tools & integrations

- Move plugins and agent hooks into Library, and simplify the macOS menu and Settings navigation.
- Add native daily triage panels for Slack, Outlook, Zoom, and Figma, plus a Build Shelf for local app bundles.
- Improve Build Steward queue controls, scheduling, status reporting, and memory use.

### Performance & reliability

- Improve release build reliability and macOS test coverage.

## 2.13.5 - 2026-09-27 10:15 PDT (Pacific)

### Workspaces & terminals

- Add workspace runtime controls and evidence-backed checks for agent tasks and reviews.
- Resolve relative file links from terminal output and reduce memory retained by agent event streams.

### Fleet & remote access

- Add a fleet view for Herdr hosts, a guided Bedrock launch flow, and First Mate briefings with fleet health and review previews.

### Notes & files

- Preserve Notes drafts during reloads, clarify calendar labels, and show more worktrees in the workspace manager.

### Tools & integrations

- Expand the bundled plugin library with task, build, system, web, and agent panels, plus catalog categories and filters.

### Interface & accessibility

- Refresh app icons and simplify the About header.

## 2.13.4 - 2026-09-26 16:04 PDT (Pacific)

### History & search

- Make session history refreshes and live session lookups more efficient.

### Notes & files

- Improve Notes dock editing, keyboard shortcuts, and activity indicator layout.
- Fix Notes sync retention and move search hashing off the main thread.

### Performance & reliability

- Reduce memory retained by inactive session history and Agent Rooms.

## 2.13.3 - 2026-09-26 04:42 PDT (Pacific)

### Workspaces & terminals

- Add a zero-second option for the terminal close guard.

### Agents & automation

- Improve agent room loading and add an optional local Qwen response mode.
- Keep normal agent room dispatch working when the local response router abstains.

### Notes & files

- Refine Notes editing, keyboard navigation, and completion behavior, including reliable focus and selection updates.

### Tools & integrations

- Let focused plugin panels handle their own keyboard shortcuts.

### Interface & accessibility

- Add a dedicated Settings window with the Command-Comma shortcut.
- Refresh the Cairn icon with a simpler stone silhouette.

## 2.13.2 - 2026-09-25 13:48 PDT (Pacific)

### Workspaces & terminals

- Keep terminal file links precise when a relative path is followed by sentence punctuation.

### Interface & accessibility

- Refresh Cairn's macOS app icon with the new angular terracotta cairn and landscape artwork.

## 2.13.1 - 2026-09-25 11:42 PDT (Pacific)

### Agents & automation

- Replace Needs You with a clearer Agent Updates feed and improve fast Claude Code coordinator model selection.

### Fleet & remote access

- Refine the mobile navigator, trigger controls and status colors, and archived iOS crash-diagnostic cleanup.

### Notes & files

- Make Cairn Notes open and close immediately from title clicks, persist multiple open notes, and handle large sync checkpoints reliably.

### Tools & integrations

- Improve Worktree Manager refresh behavior, compact its window presentation, and keep row actions attached to the correct worktree.

### Interface & accessibility

- Make accessibility a first-class macOS contract with stronger VoiceOver semantics, keyboard navigation, focus behavior, reduced-motion support, and automated coverage across Cairn's major workflows.
- Localize Cairn's macOS, iPhone, iPad, and web surfaces in 20 languages.

## 2.13.0 - 2026-09-25 08:07 PDT (Pacific)

### Agents & automation

- Add canonical schedule and action triggers with controls for configuring reusable agent routines.
- Improve agent orchestration with leaner fast coordinators, stronger routing and recovery, and more reliable local and remote lifecycle handling.

### Fleet & remote access

- Add a remote Cairn shell for iPhone and iPad, backed by authenticated Mac-hosted dock, plugin, workspace, and operational panels.

### Tools & integrations

- Make Worktree Manager faster and clearer with responsive refresh behavior, row-scoped confirmations, and direct navigation to matching Cairn workspaces.

### Interface & accessibility

- Unify panel theming, motion, density, accessibility, and compact chrome across Cairn Notes, Signals, plugins, and other workspace surfaces.

### Performance & reliability

- Harden Cairn Remote, EICE teardown, crash diagnostics, main-thread hang paths, Friction Radar analysis, and shared plugin recency reporting.

## 2.12.1 - 2026-09-25 02:54 PDT (Pacific)

### Workspaces & terminals

- Improve dock resizing and pane-library navigation, including child-aware minimum sizes and category submenus.

### Agents & automation

- Make agent chats bind to usable workspaces more reliably and restore missing jump-host relay recovery.

### Notes & files

- Refine Cairn Notes with collapsible search, title editing, smoother completion and deletion, clearer archive interactions, and improved contrast.

### Tools & integrations

- Add richer plugin signal surfaces and a Signals pane for compact, actionable status from Build Steward, System Pulse, App Readiness, Worktree Manager, and other tools.
- Improve Worktree Manager detail and cleanup reliability, reduce Resource Monitor layout work, and speed repeated builds with shared artifact and compiler caches.

### Interface & accessibility

- Add a unified Theme Studio for creating, previewing, saving, and applying coordinated terminal and Cairn interface themes.

## 2.12.0 - 2026-09-24 12:32 PDT (Pacific)

### Workspaces & terminals

- Add trusted web surfaces, agent-ready local web previews, a customizable pane library, and a Figma pilot for richer workspace tools without leaving Cairn.
- Recover detached standing-agent workspaces more reliably, improve local work search and responsive workspace cards, and make session history easier to scan.

### Agents & automation

- Improve Agent Rooms with faster conservative routing, more reliable dispatch and recovery, clearer conversation presentation, and stronger local and remote workflow handling.

### Fleet & remote access

- Make Cairn Remote more resilient with self-healing and tiered reconnection, safer background continuity, clearer terminal failure recovery, and a new host activity view.

### Notes & files

- Add Cairn Notes across Mac, iPhone, and iPad with encrypted jump-host sync, quick entry, inline editing, multi-selection, import and export, and improved Things integration.

### Tools & integrations

- Improve Worktree Manager with multi-selection, clearer action progress, stale-snapshot recovery, and safer repository-wide cleanup behavior.
- Improve Build Steward, Resource Monitor, Friction Radar, and Unlazy Progress with better prioritization, diagnostics, recovery guidance, workspace context, and recent-work visibility.

## 2.11.2 - 2026-09-23 03:35 PDT (Pacific)

### Fleet & remote access

- Improve Cairn Remote connection recovery with clearer feedback and more reliable reconnection behavior.

### Tools & integrations

- Add a repository-wide Clean Up Merged action to Worktree Manager that safely removes only clean, still-merged worktrees while preserving changed work.

## 2.11.1 - 2026-09-22 07:35 PDT (Pacific)

### Agents & automation

- Expand the Agent Library with richer built-in skill, connection, workforce, and memory-adapter catalogs.
- Support host-bound external ACP agents and route their work to the correct local or remote runtime.

### Fleet & remote access

- Add a web-first Cairn server and companion architecture for securely operating agents and terminal sessions from a browser.

### Tools & integrations

- Improve Resource Monitor, Build Steward, Unlazy Progress, Worktree Manager, and Friction Radar navigation and diagnostics.

### Performance & reliability

- Bound aggregate compiler concurrency across worktrees, make unthrottled builds exclusive, and remove history-scaled polling from Build Steward's queue.
- Harden release verification, bundled-resource reproducibility, and Linux server installation and rollback tooling.

## 2.11.0 - 2026-09-21 22:26 PDT (Pacific)

### Agents & automation

- Expand agent-room workflows with conversation export, clearer last-updated state, workspace validation, and more reliable mission dispatch.

### Fleet & remote access

- Add encrypted offline continuity for Cairn Remote, including safer recovery when the Mac connection changes or temporarily drops.
- Let Cairn Remote create chat rooms and continue work through the existing authenticated connection.
- Improve remote-session reliability with bounded terminal buffering, faster reconnection, and safer SSH channel ownership.

### Tools & integrations

- Improve workspace and plugin management with multi-select deletion, local agent removal, richer agent details, and clearer worktree change counts.

## 2.10.3 - 2026-09-21 12:52 PDT (Pacific)

### Agents & automation

- Make the Chief of Staff the default starting point for new missions, with one persistent mission space, thread-scoped context, configurable local or remote placement, and reviewable specialist-team recommendations.
- Show live agent progress inside message threads and streamline navigation between chats, tasks, runs, workspaces, and outcome evidence.

### Fleet & remote access

- Let Cairn Remote create chat rooms from iPhone and iPad and start work through the existing authenticated remote connection.
- Open terminal file links in the correct local workspace or mapped remote host.

### Interface & accessibility

- Simplify first-run setup and remove an unnecessary launcher authority confirmation step.

## 2.10.2 - 2026-09-21 09:09 PDT (Pacific)

### Performance & reliability

- Security updates.

## 2.10.1 - 2026-09-21 00:49 PDT (Pacific)

### Performance & reliability

- Security updates.

## 2.10.0 - 2026-09-20 23:27 PDT (Pacific)

### Interface & accessibility

- Make the proprietary macOS app free to download and use without a license key. Cairn Remote remains a separate $19.99 App Store purchase for iPhone and iPad.

## 2.9.0 - 2026-09-20 22:47 PDT (Pacific)

### Agents & automation

- Expand Chats with threads, guidance controls, live agent progress, compact layouts, browser-opening document links, faster replies, and more reliable terminal snapshot handling.
- Unify the Memory Library around a searchable hierarchical browser, and improve the Agent Library with simpler taxonomy plus explicit model and execution-style choices.

### Fleet & remote access

- Add a remote development launchpad, make Cairn iOS room-first, and harden room creation, event delivery, orchestration recovery, crash diagnostics, and main-thread responsiveness.

### Tools & integrations

- Add a native Worktree Manager with repository discovery, target selection, composable status filters, bulk actions, and clearer guidance for active development branches.
- Add the Build Steward plugin and shared build queue visibility, with accurate build status, recency, navigation, and diagnostics for queued or blocked work.

### Interface & accessibility

- Reopen Cairn as a public beta with a $19.99 one-time macOS license, public signed downloads, and continued support for existing license keys.

## 2.8.0 - 2026-09-19 21:32 PDT (Pacific)

### Agents & automation

- Add agent mentions and explicit room-memory commands, including autocomplete for installed agents and `@memory`, `@work-memory`, and `@personal-memory` flows for recording, loading, searching, and reviewing memory.
- Expand Chats with durable terminal-reply projection, run transcripts, multi-select room actions, safe archive cleanup, richer dispatch diagnostics, and more reliable recovery after interrupted or stale runs.

### Fleet & remote access

- Bring the room-based agent experience to Cairn iOS and improve local and remote runtime coverage with provider smoke tests and broader accessibility journeys.

### Interface & accessibility

- Refresh Cairn's visual identity with richer stone-avatar and app-icon gradients, and make the macOS codebase easier to evolve by splitting stable domains into focused Swift modules.

### Performance & reliability

- Improve agent-room and Fleet responsiveness by moving runtime probes and store work off the main thread, caching row sources, and tightening ACP lifecycle diagnostics.

## 2.7.1 - 2026-09-19 00:40 PDT (Pacific)

### Workspaces & terminals

- Fix terminal sizing after split-layout changes and harden agent event storage and duplex connections.

### Agents & automation

- Rebuild Chats around a durable command/query engine with live local, remote, SSH, and simulated runtime adapters, richer execution traces, and broader scenario and UI test coverage.
- Make approvals and human-input requests resolve through the canonical agent runtime, while trusted tool calls proceed without redundant confirmation prompts.
- Improve interrupted-run recovery after agent service reconnects and make follow-up messages reliably interrupt work that is still active.

### Tools & integrations

- Clarify the bundled Unlazy progress view with a cleaner hierarchy, more accurate status presentation, and simpler activity cards.

## 2.7.0 - 2026-09-17 23:00 PDT (Pacific)

### Agents & automation

- Rework agent rooms into a focused Chats experience with archive browsing, restored conversations, persistent drafts, live execution traces, clearer stop controls, and safer recovery of interrupted or completed terminal sessions.
- Add native memory, review, and evidence foundations, including scoped retrieval, retention controls, correction previews, outcome packet inspection and export, operation timelines, and honest Needs You re-entry summaries.
- Expand the Agent Library with editable local agents, governed routines, improved package trust handling, and better navigation from rooms.

### History & search

- Add local work search across workspace history and standing-agent work items, with direct activation from results.

### Performance & reliability

- Improve operator visibility with budget attribution, projection health, worktree guidance, release proof, and Git-based friction analysis.
- Harden the agent and plugin runtimes with workspace-contention preflight, corrupt-store recovery, push-driven plugin refresh, stricter process isolation, and broad responsiveness and maintainability improvements.

## 2.6.2 - 2026-09-16 08:13 PDT (Pacific)

### Agents & automation

- Add a governed local AI workforce with 108 discoverable specialist definitions, a Chief of Staff drafting flow, strict local agent-package imports, and explicit review before agents can be enabled.
- Unify local agent creation in the Agent Library with guided starter, workforce, specialist-draft, and package-import paths that begin without inherited tools or credentials.
- Improve native Mermaid flowcharts in agent rooms with clearer directional layout, edge routing, labels, node shapes, and accessibility descriptions.

### Interface & accessibility

- Theme About Cairn from the selected terminal preset, with contrast-aware semantic colors and live updates when the theme changes.

## 2.6.1 - 2026-09-15 23:21 PDT (Pacific)

### Agents & automation

- Improve agent-room replies and follow-ups, with richer Markdown, tables, images, code blocks, and native Mermaid flowcharts in agent messages and results.

### Tools & integrations

- Make plugin panels more resilient with configurable request timeouts, optional built-in titles, and better wrapping for long values.
- Expand Unlazy Progress to discover root-level workspace ledgers and handle larger workspaces with clearer filtering.

### Interface & accessibility

- Add a retro changelog arcade to About Cairn.

### Performance & reliability

- Reduce main-thread stalls during display changes, permission checks, process-history updates, workspace lookup and path display, and session-history parsing.

## 2.6.0 - 2026-09-15 21:06 PDT (Pacific)

### Workspaces & terminals

- Add local shell splits alongside remote workspaces, restore the last focused workspace on relaunch, and harden the app against monitor-disconnect freezes, stale plugin connections, and orchestration failures.

### Agents & automation

- Add native agent rooms for durable multi-agent work, with guided setup, workspace placement, cross-host routing, replies, reattachment, milestones, artifacts, approvals, and recovery when a run is interrupted.
- Add native agent and plugin libraries, including safe package import, guided local agent creation, richer plugin panes, and automatic updates for bundled plugins.
- Expand governed orchestration with durable event streams, credential binding, usage accounting, bounded subscriptions, supervised ACP runtimes, and reliable cleanup when participant runs finish.

### Fleet & remote access

- Improve Fleet with first-run onboarding, clearer crew and workflow creation, durable workspace identity, tracked task dispatch across hosts, and a dedicated Tasks panel.

### Tools & integrations

- Add the bundled Unlazy Progress experience with workspace-aware pipeline views, plan and gate inspection, filtering, sorting, calendar context, and worktree actions.

## 2.5.0 - 2026-09-13 07:32 PDT (Pacific)

### Workspaces & terminals

- Replace session-history polling with native events and improve workspace opening, selection, and session-fork reliability.

### Agents & automation

- Add the durable orchestration runtime for standing-agent workflows, approvals, scheduling, recovery, and remote execution.

### Interface & accessibility

- A license key is required when Cairn first opens; there is no trial in this release.
- Keep valid legacy Cairn license keys working alongside active monthly Gumroad memberships.

### Performance & reliability

- Keep inactive render targets parked without blocking the renderer.

## 2.4.1 - 2026-09-12 19:02 PDT (Pacific)

### Fleet & remote access

- Make New Workspace actions on iPhone and iPad route reliably from global, folder, and workspace entry points, with stronger fallback behavior and expanded regression coverage.

## 2.4.0 - 2026-09-12 17:24 PDT (Pacific)

### Workspaces & terminals

- Keep Needs You events across acknowledgements and app relaunches, show earlier events as muted history, and let historical rows recover their workspaces on Mac and iPhone.
- Add session-fork actions to live-session panes and terminal context menus, targeting the exact selected terminal when creating a new workspace or split.
- Keep reserved alert colors distinct from quiet workspace colors so attention states remain immediately recognizable.

### Tools & integrations

- Add rich native plugin panes with responsive metrics, charts, tables, controls, and a new activity API, plus installable developer examples.

### Performance & reliability

- Move agent transcript discovery off the main thread to prevent workspace updates from freezing the interface.

## 2.3.4 - 2026-09-11 22:27 PDT (Pacific)

### Workspaces & terminals

- Simplify dock layouts by retiring the Usage and Layout Controls panes and replacing the split menu with direct Split Right and Split Below actions.

### Interface & accessibility

- Make Needs You rows respond reliably when clicking their labels, status, or detail text.

## 2.3.3 - 2026-09-11 20:44 PDT (Pacific)

### Workspaces & terminals

- Pin important workspace panes so they stay in place and appear first in the Navigator.
- Jump directly to the exact terminal session from Needs You alerts and notifications.
- Make completed-agent notifications clearer, keep the Dock badge aligned with Needs You, and remove resolved notifications.
- Show concurrent coding-agent sessions together in Navigator workspace summaries, making parallel work and the session that needs attention easier to distinguish.
- Make multi-directory workspace rows easier to scan with adaptive heights and concise directory names.

### Fleet & remote access

- Ask whether a new terminal should open locally or on the connected host when it is created from a remote workspace.

### Interface & accessibility

- Show the active macOS sleep policy inside Remote > Stay Awake, with shortcuts to the relevant system settings.
- Refine the Cairn icon with a warmer, clearer background and a more balanced touching-stone composition across macOS, iOS, the website, and storefront artwork.

## 2.3.2 - 2026-09-10 23:02 PDT (Pacific)

### Workspaces & terminals

- Keep local pane working directories current after shell directory changes, including shells that do not report OSC 7.

## 2.3.1 - 2026-09-10 22:29 PDT (Pacific)

### Workspaces & terminals

- Refresh live agent activity directly from terminal changes for faster, more accurate navigator and canvas status.
- Update elapsed-time labels continuously and use clearer “running” status wording throughout the workspace interface.

### Interface & accessibility

- Keep directory colors stable as workspaces and folders are added, so established visual identities no longer shift unexpectedly.

## 2.3.0 - 2026-09-10 20:47 PDT (Pacific)

### Workspaces & terminals

- Reworked the workspace navigator with clearer live-session summaries, wider cards, workspace-aware naming, goal-age status, and coordinated directory colors across sessions and splits.

### Fleet & remote access

- Added guided host recovery to Resource Monitor, clearer remote-startup failures, and automatic health monitoring for SSH port forwards.
- Improved the remote file browser with Cairn-aware theming, safer tunnel handling, bounded search, and support for forwarded folders reached through top-level symlinks.

### Interface & accessibility

- Refined dock and window management with a more compact layout, stable companion windows, explicit free-space drop zones, and smoother motion that keeps workspace panels visually anchored.
- Refreshed the Cairn app icon and removed retired canvas and history paths to simplify the app and improve reliability.

## 2.2.4 - 2026-09-09 06:43 PDT (Pacific)

### Workspaces & terminals

- Improved workspace navigator status accuracy when visible terminal panes are active before their live session bindings are available.
- Fixed empty terminal selections incorrectly clearing the existing clipboard contents.
- Fixed recent main-thread hangs during window activation, canvas refreshes, and workspace status updates.

## 2.2.3 - 2026-09-08 21:50 PDT (Pacific)

### Fleet & remote access

- Added a secure remote file browser for forwarded folders, with stable browser URLs, clearer connection progress, bounded filename and content search, and safer handling of paths and rendered output.

### Performance & reliability

- Fixed a renderer deadlock that could freeze Cairn while macOS display topology changed.

## 2.2.2 - 2026-09-08 13:59 PDT (Pacific)

### Workspaces & terminals

- Made workspace arrow navigation follow the active navigator's current filtering and sorting.

### Fleet & remote access

- Added stay-awake controls to Cairn Remote so an iPhone or iPad can keep the connected Mac awake during a remote session.
- Improved remote port-forward diagnostics with captured errors, bounded retries, cancellation controls, and a watchdog for connections stuck at “Connecting…”.

### Interface & accessibility

- Added unified window-management controls for arranging Cairn and browser windows, with adaptive layouts and more stable reflow as screens and panels change.
- Fixed compact window-management panels so overflowing content scrolls instead of overlapping other controls.

## 2.2.1 - 2026-09-08 01:01 PDT (Pacific)

### Workspaces & terminals

- Expanded the workspace navigator with keyboard navigation, route-synchronized selection, configurable detail levels, and more predictable workspace cycling.
- Added composable pane layouts and remote pane launching, with more reliable working-directory handling for remote workspaces and splits.
- Improved live workspace status timing, panel redraws after dock moves, and remote-split probing behavior.

### Fleet & remote access

- Added automatic local port forwarding for remote folders and development servers, including remote HTML preview serving through Cairn's secure host connection.
- Improved Cairn Remote connection reliability with staged EICE/SSH deadlines and clearer split diagrams for deeply nested layouts.

### Tools & integrations

- Added a local developer control API and MCP interface for inspecting and controlling Cairn workspaces, panels, and actions.

## 2.2.0 - 2026-09-07 20:25 PDT (Pacific)

### Fleet & remote access

- Improved remote host launching by detecting coding agents through interactive login shells and clearly separating host repair state from ready warm-pool sessions.
- Made remote workspace directories host-aware: new launchers default to the remote home directory, remember successful directories per host, and no longer carry a local Mac home path onto Linux hosts.
- Made clean remote process exits close their split and the final workspace while preserving reconnect behavior for unexpected SSH or transport failures.
- Simplified Remote Hosts management and made helper shutdown more reliable during login-shell startup.
- Added a Needs You attention queue to the iOS Remote app, improved split visibility, and accelerated stale-session reconnection.

## 2.1.1 - 2026-09-07 09:39 PDT (Pacific)

### Interface & accessibility

- Improved Quick Agent launcher legibility by automatically choosing dark or light selected-row text and icons for the current accent color and appearance.

## 2.1.0 - 2026-09-07 08:21 PDT (Pacific)

### Workspaces & terminals

- Made the repeated Control-C/D close guard configurable from the Window menu with 1, 2, 3, and 5 second durations, and fixed bare Control-C/D events so they reliably reach the terminal.
- Improved dock responsiveness with targeted panel refreshes, fewer unnecessary layout commits, and cheaper workspace-pill sizing.

### History & search

- Improved large session-history updates and live activity timestamps while reducing blocking Keychain writes and repeated text-processing work.

### Performance & reliability

- Added always-on host load monitoring that pauses speculative terminal warm-up during sustained CPU contention while keeping user-initiated launches responsive.
- Expanded Resource Monitor with host-load, runnable-process, and zombie-process detail, plus optional notifications and cleanup of obsolete Cairn helper processes during severe overload.

## 2.0.2 - 2026-09-06 15:39 PDT (Pacific)

### Workspaces & terminals

- Added multi-selection to the workspace navigator for opening, forking, and closing several workspaces together.
- Improved compact dock layouts for remote hosts, jump hosts, resource monitoring, and activity views, and updated the remote PTY service to v0.2.0.

### Fleet & remote access

- Added in-app web viewing on iPhone and iPad for links opened from remote terminal sessions, carried through the existing secure host connection.
- Improved Cairn Remote with workspace split diagrams, unread activity indicators, more reliable scroll-tail behavior, and safer agent integration isolation.

## 2.0.1 - 2026-09-06 02:11 PDT (Pacific)

### Workspaces & terminals

- Added workflow-focused canvas presets for all panels, window management, fleet launch, and fleet monitoring alongside the existing basic layouts.

### Tools & integrations

- Added a native Plugins panel for installing, reloading, inspecting, and removing extensions without leaving Cairn.
- Added per-plugin capability controls, runtime status, contribution summaries, and actionable discovery errors for invalid plugins.

### Interface & accessibility

- Improved narrow dock panes by collapsing the panel type chooser to an icon with an accessible tooltip when space is tight.

## 2.0.0 - 2026-09-06 01:10 PDT (Pacific)

### Workspaces & terminals

- Redesigned Cairn around a persistent dockable workspace with split and stacked layouts, configurable presets, drag-and-drop panels, keyboard navigation, and dedicated panels for workspaces, live sessions, activity, history, usage, and remote hosts.
- Improved live-session navigation with receiver routing, preserved execution state, process-backed liveness, workspace context menus, configurable navigator sorting, and open-or-fork actions that carry terminal selection context.
- Removed the legacy Project menu and consolidated workspace, browser, and layout controls around the new dock-based workflow.

### Fleet & remote access

- Added a scalable remote-fleet control plane with bounded discovery, session catalogs, repair plans, reconnect policies, richer host health summaries, and faster context-aware workspace launches.

### History & search

- Rebuilt session history on SQLite with indexed search, structured activity records, cleaner titles, attachment and machine-payload filtering, and bounded background indexing.

### Tools & integrations

- Added a process-isolated plugin platform and local developer API with explicit permissions, custom panels, event subscriptions, build monitoring, a Swift command-line client, and a generated developer portal.

### Performance & reliability

- Reduced idle and refresh CPU use by eliminating leaked cursor timers, caching process-session scans, bounding transcript work, and avoiding unnecessary full-text-search backfills.

## 1.5.0 - 2026-09-05 07:31 PDT (Pacific)

### Workspaces & terminals

- Updated the upstream terminal engine with broad search, clipboard, rendering, memory-use, compatibility, and reliability improvements.

### Fleet & remote access

- Added context-aware workspace creation from iOS and new session actions for opening or forking work into a split or workspace.
- Improved iOS Remote reconnect behavior, SSH tunnel recovery, workspace navigation, and foreground resume reliability.

### Interface & accessibility

- Added adjustable screen-band layouts and moved Accessibility-based window scanning and placement off the main thread for smoother window management.
- Made the managed-window shelf collapsible and consolidated browser controls under the Window menu.

### Performance & reliability

- Added a system watchdog and expanded the resource monitor with sustained per-process history, launch-aware tracking, and guarded process controls.

## 1.4.4 - 2026-09-03 10:00 PDT (Pacific)

### Fleet & remote access

- Added remote workspace preflight checks, automatic reconnects, and actionable recovery controls when a host, setup, or working directory needs attention.
- Added live remote-session inventory with filtering, workspace opening, and controls for stopping individual or grouped sessions.
- Improved remote terminal reliability by preserving in-flight input during reconnects, validating keeper startup, and fixing process and pipe cleanup edge cases.

### History & search

- Improved performance across workspace activity and session history by coalescing refreshes, caching repeated parsing and formatting work, and reducing unnecessary polling.

### Interface & accessibility

- Refined accessibility, typography, spacing, empty states, and keyboard behavior throughout the workspace, history, onboarding, and remote-host interfaces.

## 1.4.3 - 2026-09-03 00:25 PDT (Pacific)

### Workspaces & terminals

- Improved the workspace sidebar on narrow screen bands by stacking crowded sections, wrapping controls, and using the available vertical space.
- Fixed temporary overlap when opening the Activity dashboard and kept workspace, live-session, and utility regions from drawing over one another.

### Interface & accessibility

- Kept managed-app icons and screen-band controls accessible at the bottom of narrow sidebars.
- Replaced automatic window rearrangement with explicit layout presets, so Cairn only moves windows when you choose a layout.
- Fixed screen-band positioning when the Dock auto-hides and macOS temporarily stops reporting its frame.

## 1.4.2 - 2026-08-30 18:46 PDT (Pacific)

### Workspaces & terminals

- Fixed copy and paste between terminal splits by keeping the clicked pane's focus synchronized and routing context-menu actions to the pane that opened the menu.

### Agents & automation

- Added a distinct recoverable interruption state for agent stream disconnects, which clears automatically when visible work resumes.

### Fleet & remote access

- Hardened iOS remote reconnect and frame-receive concurrency during network transitions.

### Interface & accessibility

- Improved screen-band window ordering across reflows, Dock changes, shelving, and drag swaps.

## 1.4.1 - 2026-08-30 15:24 PDT (Pacific)

### Interface & accessibility

- Added inline canvas controls for managed windows and Dock visibility, with clearer active states and a new Cairn icon for Stay Awake.
- Fixed screen-band sizing after changing Dock visibility and made restoring minimized windows from the app shelf more reliable.
- Kept overflow windows available in a background stack instead of minimizing them, with recently focused windows promoted into visible slots.

## 1.4.0 - 2026-08-30 13:41 PDT (Pacific)

### Workspaces & terminals

- Added live activity status for plain terminals and responsive layouts for narrow workspace, session history, and activity panels.

### Fleet & remote access

- Paused iOS Remote reconnects while backgrounded and improved recovery when returning to the foreground or connecting over slower networks.

### Interface & accessibility

- Added a window arrangement control for choosing automatic, one-, two-, or three-window layouts within the available screen area.
- Improved the app shelf with separate open and minimized rows, clearer window states, focused-window promotion, and compact layouts that scale across display sizes.
- Scoped window management to the active space and display so windows elsewhere remain available without being tiled or minimized.
- Preserved macOS Accessibility permission across reinstalls and separated macOS framework builds from the universal iOS framework.

## 1.3.6 - 2026-08-30 08:53 PDT (Pacific)

### Interface & accessibility

- Expanded screen bands with top, bottom, left, right, and full half-band placements for more flexible workspace layouts.
- Added adaptive tiling for multiple app windows in the free screen area, including controls to focus, promote, or release managed windows.
- Added an option to auto-hide the macOS Dock while Cairn manages the screen and restore it when management ends.
- Added a Window menu toggle for showing or hiding Cairn window shadows.

### Performance & reliability

- Hardened the shared Apple framework build and signing flow used by Cairn's macOS and iOS targets.

## 1.3.5 - 2026-08-30 00:09 PDT (Pacific)

### Workspaces & terminals

- Added a Command-B side-panel toggle, a collapsible live-sessions column, and lower background work while those sections are hidden.
- Refined compact workspace tabs with clearer pills, selectable wire display modes, and completion badges for sessions that finished out of view.
- Improved active, blocked, and completed session detection so workspace status and alerts stay accurate.

### Interface & accessibility

- Added screen-band controls to the workspace list and automatically fit focused windows around the selected bands.

### Performance & reliability

- Hardened remote tunnel recovery and main-thread watchdog sampling for more reliable long-running sessions.

## 1.3.4 - 2026-08-29 17:40 PDT (Pacific)

### Workspaces & terminals

- Introduced compact hierarchy tabs with directory-grouped ⌘⌥ navigation, and wrapped long compact headings so they stay readable.
- Showed all workspace wires faintly on the canvas while emphasizing the selected and hovered connections.

### Fleet & remote access

- Streamlined remote host authentication and warm launches, and trimmed redundant canvas layout and reparse work for smoother interaction.

### History & search

- Added a WORKSPACE column to Session History so you can scan which workspace each session belongs to and sort by it.

### Tools & integrations

- Bundled a background Chrome bridge with automatic browser selection that is aware of already-running browsers, clearer install guidance, and reload-state detection.

## 1.3.3 - 2026-08-28 01:55 PDT (Pacific)

### Fleet & remote access

- Made new AWS jump hosts ready faster by removing slow package updates from first-boot setup.
- Added immediate failure detection and clearer recovery guidance when jump-host hardening does not complete.
- Reapplied current security settings when reusing an existing jump host and refreshed inventory after setup timeouts.

## 1.3.2 - 2026-08-28 01:33 PDT (Pacific)

### Fleet & remote access

- Isolated AWS jump-host resources per Cairn installation so multiple Macs can safely share one AWS account.
- Added guided AWS CLI setup, credential verification, and clearer sign-in recovery in Jump Host settings.
- Added jump-host inventory controls to adopt, remove, or fully clean up Cairn resources while preserving infrastructure still used by another Mac.

## 1.3.1 - 2026-08-27 23:13 PDT (Pacific)

### Workspaces & terminals

- Fixed active sessions showing a stale elapsed time instead of "now."
- Corrected workspace status reconciliation so passive lifecycle states do not surface stale attention alerts.

### Performance & reliability

- Reduced false main-thread hang reports by confirming heartbeat stalls before recording them.
- Kept main-thread hang history compact while preserving recent diagnostic details.

## 1.3.0 - 2026-08-27 20:31 PDT (Pacific)

### Workspaces & terminals

- Unified agent status names, colors, sorting, tooltips, and accessibility labels across Cairn.
- Simplified the side panel around workspace hierarchy and made compact status pills easier to scan.
- Shortened the terminal-close input guard while preserving protection against repeated Control-C and Control-D presses.

### Interface & accessibility

- Added 20 named workspace color presets, including automatic theme-aware selection, with 64 distinct identity colors per palette.
- Added a Workspace Colors menu with color swatches and live updates across workspace and activity views.

## 1.2.10 - 2026-08-27 19:04 PDT (Pacific)

### Workspaces & terminals

- Refined workspace list interaction with single-click activation, clearer agent status colors, and per-section activity timelines.
- Added a short safety guard so repeated Control-C or Control-D presses after closing a terminal do not spill into the terminal that receives focus.

### Agents & automation

- Improved detection and presentation of coding-agent waiting and user-input states.

### Interface & accessibility

- Expanded Screen Band mode with top, bottom, left, and right placement options.

## 1.2.9 - 2026-08-27 11:15 PDT (Pacific)

### Interface & accessibility

- Added Screen Band mode to keep Cairn anchored at the top of the display at a configurable height.
- Added options to resize other apps into the remaining screen space and keep Cairn above their windows.
- Fixed side-panel presentation restoration and tightened Screen Band window observation for more reliable positioning.

## 1.2.8 - 2026-08-27 06:56 PDT (Pacific)

### Fleet & remote access

- Added remote terminal pooling so verified SSH hosts can keep shells and coding agents ready across workspace launches and app restarts.
- Grouped remote workspaces by machine and improved remote provisioning reliability.

### History & search

- Made the session history pane resizable while Activity is collapsed, with its preferred height preserved across restarts.

## 1.2.7 - 2026-08-26 17:33 PDT (Pacific)

### Workspaces & terminals

- Improved workspace activity tracking across split panes so status updates and recency reflect every active agent session.
- Refined workspace list column sizing and alignment, especially when digest details are hidden.

### Fleet & remote access

- Fixed the remote task sheet occasionally opening without its selected host.

## 1.2.6 - 2026-08-26 14:28 PDT (Pacific)

### Performance & reliability

- Security hardening across the app and remote session handling.

## 1.2.5 - 2026-08-25 17:17 PDT (Pacific)

### Workspaces & terminals

- Simplified workspace ordering around recent activity and clarified the List and Hierarchy layouts with mode-specific columns.
- Added an option to view live sessions across every workspace, ordered by their latest update.
- Updated macOS copy-on-select behavior so selected text is immediately available to standard paste.

## 1.2.4 - 2026-08-25 13:05 PDT (Pacific)

### Workspaces & terminals

- Redesigned the workspace list with live sessions beside workspaces and a persistent side panel for faster navigation.

### Fleet & remote access

- Consolidated remote workspace management on Cairn's PTY service, including provisioning and session lifecycle controls.
- Improved remote reliability by restoring workspaces automatically and detaching cleanly when an SSH connection drops.

### History & search

- Added a master-detail session history with keyboard navigation, clearer details, and more responsive incremental updates.

## 1.2.3 - 2026-08-24 01:15 PDT (Pacific)

### History & search

- Improved list and session-history responsiveness by consolidating background polling and removing expensive transcript discovery from row refreshes.

### Interface & accessibility

- Improved dark-mode readability across the workspace list and activity views, and removed section tint backgrounds for a cleaner, more consistent panel.

### Performance & reliability

- Added lightweight diagnostics for brief input delays, with activity attribution and stack sampling reserved for longer stalls.

## 1.2.2 - 2026-08-23 18:22 PDT (Pacific)

### Performance & reliability

- Prevented overlapping background refreshes from building up while Cairn monitors busy workspaces and long-running agent sessions.
- Improved main-thread hang detection so reports use consistent samples and avoid false or stale diagnostics.

## 1.2.1 - 2026-08-23 13:30 PDT (Pacific)

### Workspaces & terminals

- Made the shared timeline recent-first, defaulting to the last 12 hours while keeping plain shells and sessions without timestamps visible.
- Kept focus mode distraction-free by hiding the usage HUD while the terminal fills the window.

### Fleet & remote access

- Improved jump-host tunnel startup reliability by simplifying connection setup and retrying transient first-connection failures.

### History & search

- Improved session-history responsiveness by virtualizing rows, especially for workspaces with many recorded sessions.

### Performance & reliability

- Bounded live terminal analysis and made hang reports more accurate and responsive.

## 1.2.0 - 2026-08-22 20:52 PDT (Pacific)

### Workspaces & terminals

- Added cumulative activity charts and a resizable expanded activity dashboard.

### History & search

- Added one shared timeline control for filtering activity, workspaces, live sessions, and session history by time range.
- Added a dedicated live-sessions section between the workspace list and session history.
- Made session history easier to scan with compact rows that expand into full details and actions.
- Improved session coverage by including indexed sessions even when an agent did not write a summary artifact.

### Interface & accessibility

- Simplified workspace rows into a quieter departures-board layout with clearer section colors and improved light/dark appearance.

## 1.1.1 - 2026-08-22 12:12 PDT (Pacific)

### Agents & automation

- Made agent integrations explicitly opt-in, with Install, Update, and Repair actions for detected Claude Code and Codex installations.
- Added first-run and returning-user prompts for reviewing optional agent integrations without changing agent configuration automatically.
- Improved legacy hook detection and upgrades, and only offers the pi extension when pi is installed.

### Interface & accessibility

- Added a direct trial download action to the license window.
- Refined workspace panel colors and borders, and changed the default terminal theme to Builtin Light.

## 1.1.0 - 2026-08-22 09:12 PDT (Pacific)

### Workspaces & terminals

- Replaced the five separate workspace views with one unified list beside the active terminal.
- Added fast terminal, list, and split pivots with Command-1 and Command-2, plus a draggable divider.
- Brought live activity totals and needs-your-attention alerts into the workspace list.

### Fleet & remote access

- Improved remote session reliability by reconnecting automatically after attach backpressure.

### History & search

- Added per-workspace session history with prompts, results, observed files, agent-reported validation, duration, turns, tool use, and token metrics when available.
- Added inline saved transcripts and file-level Git diffs when captured.

