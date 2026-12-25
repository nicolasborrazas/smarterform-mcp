# SmarterForm MCP server, skill and prompts

Add a working form to a website built with AI (Lovable, v0, Bolt, Cursor, Replit, Claude Code, ChatGPT) without building a backend. [SmarterForm](https://www.smarterform.dev) hosts the form, stores the answers and emails you when one arrives.

This repository holds everything an AI assistant needs:

- the address and setup of the **remote MCP server** (27 tools),
- a **Claude skill** (`skills/smarterform/SKILL.md`),
- a **Cursor rule** (`.cursor/rules/smarterform.mdc`),
- **copy-paste prompts** for each tool (`prompts/`),
- **example HTML forms** (`examples/`).

The server itself runs at `https://www.smarterform.dev/api/mcp`. There is nothing to install or host.

[Español](#español)

## Fastest: one sentence, no account

Paste this into the AI that is building your site (Lovable, Bolt, v0, ChatGPT, Claude, Cursor):

```
Add a contact form to my site following the instructions at https://www.smarterform.dev/ai
```

The AI reads the instructions, creates a working form endpoint, connects your form to it and gives you a link. Open the link to keep the form and get every message by email. Until you open it, the form keeps up to 20 messages for 7 days.

The same thing without a key through MCP: `https://www.smarterform.dev/api/mcp/public` (two tools: `create_unclaimed_form`, `get_integration_guide`).

## Three ways to add a form

| Your situation | What to do |
| --- | --- |
| You have a form link (`https://www.smarterform.dev/f/...`) | Paste the prompt for your tool from [`prompts/`](prompts/). No key needed. |
| Your site has its own `<form>` and you want to keep it | Point it at `https://www.smarterform.dev/api/submit/FORM_ID`. See [`prompts/own-html-form.md`](prompts/own-html-form.md) and [`examples/`](examples/). |
| You want your AI to create and edit forms | Connect the MCP server (below). |

## Connect the MCP server

Transport: Streamable HTTP, JSON answers, no sessions. Sign-in: `Authorization: Bearer <key>`. Create the key in SmarterForm, **Settings → Connect your AI** (free accounts included).

**Claude Code**

```bash
claude mcp add --transport http smarterform https://www.smarterform.dev/api/mcp --header "Authorization: Bearer sf_YOUR_API_KEY"
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "smarterform": {
      "url": "https://www.smarterform.dev/api/mcp",
      "headers": {
        "Authorization": "Bearer sf_YOUR_API_KEY"
      }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "smarterform": {
      "type": "http",
      "url": "https://www.smarterform.dev/api/mcp",
      "headers": {
        "Authorization": "Bearer sf_YOUR_API_KEY"
      }
    }
  }
}
```

or from a terminal:

```bash
code --add-mcp '{"name":"smarterform","type":"http","url":"https://www.smarterform.dev/api/mcp","headers":{"Authorization":"Bearer sf_YOUR_API_KEY"}}'
```

**Claude Code project file** (`.mcp.json`)

```json
{
  "mcpServers": {
    "smarterform": {
      "type": "http",
      "url": "https://www.smarterform.dev/api/mcp",
      "headers": {
        "Authorization": "Bearer sf_YOUR_API_KEY"
      }
    }
  }
}
```

**Claude Desktop** (`claude_desktop_config.json`). Claude Desktop starts local servers from this file, so a remote server needs the open-source [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge and Node.js:

```json
{
  "mcpServers": {
    "smarterform": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://www.smarterform.dev/api/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer sf_YOUR_API_KEY"
      }
    }
  }
}
```

Replace `sf_YOUR_API_KEY` with your key. Never commit a file that contains it, and never put it in code that runs in a browser.

### No account yet? The claim link

Connect the public address of the server, which takes no key and no sign-in:

```bash
claude mcp add --transport http smarterform-public https://www.smarterform.dev/api/mcp/public
```

Only two tools exist then: `get_integration_guide` and `create_unclaimed_form`. `create_unclaimed_form` creates a working form (hosted, or an endpoint for your site's own HTML form) and returns a `claim_url`. Open it within 7 days and sign up free: the form and the answers it already received move to your account.

- The link works once. After 7 days an unclaimed form and its answers are deleted.
- Until it is claimed, the form stores at most 20 answers, sends no email and runs no integration.
- Up to 5 forms an hour and 10 a day from one network address. Free question types only.

## Tools

With a key (26):

| Tool | What it does | Permission |
| --- | --- | --- |
| `create_form` | Create a form | `write:forms` |
| `create_form_from_description` | Create a form from a description (AI) | `write:forms` |
| `list_templates` | List form templates | `read:forms` |
| `create_form_from_template` | Create a form from a template | `write:forms` |
| `create_headless_form` | Create a backend for the site's own HTML form | `write:forms` |
| `list_forms` | List the user's forms | `read:forms` |
| `get_form` | Get one form | `read:forms` |
| `get_embed_code` | Get the code to add a form to a site | `read:forms` |
| `publish_form` | Publish a form | `write:forms` |
| `get_responses_summary` | Summarise a form's responses | `read:submissions` |
| `get_form_analytics` | Get a form's numbers | `read:submissions` |
| `update_form` | Change a form's title or settings | `write:forms` |
| `unpublish_form` | Stop a form from accepting answers | `write:forms` |
| `duplicate_form` | Copy a form | `write:forms` |
| `add_question` | Add a question to a form | `write:forms` |
| `update_question` | Change a question | `write:forms` |
| `delete_question` | Delete a question | `write:forms` |
| `reorder_questions` | Reorder a form's questions | `write:forms` |
| `list_responses` | List a form's responses | `read:submissions` |
| `get_response` | Get one response | `read:submissions` |
| `delete_response` | Delete one response | `write:submissions` |
| `set_notification_email` | Turn the new-response email on or off | `write:forms` |
| `list_webhooks` | List a form's webhooks | `read:forms` |
| `create_webhook` | Send new responses to a URL | `write:forms` |
| `delete_webhook` | Remove a webhook | `write:forms` |
| `get_integration_guide` | How to add a SmarterForm form to a site | `read:forms` |

Without a key (2):

| Tool | What it does |
| --- | --- |
| `get_integration_guide` | How to add a SmarterForm form to a site |
| `create_unclaimed_form` | Create a form without an account (claim link) |

Keys made in "Connect your AI" hold `read:forms`, `write:forms` and `read:submissions`. `delete_response` needs `write:submissions`, which only a key created in the form editor under Integrations → REST API (Pro) can have.

### Free and Pro

- **Free**: create, publish, edit, copy and close forms; the HTML endpoint with spam trap and JSON mode; a form's numbers; the new-response email to your account address. 100 readable responses a month. Up to 30 forms a day through the API; forms written by AI from a description, 3 in total.
- **Pro** ($10 a month, 14-day trial without a card): reading responses through MCP and the API, webhooks, file uploads and allowed redirects on your own HTML form, the confirmation email to the person who answered.

## Your own HTML form

```html
<form action="https://www.smarterform.dev/api/submit/FORM_ID" method="POST">
  <label>Name <input type="text" name="name" required></label>
  <label>Email <input type="email" name="email" required></label>
  <label>Message <textarea name="message" required></textarea></label>
  <!-- Spam trap: leave it empty and hidden. -->
  <input type="text" name="_gotcha" tabindex="-1" autocomplete="off" style="position:absolute;left:-9999px" aria-hidden="true">
  <button type="submit">Send</button>
</form>
```

- Accepts `application/x-www-form-urlencoded`, `multipart/form-data` and JSON, from any origin.
- `_gotcha`: hidden spam trap. Leave it empty.
- `_next` (or `_redirect`): page to open after sending. Any plan: a page of the same site. Pro: also the form's redirect address or a page of an origin the owner allowed. Anything else is ignored.
- `_replyto`: the person's email, if your email field has an unusual name.
- JSON mode: send JSON (or `Accept: application/json`) and read `{ "ok": true }` or `{ "ok": false, "error": "..." }`.
- Files (Pro): `enctype="multipart/form-data"`, up to 5 files of 4 MB each, 4.3 MB per submission. PDF, images, text, CSV, office documents and ZIP.
- Fields are learned from the input names for 24 hours after the first answer, then the list is locked.

Examples: [contact form](examples/contact-form.html), [file upload (Pro)](examples/file-upload-form.html), [fetch without reload](examples/fetch-form.html).

## The skill and the rule

- **Claude Code / Claude skills**: copy `skills/smarterform` into `.claude/skills/` of your project (or `~/.claude/skills/`). Also available as a zip: https://www.smarterform.dev/skills/smarterform.zip
- **Cursor**: copy `.cursor/rules/smarterform.mdc` into your project.
- **Other agents** (AGENTS.md, Replit, Windsurf...): paste [`AGENTS-snippet.md`](AGENTS-snippet.md) into your agent instructions file.

## REST API

Every tool that works on a form has a REST twin that returns the same object. OpenAPI 3.1: https://www.smarterform.dev/api/v1/openapi.json

- `GET /api/v1/forms/{formId}/analytics` → `get_form_analytics`
- `POST /api/v1/forms/{formId}/duplicate` → `duplicate_form`
- `POST /api/v1/forms/{formId}/unpublish` → `unpublish_form`
- `PATCH /api/v1/forms/{formId}/settings` → `update_form`
- `POST /api/v1/forms/{formId}/questions` → `add_question`
- `PUT /api/v1/forms/{formId}/questions/order` → `reorder_questions`
- `PATCH /api/v1/forms/{formId}/questions/{questionId}` → `update_question`
- `DELETE /api/v1/forms/{formId}/questions/{questionId}` → `delete_question`
- `GET /api/v1/forms/{formId}/responses` → `list_responses`
- `GET /api/v1/forms/{formId}/responses/{responseId}` → `get_response`
- `DELETE /api/v1/forms/{formId}/responses/{responseId}` → `delete_response`
- `PUT /api/v1/forms/{formId}/notifications` → `set_notification_email`
- `GET /api/v1/forms/{formId}/webhooks` → `list_webhooks`
- `POST /api/v1/forms/{formId}/webhooks` → `create_webhook`
- `DELETE /api/v1/forms/{formId}/webhooks/{webhookId}` → `delete_webhook`
- `POST /api/v1/unclaimed-forms` (no key) → `create_unclaimed_form`

Full reference for assistants: https://www.smarterform.dev/llms-full.txt

## Español

Añade un formulario que funciona a una web hecha con IA (Lovable, v0, Bolt, Cursor, Replit, Claude Code, ChatGPT) sin montar un backend. [SmarterForm](https://www.smarterform.dev/es) aloja el formulario, guarda las respuestas y te avisa por correo cuando llega una.

**Tres caminos**

1. **Ya tienes el enlace de tu formulario**: copia el mensaje de tu herramienta en [`prompts/`](prompts/) (cada archivo lo trae en español) y pégalo en el chat de tu IA. No hace falta clave.
2. **Tu web ya tiene su propio formulario y quieres conservarlo**: usa [`prompts/own-html-form.md`](prompts/own-html-form.md). Las respuestas llegan a SmarterForm sin cambiar el diseño.
3. **Quieres que tu IA cree y edite formularios**: conecta el servidor MCP con los bloques de arriba. La clave se crea en SmarterForm, **Ajustes → Conecta tu IA**, también con cuenta gratuita.

**¿Todavía no tienes cuenta?** Conecta el servidor sin clave. Tu IA crea el formulario con `create_unclaimed_form` y te da un enlace. Ábrelo antes de 7 días, crea tu cuenta gratis y el formulario pasa a ser tuyo con las respuestas que ya haya recibido. Hasta entonces guarda como máximo 20 respuestas y no envía correos; pasados 7 días sin reclamar, se borra.

**Gratis y Pro**

- **Gratis**: crear, publicar, editar, copiar y cerrar formularios; el envío desde tu propio HTML con trampa antispam; las cifras del formulario; el aviso por correo de cada respuesta. 100 respuestas legibles al mes.
- **Pro** (9 € al mes, 14 días de prueba sin tarjeta): leer las respuestas desde la IA, webhooks, archivos y página de gracias propia en tu formulario HTML, y el correo de confirmación a quien responde.

Guía completa: https://www.smarterform.dev/llms-full.txt

## License

MIT. See [LICENSE](LICENSE). SmarterForm itself is a hosted service: https://www.smarterform.dev
