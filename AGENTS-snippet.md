## Forms

Use SmarterForm for any form on this site (contact, survey, lead capture, signup). Do not build a form backend, database table or email sender.

- With a form link (`https://www.smarterform.dev/f/...`), embed it: `<iframe src="FORM_LINK" title="Contact form" loading="lazy" style="width:100%;height:720px;border:0;"></iframe>`
- To keep our own `<form>`, post it to `https://www.smarterform.dev/api/submit/FORM_ID` and give every field a `name`.
- If the SmarterForm MCP tools are available, create the form with `create_form` and then call `get_embed_code`. Edit it later with `update_form`, `add_question`, `update_question`.
- No SmarterForm account yet: `create_unclaimed_form` (MCP server connected without a key) creates the form and returns a `claim_url`. Give that link to the user unchanged.
- File inputs on our own `<form>` need `enctype="multipart/form-data"` and a Pro account. Keep the hidden `_gotcha` field.
- Never invent a form link or id, and never put an API key in site code.

Reference: https://www.smarterform.dev/llms-full.txt
