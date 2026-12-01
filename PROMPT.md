# Build a SharePoint HTML office game

This guide contains an optimized prompt sequence for creating and adapting the office game in `Hello-SharePoint.html`. It is a reusable build guide, not a transcript of the original conversation. The finished demo was developed through several iterations; generated artwork and code will vary.

The idea: arrive at an office without your badge, talk to Nora at reception, collect a temporary badge, grab a coffee, and use your workstation to find a real SharePoint document.

## How to use these prompts

1. Start a conversation with your AI coding assistant and paste **Prompt 1** to build the game.
2. Open the generated HTML and try the complete journey. Use **Prompt 2** to refine the visual design and interactions.
3. For real documents, attach the repository's `Hello-SharePoint.html` as a reference and use **Prompt 3**. Also attach your latest generated HTML and identify it as the file to update.
4. Use **Prompt 4** for a final review, then test the uploaded page in your own SharePoint site.

If you want to adapt the existing demo, attach `Hello-SharePoint.html` and start with Prompt 3. Reuse the visual refinement prompt only for changes you want.

Keep the latest HTML in the conversation. Ask for a complete updated file after each change and save a working copy before the next iteration. Paste one prompt at a time.

### SharePoint environment

Microsoft documents HTML pages as sandboxed content: live data is supported, while arbitrary fetch requests, outbound API calls, and `localStorage` are unavailable. Office documents and PDFs can open in a new tab; inline document display is not supported. See the [current HTML-page documentation](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages).

The repository's HTML expects a particular host-supplied data structure. Prompt 3 describes that implementation; it is not a claim that those internal names are a stable public API or that every site supplies the same data. Verify the document connection in the actual viewer you will use.

## Prompt 1 — Build the playable game

Copy the following prompt:

```text
Create a complete, polished 2D office game in one self-contained HTML file named Hello-SharePoint.html. It will eventually be uploaded as an HTML page in SharePoint. Build the playable experience now, with an isolated document adapter that we can connect to the repository's SharePoint implementation in a later step.

CONCEPT
The player arrives at work without their badge. They speak to Nora at reception, receive a temporary badge, enter the office, optionally get coffee, and sit at a workstation. The workstation displays a document list. The experience should suggest a playful approach to employee onboarding.

DELIVERY
- Put all HTML, CSS, JavaScript, and artwork in this one file.
- Use vanilla JavaScript and Canvas 2D for the game. Draw the environment and sprites procedurally, and use inline SVG or CSS for small decorative elements.
- Use system fonts. Do not introduce a build step, npm packages, external assets, module imports, SPFx, or a backend.
- Fully implement the gameplay. Do not leave unfinished functions or replace working sections with comments such as "rest of code here."
- Keep game state in memory so the experience does not require browser storage.

VISUAL DIRECTION
- Create a modern dark page with deep plum backgrounds, warm cream and peach accents, and muted sage details.
- Add a small, cheerful animated waffle logo in the top banner, without accompanying logo text. Respect reduced-motion preferences.
- Below it, show a large "Hello" greeting. Provide a function that can accept a genuine first name when one is supplied; otherwise leave the greeting as "Hello." Do not invent a person's name or scrape the surrounding SharePoint page.
- Add a small countdown to the next January 1 using the viewer's local time. Handle the year changing correctly.
- Place the game in a polished frame with a responsive 16:9 viewport and a 1280 × 720 logical canvas.
- Use cohesive pixel-style artwork: a nerdy office-worker character, a clearly distinguishable female receptionist, readable furniture, subtle shadows, and consistent sprite scale.
- Make the office a horizontally scrolling world with five connected areas: reception, workstations, meeting room, lounge, and cafeteria. Keep navigation obvious and the route to the desk short enough for a demonstration.
- Favor restrained colors and clear silhouettes. Keep decorative details from hiding doors, the player, or interaction targets.

GAMEPLAY
- Movement: WASD and arrow keys. Interaction: P. Close dialogue or leave the workstation: Escape.
- Start in reception. A staff gate blocks entry to the rest of the office until the player obtains a temporary badge.
- When the player approaches Nora, show a small contextual "P · Talk" prompt. Give her two or three short, friendly lines about the forgotten badge. A deliberate subsequent press of P grants the badge and unlocks the staff gate.
- Implement collisions with walls, furniture, and the locked gate. The camera follows the player and stays within the world bounds.
- Near a usable desk, show "P · Use computer." Entering the workstation opens a pixel-style computer view with a brief simulated boot animation, then a document list.
- The computer animation is part of the game. It must not ask for credentials or impersonate a real Microsoft sign-in screen.
- At the cafeteria machine, P gives the character a coffee. Show a small cup while carrying it and allow drinking it at the desk.
- Returning from the workstation restores the character to the desk area without restarting the game or losing the badge.

INPUT AND ACCESSIBILITY
- Make the game focusable and show a visible focus indicator. Display the controls near the game.
- Intercept movement keys only while the game has focus. Reset held keys when focus is lost.
- Normalize diagonal movement, use frame-time-based movement, and avoid repeated P events advancing several dialogue steps at once.
- Render dialogue, document links, and buttons as accessible HTML overlays rather than canvas-only text. Support Tab navigation for those controls and return focus sensibly when an overlay closes.
- Let the page resize without cropping dialogue. This is a desktop keyboard demo; do not imply that touch controls exist unless you implement them.

DOCUMENT ADAPTER FOR THIS FIRST VERSION
- Keep document loading separate from rendering and gameplay. Use one async adapter that returns normalized document objects with id, name, and url fields.
- Initially return three clearly labelled sample filenames, such as Team Handbook.pdf, First Week Checklist.docx, and Useful Links.txt.
- Show a visible "Sample documents" label. These are previews; do not invent working SharePoint links or imply a live connection.
- Implement loading, empty, and unavailable states so they can be used by the real adapter later.
- Keep this tutorial version focused on browsing and opening documents.

CODE QUALITY
- Organize the script into configuration, game state, input, world drawing, interactions, document adapter, and initialization.
- Keep configuration together and use understandable names.
- Use one animation loop and avoid adding duplicate event listeners when reopening the workstation.
- Use textContent for document names and other supplied text.
- Keep technical diagnostics out of the normal player experience.

Return the complete HTML file. After the file, briefly explain how to open it, the controls, and which checks you actually performed. State clearly that this first version uses sample documents. If file attachments are unavailable, return the complete HTML in one code block.
```

**Checkpoint:** walk to Nora, obtain the badge, reach the desk, open the sample list, close it, and get a coffee. Fix a broken interaction before adding real documents.

## Prompt 2 — Refine the design and interactions

Attach the latest HTML. A screenshot of the current result is useful if you want specific visual changes.

```text
Refine the attached HTML office game while preserving its existing working features and data-source contract. Use the attached file as the source of truth and make focused changes.

Please improve these areas:
1. Give the office a cohesive visual style: consistent sprite scale, restrained colors, recognizable furniture, clean lighting, and clear walking routes.
2. Make the player and Nora expressive and easy to distinguish. Keep the receptionist exchange short and the temporary-badge step obvious.
3. Improve the camera and collisions so movement feels smooth and the player cannot become trapped behind furniture or cross the locked staff gate.
4. Keep contextual P prompts close to the relevant interaction. Prevent overlapping prompts, repeated dialogue advances, and movement while an overlay is active.
5. Make the workstation feel like a small computer inside the office. Keep document names readable, with a scrollable HTML list and a clear way to return to the game.
6. Check the page at a narrow viewport and at typical desktop widths. Keep text readable and dialogue inside the visible area.
7. Preserve the waffle logo, greeting fallback, countdown, badge, coffee interaction, and established keyboard controls.

Keep the deliverable as one HTML file and preserve the current document adapter. If real library data has already been connected, do not replace it with sample data. If you cannot inspect the rendered result, explain what still needs visual checking rather than claiming to have viewed it.

Return the complete updated HTML and a short list of the changes made.
```

## Before Prompt 3 — Collect the library values

Use the document library whose files should appear in the workstation. The HTML is uploaded to **Site Pages**; the document source can be **Shared Documents** or another chosen library.

| Placeholder | Value to supply |
| --- | --- |
| `<SITE_URL>` | The site containing the document library, for example `https://contoso.sharepoint.com/sites/Demo`, without a trailing slash. |
| `<LIBRARY_GUID>` | The library ID, without braces, for example `11111111-2222-3333-4444-555555555555`. |
| `<LIBRARY_ROOT_PATH>` | The actual server-relative library root, for example `/sites/Demo/Shared Documents`. Use its URL path, which can differ from its displayed name. |
| `<LIBRARY_LABEL>` | The name to show above the file list, such as `Shared Documents`. |

These examples are fictional. Substitute your own values when generating a site-specific copy. Keep placeholders or clearly marked examples in a public template.

### Find the library ID

1. Open the target document library.
2. Select **Settings → Library settings → More library settings**, if that last option appears.
3. Copy the full settings-page URL and find `List=`.
4. Copy the value after `List=`, ending before the next `&` or the end of the URL.
5. Remove `%7B` and `%7D`, or literal `{` and `}` if already decoded. Convert `%2D` to an ordinary hyphen if present.

For example, `List=%7B11111111-2222-3333-4444-555555555555%7D` gives the ID `11111111-2222-3333-4444-555555555555`.

References: [Library settings navigation](https://support.microsoft.com/en-us/sharepoint/lists/sharepoint-sharing-and-permissions/customize-permissions-for-a-sharepoint-list-or-library), [finding the library ID](https://learn.microsoft.com/en-us/answers/questions/5267207/how-can-i-find-the-library-id-on-our-sharepoint-si), and [encoded GUID characters](https://learn.microsoft.com/en-us/answers/questions/1182602/how-to-get-the-list-guid-in-sharepoint).

## Prompt 3 — Connect the document library

Attach the repository's `Hello-SharePoint.html` as the integration reference. If you generated a new design, also attach that version and identify it as the target. Replace the four placeholders below before sending the prompt.

```text
Connect the workstation document list in my target HTML to the SharePoint library below. Use the attached repository HTML as the reference for the existing data adapter. Preserve the target game's layout, controls, and interactions.

SITE_URL: <SITE_URL>
LIBRARY_GUID: <LIBRARY_GUID>
LIBRARY_ROOT_PATH: <LIBRARY_ROOT_PATH>
LIBRARY_LABEL: <LIBRARY_LABEL>

CONFIGURATION
The reference file declares a JSON source near the top of the HTML:

<script type="application/json" class="ka-livedata-manifest" id="documents-source">
[
  {
    "kind": "list",
    "webUrl": "<SITE_URL>",
    "listId": "<LIBRARY_GUID>",
    "listServerRelativeUrl": "<LIBRARY_ROOT_PATH>",
    "spItemUrl": "list:<SITE_URL>/<LIBRARY_GUID>",
    "select": ["ID", "FileLeafRef", "FileRef", "FSObjType"],
    "label": "<LIBRARY_LABEL>"
  }
]
</script>

Keep this as a static JSON declaration so it is present before the game's JavaScript runs. Use it as the source of configuration for the adapter rather than maintaining a second set of site values. Validate the supplied URL, GUID, and root path and handle missing configuration visibly.

Preserve the reference's source-resolution behavior: read the declared manifest first. If the viewer has consumed it, recover the source only when exactly one list source key exists in window.__LD_RESULTS__ and its URL and GUID are valid. That recovered source is sufficient for reading its host entry; do not invent a missing library root. If the source is missing or ambiguous, show an unavailable state rather than guessing.

The webUrl, listId, listServerRelativeUrl, and spItemUrl must describe the same library. Build the spItemUrl value as the literal prefix "list:" plus webUrl plus "/" plus listId. Preserve the array around the single source object.

REFERENCE DATA CONTRACT
Inspect the attached HTML before implementing the adapter. In its viewer mode, the code expects the following host-supplied entry:

window.__LD_RESULTS__?.[sourceSpec.spItemUrl]

The entry's content field is a JSON string containing headers and rows arrays. Rows are arrays aligned with the headers; the requested columns are ID, FileLeafRef, FileRef, and FSObjType. The reference also checks error, errorCode, and warning.

Treat these names as the observed contract of the attached example, not a universal public SharePoint SDK. Do not create a fake host result object or claim that declaring a manifest proves the host supplied data. If the reference does not contain this contract, identify the mismatch before changing the integration.

IMPLEMENTATION
- Read the real host entry when the workstation opens. Validate the payload and find columns by their header names, not hard-coded positions.
- Convert valid file rows into the document objects used by the UI. Exclude folders. Handle a missing name, path, or required column without crashing.
- Render filenames using textContent. Build links from validated file paths and the configured SharePoint origin; handle spaces, Unicode, and encoded characters without double encoding. Reject unexpected origins, protocol-relative paths, and non-HTTP URL schemes.
- Open valid document links in a new tab using target="_blank" and rel="noopener noreferrer".
- Show a useful loading, empty, unavailable, or error state as appropriate. Preserve host warnings. A missing host entry is not proof that the library is empty.
- Show at most 50 supplied rows at a time with Load more. Do not describe local batching as fetching additional server pages or proving that every library file was returned.
- In this connected version, remove the sample documents. If live data is unavailable, show the unavailable state rather than silently substituting sample filenames.
- Keep this tutorial version read-only: list and open documents. Omit recycling controls and credential-entry interfaces.
- Do not add arbitrary REST/Graph calls as a fallback inside the viewer. Do not try to access parent-page DOM, bypass the sandbox, or guess additional host APIs.
- Use a neutral greeting unless the actual runtime provides a supported source of the user's first name.

Return the complete updated HTML. Briefly identify the fields changed, the adapter used, and how I can check the connection in SharePoint. Distinguish code inspection from a real tenant test; do not claim the connection has been verified unless you actually observed it working there.
```

**Checkpoint:** upload the configured file to your test site, reach the workstation, and confirm that a known document appears and its actual SharePoint file opens. The source definition identifies the library; a successful runtime check establishes that the viewer delivered its data.

## Prompt 4 — Review the final HTML

Attach the latest HTML and any observations from your SharePoint test.

```text
Review the attached HTML as the final version of this office-game demo. Fix concrete defects while preserving the intended design and the current SharePoint data adapter.

Check the following:
- The file is complete and self-contained, with valid markup and JavaScript and no accidental external dependencies.
- Initialization creates only one game loop, countdown timer, and set of input handlers.
- WASD/arrows, P, and Escape work predictably; losing focus clears held keys.
- The staff gate is locked before the badge and accessible afterward. Collision geometry leaves a reachable route through each room.
- Nora's dialogue, coffee interaction, workstation boot animation, and return-to-game behavior cannot trap the player.
- Text, focus indicators, dialogue, and document links remain usable when the page is resized.
- The source manifest contains matching site/library values and the adapter handles invalid configuration and malformed or unavailable data.
- Filenames are rendered safely; document links point to the intended SharePoint origin and open correctly in a new tab.
- Sample documents cannot be confused with live data. Errors do not appear as an empty library or a successful connection.
- The greeting handles unavailable user information gracefully.
- No real credentials, access tokens, or unintended tenant-specific values are embedded in a public template.

Where execution tools are available, inspect the rendered page and exercise the game interactions. If the SharePoint host is unavailable, use labelled test fixtures only for adapter checks and do not leave them in the final connected file.

Return a complete corrected HTML file if changes are needed. Summarize actual fixes and identify any remaining checks that require my SharePoint site. Do not claim a successful tenant test based only on static review or fixtures.
```

### Final manual check

- Play the entire journey once without refreshing the page.
- Check the same filename in the source library and in the workstation.
- Open the file and confirm that it is the intended document.
- Check the unavailable-data state using a separate test copy or fixture.
- Review the public template's example configuration and remove any site-specific information you do not intend to publish.

For upload and publishing steps, follow [Microsoft's HTML-page guide](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages). Feature availability and site permissions must be checked in the site you use.

## Optional — Fix a specific problem

Use this after trying the file. Replace the bracketed sections with what you actually observed.

```text
Fix one specific issue in the attached HTML while preserving the working game and its existing data adapter.

Environment: [local browser preview or the SharePoint HTML viewer]
Steps to reproduce: [exact actions]
Expected result: [what should happen]
Actual result: [what happened]
Error text: [exact message, if available]
Screenshot: [attach one if useful]

Find the likely cause from the supplied code and evidence. Make the smallest coherent fix and return the complete updated HTML. Do not mask the issue by substituting sample data, removing the affected interaction, or inventing a new integration method. State any uncertainty and explain how I can verify the fix.
```

## Sources and scope

- **Project reference:** `Hello-SharePoint.html` in this repository. Its source declaration and host-data reader are implementation details of this example.
- **Microsoft Support:** [Create, upload, edit, and publish HTML pages in SharePoint](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages) — hosting workflow and platform limitations.
- **Microsoft Support:** [Customize permissions for a SharePoint list or library](https://support.microsoft.com/en-us/sharepoint/lists/sharepoint-sharing-and-permissions/customize-permissions-for-a-sharepoint-list-or-library) — navigation to library settings.
- **Microsoft Q&A:** [Find the library ID](https://learn.microsoft.com/en-us/answers/questions/5267207/how-can-i-find-the-library-id-on-our-sharepoint-si) and [decode a list GUID](https://learn.microsoft.com/en-us/answers/questions/1182602/how-to-get-the-list-guid-in-sharepoint) — settings-URL extraction.

These prompts are designed to produce a focused, reproducible starting point. They have been checked against the repository source and platform guidance; each generated implementation still needs to be exercised in its target environment.
