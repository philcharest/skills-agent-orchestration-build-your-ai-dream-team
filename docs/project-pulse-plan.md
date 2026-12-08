# Project Pulse Dashboard Implementation Plan

## Goal

Build a plain static Project Pulse dashboard using HTML, CSS, and JSON only. The
page must have the exact document title **Project Pulse**, show project cards
with the `project-card` class, and present data from a local JSON file without a
build step or framework.

## File ownership and responsibilities

| File | Owner | Responsibilities |
| --- | --- | --- |
| `app/index.html` | Coder | Create the semantic page shell, exact `<title>Project Pulse</title>`, dashboard container with the `.dashboard` class, loading/error/empty states, and a template or render target for visible `.project-card` elements. Load the data and render the required fields. |
| `app/styles.css` | Designer | Define the visual system and responsive layout, including `.dashboard`, `.project-card`, readable status/priority treatments, spacing, focus states, and mobile/tablet/desktop behavior. Keep the layout usable without relying on color alone. |
| `app/project-data.json` | Coder (with Designer input on presentation needs) | Supply valid fixture data using required fields `name`, `owner`, `status`, `recentActivity`, and `priority`. Optional `summary` fields may be included. Use representative values that exercise the card layout. |
| `.vscode/launch.json` | Coder | Add strict JSON for a configuration named `Run Project Pulse Dashboard` that runs `python3 -m http.server 5500`, uses `cwd` `${workspaceFolder}/app`, and opens `http://localhost:%s/index.html`. |

### Designer responsibilities

1. Define the card hierarchy so name, owner, status, recent activity, priority,
   and optional summary are easy to scan.
2. Specify responsive breakpoints or fluid sizing for a one-column narrow view
   and a multi-column dashboard at wider widths.
3. Provide visible keyboard focus, sufficient contrast, sensible heading
   hierarchy, and non-color indicators for status and priority.
4. Coordinate the class and state names with the Coder before styling begins;
   do not require JavaScript or a CSS framework.
5. Review the integrated page at narrow, medium, and wide viewport sizes.

### Coder responsibilities

1. Implement semantic HTML and the data-loading/rendering flow in
   `app/index.html` using browser-native APIs and no server-side dependencies.
2. Render one visible element with `project-card` for each valid project and
   display every required field. Treat `summary` as optional.
3. Handle loading, empty, malformed, and failed-fetch states with clear user
   feedback rather than a blank page or uncaught error.
4. Create `app/project-data.json` as strict JSON (double-quoted keys and
   strings, no comments or trailing commas).
5. Create and test `.vscode/launch.json` with the exact command, working
   directory, configuration name, and URL requirements above.
6. Sanitize or safely insert JSON values so fixture content cannot become
   unintended HTML.

## Dependencies and data contract

- The browser must load `project-data.json` over the local HTTP server; opening
  `index.html` directly from `file://` is not a supported data-loading mode.
- `index.html` depends on the JSON field contract and on the selectors/state
  names agreed with the Designer.
- `styles.css` depends on the structural classes emitted by `index.html`,
  especially `.dashboard` and `.project-card`.
- The launch configuration depends on Python 3 being available and on the
  workspace path resolving `${workspaceFolder}/app`.
- Each project object requires `name`, `owner`, `status`, `recentActivity`, and
  `priority`. `summary` is optional. Missing required values must not produce a
  misleading partial card.

## Work breakdown and integration order

The Designer and Coder may work in parallel after agreeing on the data contract,
required classes, and state names:

- The Designer can create the CSS layout against a small representative
  structure while the Coder creates the HTML shell, JSON fixtures, and data
  rendering.
- The Coder can add the launch configuration independently because it has no
  styling dependency.

Integration is sequential after those parallel deliverables:

1. Coder confirms the HTML structure and rendered class names.
2. Designer applies and reviews styles against the actual rendered cards and
   loading/error/empty states.
3. Coder integrates any selector or markup adjustments, validates the JSON and
   launch configuration, and runs the full smoke check.
4. Both review the final dashboard for content, visual behavior, and
   accessibility before handoff.

## Edge-case requirements

- **Invalid or empty data:** Detect invalid JSON, a non-array payload, or an
  empty array; show an explicit recovery-oriented empty/error message and do
  not render misleading cards.
- **Failed loading:** Handle network, HTTP, and parse failures with a visible
  status and preserve a usable page shell.
- **Partial records:** Skip or clearly mark records missing required fields;
  never display `undefined`, blank labels, or broken markup.
- **Responsive layout:** Cards must reflow without horizontal scrolling and
  remain readable at narrow widths.
- **Accessibility:** Use semantic headings and lists/regions where appropriate,
  preserve logical keyboard order, provide visible focus, use accessible state
  text, and ensure contrast is sufficient without color being the only signal.
- **Strict JSON:** Validate `app/project-data.json` with a JSON parser; no
  comments, trailing commas, or JavaScript expressions are allowed.

## Validation expectations

1. Parse `app/project-data.json` with a strict JSON parser and verify every
   fixture has all required fields; verify optional summaries render when
   present and are omitted cleanly when absent.
2. Start the configured server from `app` with
   `python3 -m http.server 5500`, open
   `http://localhost:5500/index.html`, and confirm the exact title, visible
   project cards, `.dashboard` styling, and loaded content.
3. Test missing/empty, malformed, and unavailable data conditions and confirm
   each produces a visible, understandable state.
4. Inspect the page at narrow, medium, and wide viewport sizes for reflow,
   legibility, and absence of horizontal scrolling.
5. Run a keyboard-only pass and an accessibility inspection for headings,
   focus indicators, labels, contrast, and non-color status/priority cues.
6. Validate `.vscode/launch.json` as strict JSON and confirm its name,
   `python3 -m http.server 5500` command, `${workspaceFolder}/app` `cwd`, and
   `http://localhost:%s/index.html` launch URL exactly match the requirement.
