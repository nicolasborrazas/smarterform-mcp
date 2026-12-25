---
name: smarterform
description: Adds a working form to a website with SmarterForm. Use when the user wants a contact form, survey, lead capture, quote request, booking request, feedback form or newsletter signup on their site, or when an existing HTML form needs somewhere to send its answers without building a backend.
---

# Add a form with SmarterForm

SmarterForm hosts forms and stores the answers. The site only embeds the form or posts to it. Do not build a backend, database table or email sender.

## Choose the path

1. **The user gave a form link** (`https://www.smarterform.dev/f/...`): embed it. No key needed.
2. **No form yet, and SmarterForm tools are available** (`create_form`, `get_embed_code`...): create it with `create_form`, then call `get_embed_code` and embed it.
3. **The site already has its own `<form>` and the user wants to keep it**: use the HTML backend.
4. **No form, and the user has no SmarterForm account or key**: connect the MCP server without a key and call `create_unclaimed_form` (see "Without an account"). If you cannot use MCP, ask the user to create a form free at https://www.smarterform.dev and send you its link.

Never invent a form link, id or claim link.

## Embed a form

HTML:

```html
<iframe src="FORM_LINK" title="Contact form" loading="lazy" style="width:100%;height:720px;border:0;"></iframe>
```

In JSX, write `style={{ width: "100%", height: 720, border: 0 }}`.

- Put it in the existing contact section, replacing any placeholder form. If there is none, add a section before the footer.
- Container about 720px wide, centred, full width on phones. No fixed small height, no `overflow: hidden`.
- Do not style the inside of the iframe.
- If the site sets a Content-Security-Policy, add `https://www.smarterform.dev` to `frame-src`.

To let the box grow with the form, use the script instead. `FORM_ID` is what follows `/f/` in the link (`s/name` for custom links):

```html
<div data-sf-form="FORM_ID" data-sf-height="520"></div>
<script async src="https://www.smarterform.dev/embed.js"></script>
```

`data-sf-mode` accepts `popup` and `slider` on a button. They need the form owner to have Pro; without it the form is shown inline.

## Use the site's own form

Create the endpoint with the `create_headless_form` tool, or ask the user to choose "I already have a form on my site" in their dashboard. Then:

```html
<form action="https://www.smarterform.dev/api/submit/FORM_ID" method="POST">
  <label>Name <input type="text" name="name" required></label>
  <label>Email <input type="email" name="email" required></label>
  <label>Message <textarea name="message" required></textarea></label>
  <input type="text" name="_gotcha" tabindex="-1" autocomplete="off" style="position:absolute;left:-9999px" aria-hidden="true">
  <button type="submit">Send</button>
</form>
```

- Every field needs a clear `name`: it becomes the column title.
- With `fetch`, send JSON with `Content-Type` and `Accept` set to `application/json`. Success is `{ "ok": true }`.
- `_next` (hidden field, `_redirect` also works) opens a page of the same site after sending. With Pro it can also be the form's redirect address or a page of an origin allowed with `update_form`.
- File inputs need the owner to have Pro: add `enctype="multipart/form-data"`. Up to 5 files of 4 MB (PDF, images, office documents, ZIP). Without Pro, a form that carries a file is refused, so ask the user before adding a file field.
- With Pro, the form's confirmation email goes to the person when the answer has an email address (`update_form`, `autoresponder`).
- Fields are learned for 24 hours after the first answer, then locked. Finish the field names before testing, and send one test with every field filled in.

## Change a form later

With the MCP tools and a key: `get_form` returns the question ids; `add_question`, `update_question`, `delete_question` and `reorder_questions` edit a hosted form; `update_form` changes the title, closing rules and, with Pro, the redirect and the confirmation email; `unpublish_form` closes it and `publish_form` reopens it. Reading answers (`list_responses`, `get_response`) and webhooks (`create_webhook`) need Pro. Ask the user before any `delete_` tool.

## Without an account

If the user has no SmarterForm account, connect the public address of the server, which takes no key:

```bash
claude mcp add --transport http smarterform-public https://www.smarterform.dev/api/mcp/public
```

Only `create_unclaimed_form` and `get_integration_guide` work then. `create_unclaimed_form` takes `type: "hosted"` (send `title` and `questions`) or `type: "own_html"` (an endpoint for the site's own form) and returns the code plus a `claim_url`.

1. Add the returned code to the site.
2. Give the user the `claim_url` exactly as returned and tell them to open it within 7 days: they sign up free and the form and its answers move to their account.
3. Until then the form stores at most 20 answers and sends no email. After 7 days an unclaimed form is deleted.

## Connect the MCP server

The user creates a key in SmarterForm, Settings, "Connect your AI". Then, for Claude Code:

```bash
claude mcp add --transport http smarterform https://www.smarterform.dev/api/mcp --header "Authorization: Bearer sf_YOUR_API_KEY"
```

Other apps: https://www.smarterform.dev/docs/mcp. Never write the key into site code or commit it.

## Check before finishing

1. The page has exactly one iframe (or form action) with the exact link or address.
2. Nothing else on the page changed.
3. Tell the user where the form is and ask them to send a test answer on the published site.

## If something fails

- Empty box in a preview: previews often block other sites. Check the published page, then the Content-Security-Policy.
- "Form not available": the form is a draft. Use `publish_form` or ask the user to press Publish.
- `404` from `/api/submit`: wrong id, or the form was not created as "my own form".
- `429`: too many tests in a minute. Wait and retry.
- "lacks the scope": the key cannot do that. The user creates a new one in "Connect your AI".
- "needs a SmarterForm API key": the server is connected without a key. Only `create_unclaimed_form` works that way.
- "requires SmarterForm Pro": tell the user; do not retry.

Full reference: https://www.smarterform.dev/llms-full.txt
