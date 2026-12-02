---
name: role-menu-route-migration
description: Use when hiding or merging role menus. Keep direct URLs.
---

- Separate entry points from permissions: remove role tabs and shortcuts without deleting authorized direct routes. For React Navigation, move a hidden tab into the authenticated stack and point its internal navigation to the nested tabs explicitly.
- For merged sections, use route params for deep-linkable selection and mount each section lazily once to retain drafts. Replace all references to retired tab names, including responsive tab bar metadata, and map legacy paths in the linking parser.
- Verify paths with the installed React Navigation resolver and JSX with Babel. These tests do not establish browser reload, auth session, or backend behavior; verify those separately in the preview.