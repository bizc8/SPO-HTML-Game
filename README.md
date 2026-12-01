# SharePoint Office Game

A small office adventure built as a single HTML file. Arrive without your badge, talk to Nora at reception, grab a coffee, and head to your workstation. With a configured document source and compatible SharePoint host data, the computer inside the game can display files from your document library.

The page opens directly into the game. The public HTML contains configuration placeholders so you can adapt it to your own site.

<img width="1278" height="608" alt="recepcionist" src="https://github.com/user-attachments/assets/44df0731-5f1d-46db-924b-95d55d014b8e" />

## What is included

| File | Purpose |
| --- | --- |
| [`Hello-SharePoint.html`](Hello-SharePoint.html) | The complete game, with embedded artwork, styling, JavaScript, and a document-source configuration block. |
| [`PROMPT.md`](PROMPT.md) | An optimized sequence of prompts for building, refining, and adapting the experience. |
| `screenshots/` | Canvas previews rendered from this public version of the game. |

## Try the game

Download `Hello-SharePoint.html` and open it in a desktop browser. No build step is needed to preview the game locally.

| Control | Action |
| --- | --- |
| **WASD** or **arrow keys** | Move around the office. |
| **P** | Talk to Nora, request a temporary badge, use a workstation, or interact with the coffee machine. |
| **Esc** | Close a conversation or leave the workstation. |

Start at reception. Approach Nora and press **P** to talk, then press **P** again to request a temporary badge. The badge opens the staff gate. Continue through the office to find a desk and the cafeteria.

The workstation's boot and sign-in sequence is a game animation. It does not request Microsoft credentials. This version uses keyboard controls.

Until you configure a document source, the workstation displays **“This copy does not have a document library configured.”** The rest of the game remains playable.

## Configure the placeholders in Visual Studio

Open `Hello-SharePoint.html` in **Visual Studio, VS Code, or another text editor**. Search for:

```text
DOCUMENT LIBRARY SETUP
```

The configuration block is near the top of the file. Replace these tokens with your own values:

| Placeholder | What to enter |
| --- | --- |
| `YOUR-TENANT` | Your tenant's hostname prefix, such as `contoso`. |
| `YOUR-SITE` | Your site's URL segment, such as `Demo`. Edit the full URL/path if your site uses a different structure. |
| `YOUR-LIBRARY-GUID` | The ID of the document library whose files should appear in the game, without braces. |

The tenant and site appear more than once, and the library GUID appears twice. Use the editor's **Find and Replace** to update each token throughout the configuration block, then check the four fields below.

### Keep these fields consistent

| Field | Required value |
| --- | --- |
| `webUrl` | The site containing the document library, without a trailing slash. |
| `listId` | That document library's GUID. |
| `listServerRelativeUrl` | The actual library root path, starting with `/`. Use its URL path, which can differ from its displayed title. |
| `spItemUrl` | The literal prefix `list:`, followed by the same `webUrl`, then `/`, then the same `listId`. |

The optional `label` controls the library name displayed above the document list when the declaration is available.

For example, a configuration using **fictional** values looks like this:

```html
<script type="application/json" class="ka-livedata-manifest" id="documents-source">
[
  {
    "kind": "list",
    "webUrl": "https://contoso.sharepoint.com/sites/Demo",
    "listId": "11111111-2222-3333-4444-555555555555",
    "listServerRelativeUrl": "/sites/Demo/Shared Documents",
    "spItemUrl": "list:https://contoso.sharepoint.com/sites/Demo/11111111-2222-3333-4444-555555555555",
    "select": ["ID", "FileLeafRef", "FileRef", "FSObjType"],
    "label": "Shared Documents"
  }
]
</script>
```

Keep the quotes, commas, and surrounding array intact. Save the file as `.html` after editing. Keep the placeholder version in your public repository and create a configured copy for the site where you will use it.

### Find the document library ID

1. Open the document library you want to show in the game, for example **Shared Documents**.
2. Select **Settings → Library settings → More library settings**, if that last option appears.
3. On the full settings page, copy the browser's address and locate `List=`.
4. Take the value immediately after `List=`, stopping before the next `&` or the end of the URL.
5. Remove `%7B` and `%7D`, or literal `{` and `}` if already decoded. Replace any `%2D` with an ordinary hyphen.

Example:

```text
URL parameter:
List=%7B11111111-2222-3333-4444-555555555555%7D

Value for listId:
11111111-2222-3333-4444-555555555555
```

Use the ID of the **document library you want to read**. **Site Pages** is where you upload the HTML; it has its own separate ID.

See Microsoft's guidance on [library settings navigation](https://support.microsoft.com/en-us/sharepoint/lists/sharepoint-sharing-and-permissions/customize-permissions-for-a-sharepoint-list-or-library), [finding a library ID](https://learn.microsoft.com/en-us/answers/questions/5267207/how-can-i-find-the-library-id-on-our-sharepoint-si), and [encoded GUID characters](https://learn.microsoft.com/en-us/answers/questions/1182602/how-to-get-the-list-guid-in-sharepoint).

## Upload to SharePoint

HTML pages must be available and allowed on the site, and you need the appropriate page-authoring permissions.

1. Open the site's **Site Pages** library.
2. Select **Create or upload → Upload HTML page**.
3. Choose your configured `Hello-SharePoint.html` file.
4. Open the uploaded page, review it, and select **Publish** when ready.
5. Reach the workstation and check that a known file from your document library appears and opens correctly.

Uploading an existing HTML file through the Site Pages library does not require a Microsoft 365 Copilot license. For availability, permissions, and the current upload workflow, see [Microsoft's HTML-page guide](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages).

## How the document connection works

In the SharePoint HTML viewer, this example reads document information supplied by the host for the configured source. It expects an entry in `window.__LD_RESULTS__` keyed by `spItemUrl`, with a JSON `content` value containing `headers` and `rows`.

Those names describe this example's implementation. They are not presented here as a stable public SDK. The source definition identifies the intended library; the host still needs to supply compatible data. Verify the connection on the site you plan to use.

Filenames appear inside the game. Selecting a document opens the actual SharePoint file in a **new browser tab**. The public template does not contain sample documents or a connection to the original author's tenant.

The source also retains a separate same-origin library reader for an HTML copy actually served from its configured SharePoint origin. It does not run when configuration is missing. In viewer mode, file management remains read-only; manage files through the document library.

## Office preview

![The player inside the office after receiving a temporary badge, standing near a workstation.](screenshots/office.png)

These previews are rendered directly from the game's canvas drawing code and embedded artwork. They show the reception and office scenes, without HTML dialogue overlays or live SharePoint data. Check the uploaded page in your browser to verify the complete interface and document connection.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| **This copy does not have a document library configured.** | Replace the placeholders, use a valid site URL and library GUID, and keep `spItemUrl` consistent with both. Save and reopen the file. |
| **SharePoint did not supply document data for this library.** | Confirm the site and library values, your access to that library, and whether the viewer supplies the data format expected by this example. |
| An empty file list | Check that the source library contains files visible to your account and that the host returned them. The game skips folder rows. |
| The game opens locally but documents do not appear | A local preview does not establish a SharePoint document connection. Test the configured file in your SharePoint environment. |
| A document link is blocked | Confirm the destination is permitted by your site's link settings. Microsoft's HTML-page guide describes the relevant restrictions. |

## Build or customize your own version

Open [`PROMPT.md`](PROMPT.md). Start with **Prompt 1** to build a new variation, or attach this HTML to your coding assistant and use **Prompt 3** to adapt the document source.

The prompts are an improved build sequence based on the demo. They explain how to preserve the game while making focused changes and how to distinguish a local preview from a verified SharePoint connection.
