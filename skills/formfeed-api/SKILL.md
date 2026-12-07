---
name: formfeed-api
description: Write application code that creates documents with the Formfeed API. Use when code should render a PDF, image, Word or PowerPoint file from a Formfeed template, from HTML or from a web page, wait for an asynchronous render, send a batch, receive and verify Formfeed webhooks, or handle Formfeed's errors, in TypeScript or JavaScript with @formfeed/sdk, in Python with the formfeed package, or over plain HTTP from any other language.
license: MIT
---

# The Formfeed API from application code

The application sends a template's slug and the data; Formfeed answers with the rendered document.
Use the SDK where there is one, plain HTTP elsewhere:

- TypeScript and JavaScript: `@formfeed/sdk` (Node 22 or later, Deno, Bun, Workers), see
  [references/sdk-typescript.md](references/sdk-typescript.md).
- Python: `formfeed` from PyPI, sync and asyncio, see
  [references/sdk-python.md](references/sdk-python.md).
- Any other language: `POST https://api-eu.formfeed.dev/v1/renders` with
  `Authorization: Bearer <key>` and a JSON body; the same request in eight languages is in
  [references/requests.md](references/requests.md).

## The key

- Read it from the environment, `FORMFEED_API_KEY`. Never write a key into code, a file or a
  commit, and never ask for one in the chat: the person puts it into the environment or the secret
  store of the deployment.
- A test key (`ff_test_...`) renders free, with a watermark on the Free plan, and is what code runs
  with while it is being written and tested. A live key (`ff_live_...`) counts every render against
  the plan and belongs in production.
- Keep the key on the server. A browser must not hold it.

## One render

```ts
import { Formfeed } from '@formfeed/sdk';

const client = new Formfeed({ apiKey: process.env.FORMFEED_API_KEY! });

const render = await client.renders.create({
  template: 'invoice',
  data: { invoice: { number: '2026-0042' } },
  filename: 'invoice-2026-0042.pdf',
  meta: { order_id: '8812' },
});
const done =
  render.status === 'succeeded'
    ? render
    : await client.renders.waitFor(render.id);
const pdf = await client.renders.download(done);
```

What to get right:

- **`template`** is the slug (or the `tpl_...` id). The data must have the shape the template
  reads; `GET /v1/templates/{id}/schema` returns it, and `formfeed types` generates types from it.
- **A synchronous render can come back unfinished.** One that waits for a free slot or runs past a
  minute answers `202` with the render `queued` and finishes in the background. Handle it as above:
  `waitFor` (`wait_for` in Python), or follow the `Location` header over plain HTTP.
- **Long documents and anything a queue feeds** use `mode: 'async'`, then a webhook or `waitFor`.
- **`filename`** is used as sent: no template expressions, so build the name in code.
- **`meta`** is echoed in the render and its webhooks: put the application's own ids there.
- **`download_url`** is signed and expires. Store the render's id, and ask `GET /v1/renders/{id}`
  for a fresh link when the file is needed again.
- **Many documents** go in one batch, up to 1,000 items, with an optional zip:
  `client.renders.batch(...)`, then `client.jobs.waitFor(job.id)`. Its items come back in the order
  they were sent.

## A Markdown document

A report, notes or an answer that is already Markdown needs no template:

```ts
import { readFile } from 'node:fs/promises';
import { Formfeed } from '@formfeed/sdk';

const client = new Formfeed({ apiKey: process.env.FORMFEED_API_KEY! });

const render = await client.renders.create({
  markdown: await readFile('report.md', 'utf8'),
  settings: { pdf: { outline: true } },
  filename: 'report.pdf',
});
```

- **`markdown`** takes the place of `template`: a document of at most 1 MB, in GitHub Flavored
  Markdown with footnotes. A YAML front matter block gives the PDF its title, author, subject and
  keywords; without one the first heading is the title. A line `\newpage` starts a new page.
- **Raw HTML in the text is shown as text.** `settings.markdown.html: 'allow'` writes it as it
  stands, scripts included: only for Markdown the application wrote itself, never for text from a
  user or a model.
- **The look** is the `document` theme, in the brand kit's fonts and colour where the workspace has
  one. `settings.markdown.theme: 'none'` with `settings.markdown.css` gives it a look of its own.
- **With an `engine`** the text is a template over `data` first, as `html` with an engine is.
- **A picture** named by a bare file name, such as `logo.png`, is a file of the workspace library.
  A picture from the disk goes as a `data:image/` address; `formfeed pdf convert report.md` sends
  the pictures inside the file's folder that way by itself.
- Every plan, one unit per started five pages, as for any PDF. `validate_data` does not apply.

## A web page or an HTML file

A page that is online, or HTML the application has already made, needs no template either:

```ts
import { Formfeed } from '@formfeed/sdk';

const client = new Formfeed({ apiKey: process.env.FORMFEED_API_KEY! });

const render = await client.renders.create({
  url: 'https://example.com/pricing',
  settings: { waitFor: { selector: '#plans' }, printBackground: true },
  filename: 'pricing.pdf',
});
```

- **`url`** is a public `https` address. Formfeed fetches the page as a browser would, without the
  cookies, sign-in or headers of the caller, so a page behind a sign-in prints its sign-in form:
  send that page's HTML instead. Addresses on a local or private host are refused.
- **`html`** takes the place of `template`: up to 5 MB, printed with Chromium on every plan. A
  relative name in a fragment is a file of the workspace library; a complete document (one that
  starts with `<!doctype html>`) loads only what it names by an `https` or `data:` address.
- **`settings`** set the paper, margins, a header and footer, page ranges and a wait for a selector,
  as they do for a template.
- From a terminal, `formfeed pdf convert https://example.com/pricing` prints a page, and
  `formfeed pdf convert page.html` a file with the stylesheets, scripts, pictures and fonts beside
  it; `formfeed render invoice.html --data invoice.json` fills a template file first.

## A PDF that already exists

A form to fill, a document to redact, or one to split, compress or show as a picture needs no
template either:

```ts
import { readFile } from 'node:fs/promises';
import { Formfeed } from '@formfeed/sdk';

const client = new Formfeed({ apiKey: process.env.FORMFEED_API_KEY! });
const file = { data: await readFile('antrag.pdf'), name: 'antrag.pdf' };

const info = await client.pdf.info({ file });
console.log(info.form?.fields.map((field) => `${field.name} (${field.type})`));

const filled = await client.pdf.fill(
  { file },
  { fields: { 'customer.name': 'Erika Mustermann' }, flatten: true },
);
console.log(filled.form?.skipped, filled.form?.warnings);
```

- **The PDF** is a render (`rnd_…`), a file of the library by name or `fil_…` id, or `{ file }`,
  an upload of up to the plan's output size and 100 MB that is never stored. Every tool but `info`
  answers with a new render; several files come back as one ZIP (`output: 'zip'`).
- **`pdf.info`** lists a form's fields by the full names `pdf.fill` takes, with their type, value
  and the options a choice or a radio group takes. Free on every plan.
- **`pdf.fill`** fails on a name the form lacks (`422 form_field_unknown`) or a value its field
  does not take (`422 form_value_invalid`); `strict: false` leaves both out and lists them in the
  render's `form.skipped`. No calculation or display format of the form runs, and `form.warnings`
  names the fields that have one.
- **`pdf.redact`** removes rectangles and texts from the file itself and reads the result again: a
  text that is still there is `422 redaction_incomplete`, and no file is delivered. Say what it did,
  that the text was removed and the result checked, never that the file is secure or compliant.
- **`pdf.split`**, **`pdf.compress`** and **`pdf.toImage`** cut, shrink and draw pages. All of these
  tools need the Starter plan; `toImage` costs one unit per picture, the others 0.5 units each.

## Retries, idempotency and errors

- The SDKs retry `429` and `503` after the server's `Retry-After`, and send an `Idempotency-Key`
  with every render, so a retried request never renders twice. Over plain HTTP, do the same: send a
  key tied to the record (`order-8812-invoice`) and repeat it when retrying.
- The first answer to a key is kept for 24 hours, errors below 500 included. After fixing a
  request that answered `422`, send it with a new key.
- Errors are problems with a `code` (`404 template_not_found`, `422 template_runtime_error`,
  `402 quota_exceeded`, `429 rate_limited`). Branch on `code`, never on the message. A
  template error carries `location` with line and column. Every code, with what to do, is in
  [references/errors.md](references/errors.md).

## Webhooks

Asynchronous renders and batches report through webhooks. The handler must verify the signature
over the raw request body before it trusts an event, answer `2xx` within 10 seconds, and
deduplicate on the event's `id`: [references/webhooks.md](references/webhooks.md).
`formfeed listen` forwards a workspace's events to a local server while the handler is written.

## Before it ships

- The code reads the key from the environment and runs against a test key.
- A `202` and every problem `code` it can meet are handled.
- The data matches the template: with a stored schema, `validate_data: true` checks it before the
  render and answers `422 data_validation_error` instead of a wrong document.

The site has complete programs per language and task:
[guides](https://formfeed.dev/guides?utm_source=github-skills).
