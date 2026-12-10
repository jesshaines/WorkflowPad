# WorkflowPad — Documentation Workspace Concept

**Repeat less. Document better.**

WorkflowPad is a browser-based prototype that explores a reusable approach to repetitive documentation. It combines structured task details, reusable phrases, user-selected tags, free-form notes, and copy-to-clipboard output in a compact interface. Its example content is fictional and intentionally profession-neutral.

## Try it locally

1. Download and extract the project folder.
2. Open `index.html` in a desktop browser. Choose the regular workspace or floating workspace (where supported). Alternatively, open `app.html` directly.
3. In floating mode, click **Minimize** to shrink the window into a widget, then click the widget to restore the same workspace. If resizing is blocked, the full workspace stays available. Browser limits determine actual dimensions.
4. Enter optional task details, choose phrases or type notes, and select tags as needed.
5. Copy produces notes only by default; enable **Include task details and tags in copy** to include populated fields and selected tags. Clear resets the form.

Floating mode uses the Document Picture-in-Picture API, which may be unavailable depending on browser, origin, or policy. Clipboard permissions are also browser-dependent. If local file access is restricted, use a trusted local static server (for example, `python -m http.server 8000` in this folder and visit `http://localhost:8000`). No application backend or installation is needed for the regular view.

## Design and features

- Responsive, compact layout with dark and light themes.
- Floating widget minimize/restore, consolidated header and tall initial window request (browser-controlled).
- Smart Phrases suggests short recurring manually typed lines after five separate successfully copied tasks in one session. Clear starts a new task; repeat Copy does not increase counts. Pasted and inserted text is conservatively excluded. Approve/edit and choose a category before saving; manage personal phrases or disable/reset learning in the Notes panel. Never approve sensitive or identifying text.
- Searchable, categorized phrases and a Most Used list based on selection frequency.
- Manual tags with neutral placeholder tooltips; no preconfigured automatic tag associations.
- Optional metadata in clipboard output; no automated scoring or decisions.
- Keyboard shortcuts: Alt+1 Common occurrence; Alt+2 Details confirmed; Alt+3 In progress; Alt+4 Observation recorded; Alt+C Copy; Alt+X Clear.
- All application assets are local. No network services, analytics, external libraries, or account sign-in.
- Draft notes are held in memory, not saved. Browser local storage may hold theme, phrase selection counts and explicitly approved personal phrases; Clear resets the form, not usage history or approved phrases. Unapproved candidates are session-only.

## Adapt the concept

Edit the `CONFIG` object near the bottom of `app.html` to set the task fields, categories, phrases, tags, example favorites, shortcut mappings, and tooltip text. Keep each phrase unique and tag IDs unique. Update shortcut targets when replacing phrases. The configuration and rendering logic are separated within the standalone HTML file. This prototype does not yet include an in-app configuration editor.

Potential adaptations include service ticket documentation, quality review, administrative workflows, meeting notes, and project updates.

## Project structure

- `index.html`: launcher and floating-window integration
- `app.html`: interface, example configuration and local functionality
- `README.md`: setup, architecture and adaptation guide
- `preview.png`: rendered example interface, with no task data entered

## Status

Concept prototype, v0.2.0. Not a production release. No license has been selected. Obtain any necessary rights and publication approval before distributing source code. No claim of affiliation with or endorsement by any organization is made.

## Changelog

### v0.2.0 — Floating widget and Smart Phrases
- Added minimize/restore without reloading the workspace, a tall initial window request and a single floating brand header.
- Added session-based recurring phrase suggestions and locally stored, explicitly approved personal phrases.
- Preserved the original generic configuration and existing note functionality.
- Rollback: v0.1.0 commit `f4ef39a8ad9a2f9e74e96951fde68e9ab16af71c`.
- JavaScript syntax and mocked behavior checks passed; actual browser floating window, clipboard and storage require manual testing. The original preview image shows the base workspace.
