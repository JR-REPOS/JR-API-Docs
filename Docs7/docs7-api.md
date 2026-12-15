<button onclick="history.back()">← Back</button>

### Run CLI without installing (npx)

Source: https://context7.com/docs/docs7/quickstart

Runs the CLI directly with npx, avoiding a global install.

```bash
npx @upstash/docs7 dev
```

--------------------------------

### Start dev server with custom folder and port

Source: https://context7.com/docs/docs7/quickstart

Alternative invocation of `docs7 dev` that passes a project folder and uses a different port.

```bash
docs7 dev ./docs --port 4000
```

--------------------------------

### Start Docs7 dev server

Source: https://context7.com/docs/docs7/quickstart

Starts the dev server from the folder containing `docs.json`. Opens http://localhost:3000 (or the printed address) and reloads on file edits. The first run downloads and caches the renderer.

```bash
docs7 dev
```

--------------------------------

### Install Docs7 CLI globally

Source: https://context7.com/docs/docs7/quickstart

Installs the `@upstash/docs7` package globally, adding the `docs7` command to your terminal. Requires Node.js 20.19 or newer.

```bash
npm install -g @upstash/docs7
```

--------------------------------

### Install Docs7 CLI and preview the project

Source: https://context7.com/docs/docs7/migrate-from-mintlify

Run these commands from the folder containing docs.json or mint.json to preview the Mintlify project locally. The first command installs the Docs7 CLI globally; the second starts the development server. Open the printed address (default http://localhost:3000) to see the site.

```bash
npm install -g @upstash/docs7
```

```bash
docs7 dev
```

--------------------------------

### Usage of RequestExample and ResponseExample components

Source: https://context7.com/docs/docs7/components/examples

Wrap code fences in <RequestExample> or <ResponseExample> to pin API examples beside page content. The example shows a cURL request and a JSON 200 response.

```mdx
<RequestExample>
```bash cURL
curl https://api.example.com/users
```
</RequestExample>

<ResponseExample>
```json 200
{"items": []}
```
</ResponseExample>
```

--------------------------------

### Preview locally with docs7 dev

Source: https://context7.com/docs/docs7/cli

Starts a local preview server. Default address is http://localhost:3000; if the port is in use, the server uses the next free port and prints the address. If --port is set and in use, the command stops. First run downloads and caches the renderer. Reloads pages on file edits. Use --host to change the bind address. Local previews do not require login.

```bash
docs7 dev
```

```bash
docs7 dev ./docs --port 4000
```

--------------------------------

### Sign in with docs7 login

Source: https://context7.com/docs/docs7/cli

Starts the login flow. The CLI shows a one-time code and an approval link; press Enter to open the browser and approve access with your Context7 account.

```bash
docs7 login
```

--------------------------------

### Login and deploy with Docs7 CLI

Source: https://context7.com/docs/docs7/quickstart

Two-step workflow: `docs7 login` shows a one-time code and approval link, then `docs7 deploy` publishes to production without a GitHub repository. Run `docs7 deploy` again to update the same site; keep `.docs7/project.json`.

```bash
docs7 login
```

```bash
docs7 deploy
```

--------------------------------

### docs7 login

Source: https://context7.com/docs/docs7/cli

Sign in with your Context7 account.

```APIDOC
## docs7 login

### Description
Sign in with your Context7 account.

### Usage
`docs7 login`
```

--------------------------------

### Badge Usage Example

Source: https://context7.com/docs/docs7/components/badge

Use the <Badge> component to display a short status or version label. The example shows two badges with different colors, shapes, and stroke properties.

```mdx
<Badge color="green">Stable</Badge>
<Badge color="purple" shape="pill" stroke>Beta</Badge>
```

--------------------------------

### Panel Usage Example

Source: https://context7.com/docs/docs7/components/panel

Place custom content in the right column by wrapping it in a top-level <Panel> component. This replaces the table of contents for that page. A page can have one panel, and API examples use the same right column.

```mdx
<Panel>
  <Card title="Need help?" href="/support">
    Contact the support team.
  </Card>
</Panel>
```

--------------------------------

### Create first MDX page (index.mdx)

Source: https://context7.com/docs/docs7/quickstart

First documentation page with frontmatter for title and description. The page content is simple Markdown/MDX.

```mdx
---
title: Introduction
description: Welcome to my docs
---

Hello, world.
```

--------------------------------

### docs7 whoami

Source: https://context7.com/docs/docs7/cli

Show your saved login status and teamspace.

```APIDOC
## docs7 whoami

### Description
Show your saved login status and teamspace.

### Usage
`docs7 whoami`
```

--------------------------------

### GET /ask?q=<keywords or question>

Source: https://context7.com/docs/docs7/agent-readiness

Returns the matching pages, headings, and snippets as JSON. Short keywords rank best.

```APIDOC
## GET /ask?q=<keywords or question>

### Description
Returns the matching pages, headings, and snippets as JSON. Short keywords rank best.

### Method
GET

### Endpoint
/ask

### Parameters
#### Query Parameters
- **q** (string) - Required - Keywords or question to search for.

### Response
#### Success Response (200)
- **body** (application/json) - JSON object containing matching pages, headings, and snippets.

#### Response Example
```json
{
  "results": [
    {
      "page": "/docs/quickstart",
      "headings": ["Installation"],
      "snippets": ["To install, run npm install..."]
    }
  ]
}
```
```

--------------------------------

### Create a preview deployment (docs7 deploy --preview)

Source: https://context7.com/docs/docs7/cli

Creates a preview without replacing production. Use for testing changes before deploying to production.

```bash
docs7 deploy --preview
```

--------------------------------

### Create docs.json configuration file

Source: https://context7.com/docs/docs7/quickstart

Required configuration file for a Docs7 site. `name`, `colors.primary`, and `navigation` are required; `theme` is optional (Docs7 always uses the `mint` theme). The dev server reports a missing field as `docs.json is invalid`.

```json
{
  "$schema": "https://context7.com/schema/docs7.json",
  "name": "My docs",
  "colors": {
    "primary": "#16A34A"
  },
  "navigation": {
    "groups": [
      {
        "group": "Guide",
        "pages": ["index"]
      }
    ]
  }
}
```

--------------------------------

### GET /docs/ask

Source: https://context7.com/docs/docs7/components/icons

Queries the documentation with a keyword or question. Short keywords rank best.

```APIDOC
## [GET] /docs/ask

### Description
Queries the documentation with a keyword or question. Short keywords rank best.

### Method
GET

### Endpoint
https://context7.com/docs/ask?q=<keywords or question>

### Parameters
#### Query Parameters
- **q** (string) - Required - Keywords or question to search for.

### Response
#### Success Response (200)
- **body** (text/plain) - The search results.

#### Response Example
```
[Search results]
```
```

--------------------------------

### Deploy from documentation folder (docs7 deploy)

Source: https://context7.com/docs/docs7/cli

Uploads local files, shows site overview and deployment links, waits for the build, and prints the public URL when ready. No GitHub repository required. First deployment creates a site using the required 'name' in docs.json or mint.json; the name must be nonempty. Saves site ID in .docs7/project.json; later runs update that same site.

```bash
docs7 deploy
```

```bash
docs7 deploy ./docs
```

--------------------------------

### GET /docs/llms.txt

Source: https://context7.com/docs/docs7/components/icons

Fetches the complete documentation index for Context7. Use this to discover all available documentation pages.

```APIDOC
## [GET] /docs/llms.txt

### Description
Fetches the complete documentation index for Context7. Use this to discover all available documentation pages.

### Method
GET

### Endpoint
https://context7.com/docs/llms.txt

### Response
#### Success Response (200)
- **body** (text/plain) - The documentation index content.

#### Response Example
```
[Documentation index content]
```
```

--------------------------------

### GET /llms-full.txt

Source: https://context7.com/docs/docs7/agent-readiness

Combines the complete Markdown content of the site into one file.

```APIDOC
## GET /llms-full.txt

### Description
Combines the complete Markdown content of the site into one file.

### Method
GET

### Endpoint
/llms-full.txt

### Response
#### Success Response (200)
- **body** (text/plain) - The full Markdown content of the site.

#### Response Example
```
# Full Documentation

[Full markdown content]
```
```

--------------------------------

### GET /feedback?path=…&helpful=…&comment=…

Source: https://context7.com/docs/docs7/agent-readiness

Rates one page. `path` is the page's full URL path, base path included, such as `/docs/quickstart`. `helpful` is `true` or `false`. `comment` is optional and has at most 500 characters.

```APIDOC
## GET /feedback?path=…&helpful=…&comment=…

### Description
Rates one page. `path` is the page's full URL path, base path included, such as `/docs/quickstart`. `helpful` is `true` or `false`. `comment` is optional and has at most 500 characters.

### Method
GET

### Endpoint
/feedback

### Parameters
#### Query Parameters
- **path** (string) - Required - The page's full URL path, base path included (e.g., `/docs/quickstart`).
- **helpful** (boolean) - Required - `true` or `false` indicating whether the page was helpful.
- **comment** (string) - Optional - A comment with at most 500 characters.

### Response
#### Success Response (200)
- **body** (text/plain) - Confirmation message.

#### Response Example
```
Feedback recorded.
```
```

--------------------------------

### Tile usage example

Source: https://context7.com/docs/docs7/components/tiles

Use the <Tile> component with an href, title, description, and children to create a link with a large visual preview. Place tiles inside Columns to create a grid.

```mdx
<Tile href="/docs7/quickstart" title="Quickstart" description="Preview and publish your docs">
  <Icon icon="book" size={48} />
</Tile>
```

--------------------------------

### GET /llms.txt

Source: https://context7.com/docs/docs7/agent-readiness

Lists routable pages with their Markdown URL and description. Pages in navigation come first.

```APIDOC
## GET /llms.txt

### Description
Lists routable pages with their Markdown URL and description. Pages in navigation come first.

### Method
GET

### Endpoint
/llms.txt

### Response
#### Success Response (200)
- **body** (text/plain) - A list of pages with Markdown URLs and descriptions.

#### Response Example
```
# Docs7

- [Page Title](https://example.com/docs/page.md): Description
```
```

--------------------------------

### docs7 deploy [dir]

Source: https://context7.com/docs/docs7/cli

Upload your local docs and publish to production. The directory defaults to the current folder and must contain docs.json or mint.json.

```APIDOC
## docs7 deploy [dir]

### Description
Upload your local docs and publish to production.

### Usage
`docs7 deploy [dir]`

### Parameters
- **dir** (string) - Optional - Directory containing docs.json or mint.json. Defaults to current folder.

### Requirements
- Node.js 20.19 or newer
- Directory must contain docs.json or mint.json
```

--------------------------------

### GET /<page>.md

Source: https://context7.com/docs/docs7/agent-readiness

Returns the Markdown representation of one page.

```APIDOC
## GET /<page>.md

### Description
Returns the Markdown representation of one page.

### Method
GET

### Endpoint
/<page>.md

### Parameters
#### Path Parameters
- **page** (string) - Required - The page identifier (e.g., `configuration`).

### Response
#### Success Response (200)
- **body** (text/markdown) - The Markdown content of the page.

#### Response Example
```markdown
# Page Title

Page content in Markdown.
```
```

--------------------------------

### GitHub.Repo usage example

Source: https://context7.com/docs/docs7/components/github

Displays a GitHub repository card by passing the repository as `owner/name`. Use `variant="flat"` for a simpler card surface; the default is `inset`.

```mdx
<GitHub.Repo repo="upstash/context7" />
```

--------------------------------

### Run local development server with docs7 dev

Source: https://context7.com/docs/docs7/builds

Starts a local development server that watches the docs folder and reloads changes. The first run downloads the Docs7 renderer and caches it for later previews. Warning: A local preview executes trusted MDX with your local user permissions; do not run it against a documentation source you do not trust.

```bash
docs7 dev ./docs
```

--------------------------------

### docs7 dev [dir]

Source: https://context7.com/docs/docs7/cli

Preview your documentation locally with live reload. The directory defaults to the current folder and must contain docs.json or mint.json.

```APIDOC
## docs7 dev [dir]

### Description
Preview your docs locally with live reload.

### Usage
`docs7 dev [dir]`

### Parameters
- **dir** (string) - Optional - Directory containing docs.json or mint.json. Defaults to current folder.

### Requirements
- Node.js 20.19 or newer
- Directory must contain docs.json or mint.json
```

--------------------------------

### Mermaid diagram example

Source: https://context7.com/docs/docs7/components/mermaid

Example of a Mermaid diagram rendered from a code fence, showing a simple left-to-right graph.

```mermaid
graph LR
  A[Write] --> B[Preview] --> C[Publish]
```

--------------------------------

### Example custom component in MDX

Source: https://context7.com/docs/docs7/components/react-components

Example of defining and using a custom component in MDX. The component is defined with an ESM export and used in the page.

```mdx
export const ExampleStatus = ({ children }) => (
  <Badge color="green">{children}</Badge>
)

The API is <ExampleStatus>ready</ExampleStatus>.
```

--------------------------------

### GET /.well-known/agent-skills/index.json

Source: https://context7.com/docs/docs7/agent-readiness

Advertises a site-specific Agent Skill with links to the docs and the ask endpoint.

```APIDOC
## GET /.well-known/agent-skills/index.json

### Description
Advertises a site-specific Agent Skill with links to the docs and the ask endpoint.

### Method
GET

### Endpoint
/.well-known/agent-skills/index.json

### Response
#### Success Response (200)
- **body** (application/json) - JSON object describing the Agent Skill.

#### Response Example
```json
{
  "name": "docs7",
  "description": "Search and retrieve documentation",
  "url": "https://example.com/docs/.well-known/agent-skills/index.json",
  "endpoints": [
    {
      "name": "ask",
      "url": "https://example.com/docs/ask"
    }
  ]
}
```
```

--------------------------------

### GET /requests?title=…&reason=…

Source: https://context7.com/docs/docs7/agent-readiness

Asks for a feature. See [Feature requests](/docs7/feature-requests).

```APIDOC
## GET /requests?title=…&reason=…

### Description
Asks for a feature. See [Feature requests](/docs7/feature-requests).

### Method
GET

### Endpoint
/requests

### Parameters
#### Query Parameters
- **title** (string) - Required - The title of the feature request.
- **reason** (string) - Required - The reason for the feature request.

### Response
#### Success Response (200)
- **body** (text/plain) - Confirmation message.

#### Response Example
```
Feature request submitted.
```
```

--------------------------------

### GET /docs/resources/feature-requests.md

Source: https://context7.com/docs/docs7/components/icons

Lists what users asked for and how to vote for a request or add one.

```APIDOC
## [GET] /docs/resources/feature-requests.md

### Description
Lists what users asked for and how to vote for a request or add one.

### Method
GET

### Endpoint
https://context7.com/docs/resources/feature-requests.md

### Response
#### Success Response (200)
- **body** (text/plain) - The feature requests list.

#### Response Example
```
[Feature requests content]
```
```

--------------------------------

### GET /docs/feedback

Source: https://context7.com/docs/docs7/components/icons

Records whether a documentation page was helpful. Anonymous and needs no key.

```APIDOC
## [GET] /docs/feedback

### Description
Records whether a documentation page was helpful. Anonymous and needs no key.

### Method
GET

### Endpoint
https://context7.com/docs/feedback?path=/docs/docs7/components/icons&helpful=true

### Parameters
#### Query Parameters
- **path** (string) - Required - The path of the page being rated.
- **helpful** (boolean) - Required - Whether the page was helpful (`true` or `false`).
- **comment** (string) - Optional - URL-encoded comment (at most 500 characters) saying what was missing or wrong. Must not contain code, secrets, or personal data.

### Response
#### Success Response (200)
- **body** (text/plain) - Confirmation of feedback recording.

#### Response Example
```
[Confirmation message]
```
```

--------------------------------

### GET /docs/ask

Source: https://context7.com/docs/docs7/feature-requests

Queries the documentation with a keyword or question. Short keywords rank best for retrieving relevant documentation pages.

```APIDOC
## GET /docs/ask

### Description
Queries the documentation with a keyword or question. Short keywords rank best for retrieving relevant documentation pages.

### Method
GET

### Endpoint
https://context7.com/docs/ask?q=<keywords or question>

### Parameters
#### Query Parameters
- **q** (string) - Required - The keywords or question to search for. Short keywords rank best.

### Response
#### Success Response (200)
- **body** (text/plain) - The documentation content matching the query.

#### Response Example
```
[Documentation content]
```
```

--------------------------------

### GET /docs/llms.txt

Source: https://context7.com/docs/docs7/feature-requests

Fetches the complete documentation index for Context7. Use this to discover all available documentation pages.

```APIDOC
## GET /docs/llms.txt

### Description
Fetches the complete documentation index for Context7. Use this to discover all available documentation pages.

### Method
GET

### Endpoint
https://context7.com/docs/llms.txt

### Response
#### Success Response (200)
- **body** (text/plain) - The documentation index listing all available pages.

#### Response Example
```
[Documentation index content]
```
```

--------------------------------

### docs7 logout

Source: https://context7.com/docs/docs7/cli

Remove your saved Docs7 login.

```APIDOC
## docs7 logout

### Description
Remove your saved Docs7 login.

### Usage
`docs7 logout`
```

--------------------------------

### GET /docs/feedback

Source: https://context7.com/docs/docs7/feature-requests

Records whether a documentation page was helpful. Optionally accepts a comment to provide additional feedback.

```APIDOC
## GET /docs/feedback

### Description
Records whether a documentation page was helpful. Optionally accepts a comment to provide additional feedback.

### Method
GET

### Endpoint
https://context7.com/docs/feedback?path=/docs/docs7/feature-requests&helpful=true

### Parameters
#### Query Parameters
- **path** (string) - Required - The path of the documentation page being rated.
- **helpful** (boolean) - Required - Whether the page was helpful (`true` or `false`).
- **comment** (string) - Optional - URL-encoded comment (max 500 characters) describing what was missing or wrong. Must not contain code, secrets, or personal data.

### Response
#### Success Response (200)
- **body** (text/plain) - Confirmation that the feedback was recorded.

#### Response Example
```
[Confirmation message]
```
```

--------------------------------

### Exclude files with .docs7ignore

Source: https://context7.com/docs/docs7/cli

Add project-specific exclusions to .docs7ignore or .mintignore in the documentation folder. The upload does not use .gitignore rules, so you can deploy generated docs that Git ignores. Check for private files and add exclusions before deploying.

```text
drafts/
internal-notes.md
```

--------------------------------

### GET /docs/resources/feature-requests.md

Source: https://context7.com/docs/docs7/feature-requests

Lists user feature requests and explains how to vote for a request or add a new one.

```APIDOC
## GET /docs/resources/feature-requests.md

### Description
Lists user feature requests and explains how to vote for a request or add a new one.

### Method
GET

### Endpoint
https://context7.com/docs/resources/feature-requests.md

### Response
#### Success Response (200)
- **body** (text/markdown) - The feature requests documentation.

#### Response Example
```
[Feature requests content]
```
```

--------------------------------

### Prompt component usage with copy and cursor actions

Source: https://context7.com/docs/docs7/components/prompt

MDX example showing how to use the Prompt component with a description and actions array. The default action is copy; setting actions={[]} hides the actions. The icon and iconType props are optional.

```mdx
<Prompt description="Copy this prompt" actions={["copy", "cursor"]}>
  Explain this API in one paragraph.
</Prompt>
```

--------------------------------

### Sign in without opening browser (docs7 login --no-browser)

Source: https://context7.com/docs/docs7/cli

Use this to open the approval link yourself, including on another device. The CLI still shows the one-time code and link.

```bash
docs7 login --no-browser
```

--------------------------------

### Columns Usage Example

Source: https://context7.com/docs/docs7/components/columns

Use the <Columns> component with a cols prop from 1 to 4 to arrange content in a responsive grid. Each column is wrapped in a <Column> component. <CardGroup> is the legacy name for <Columns>.

```mdx
<Columns cols={2}>
  <Column>First column.</Column>
  <Column>Second column.</Column>
</Columns>
```

--------------------------------

### Frame usage with caption

Source: https://context7.com/docs/docs7/components/frames

Wrap visual content in a `<Frame>` component with an optional caption. The example shows a div with inline styles inside the frame.

```mdx
<Frame caption="A framed preview">
  <div style={{ padding: "3rem", textAlign: "center" }}>
    Screenshot or video
  </div>
</Frame>
```

--------------------------------

### Icon component usage with MDX

Source: https://context7.com/docs/docs7/components/icons

Adds an icon inline with text. The first example uses an icon from the active icon library with a color and size, while the second uses a local SVG file. The active library is set via `icons.library` in `docs.json`.

```mdx
<Icon icon="book" color="#10B981" size={24} />
<Icon icon="/logo/mark.svg" size={24} />
```

--------------------------------

### Vercel rewrites in vercel.json

Source: https://context7.com/docs/docs7/custom-domains

Add these rewrites to vercel.json at the root of the project serving example.com, then deploy. If the file already has a rewrites array, add these entries to it.

```json
{
  "rewrites": [
    { "source": "/docs", "destination": "https://acme.docs7.io/docs" },
    { "source": "/docs/:match*", "destination": "https://acme.docs7.io/docs/:match*" }
  ]
}
```

--------------------------------

### Common options for docs7 dev: --port and --host

Source: https://context7.com/docs/docs7/builds

Use --port to change the port and --host to bind another address for the development server.

```bash
docs7 dev ./docs --port 4000
```

```bash
docs7 dev ./docs --host 0.0.0.0
```

--------------------------------

### curl check for X-Docs7-Site-Id header

Source: https://context7.com/docs/docs7/custom-domains

Check the connection by requesting https://example.com/docs and looking for the X-Docs7-Site-Id response header. The proxy must pass response headers through unchanged.

```bash
curl -sI https://example.com/docs | grep -i x-docs7-site-id
```

--------------------------------

### Basic Tooltip Usage

Source: https://context7.com/docs/docs7/components/tooltips

Wrap text with the Tooltip component and provide a tip prop for the explanation shown on hover.

```mdx
Read the <Tooltip tip="A short explanation">API reference</Tooltip>.
```

--------------------------------

### Show Docs7 attribution with poweredByDocs7

Source: https://context7.com/docs/docs7/configuration

Set poweredByDocs7 to true to add a 'Built with Docs7' link to the footer. Default is false, but Docs7 always shows this link for sites on the Free plan.

```json
{
  "poweredByDocs7": true
}
```

--------------------------------

### Add productGroups to docs.json navigation

Source: https://context7.com/docs/docs7/configuration

Add a productGroups list to a tab to enable a product switcher in the sidebar. Each product must have either pages or groups, not both, and at least one entry. Product and group names must be unique within a tab.

```json
{
  "navigation": {
    "tabs": [
      {
        "tab": "Documentation",
        "pages": ["index"],
        "productGroups": [
          {
            "group": "Products",
            "products": [
              {
                "product": "Redis",
                "icon": "/images/redis.svg",
                "description": "Serverless Redis",
                "pages": ["redis/overview", "redis/get-started"]
              }
            ]
          },
          {
            "group": "Utility",
            "products": [
              {
                "product": "Rate Limit",
                "pages": ["ratelimit/overview", "ratelimit/get-started"]
              }
            ]
          }
        ]
      },
      {
        "tab": "API Reference",
        "pages": ["api/introduction"]
      }
    ]
  }
}
```

--------------------------------

### GitHub.Repo Component

Source: https://context7.com/docs/docs7/components/github

Renders a GitHub repository card. Pass the repository as `owner/name`.

```APIDOC
## GitHub.Repo Component

### Description
Renders a GitHub repository card. Pass the repository as `owner/name`.

### Usage
```mdx
<GitHub.Repo repo="upstash/context7" />
```

### Variant
Use `variant="flat"` for a simpler card surface. The default is `inset`.

### Example
<GitHub.Repo repo="upstash/context7" />
```

--------------------------------

### Cloudflare Worker Routes for /docs

Source: https://context7.com/docs/docs7/custom-domains

Add two Worker Routes to route /docs and /docs/* to the Docs7 origin. Use Worker Routes, not a Worker Custom Domain, because a Custom Domain takes the whole hostname and can replace your website.

```text
example.com/docs
example.com/docs/*
```

--------------------------------

### Update component usage with label and tags

Source: https://context7.com/docs/docs7/components/updates

Use the `<Update>` component to create a changelog entry. It requires a `label` (use ISO dates for RSS feeds) and supports optional `tags` for filtering. The `description` prop adds a short label beside the date.

```mdx
<Update label="2026-08-24" tags={["New"]}>
  Added branch previews.
</Update>
```

--------------------------------

### View component usage in MDX

Source: https://context7.com/docs/docs7/components/view

Sibling <View> components form a selector for switching between versions of page content. The `title` prop is required; `icon` and `iconType` are optional.

```mdx
<View title="React" icon="react">
  React instructions.
</View>

<View title="Vue" icon="vuejs">
  Vue instructions.
</View>
```

--------------------------------

### Add FeatureRequests component to a page

Source: https://context7.com/docs/docs7/feature-requests

Add this MDX component to a page in your docs repository to enable Feature Requests. The page can have any path and any place in your navigation. List the page in docs.json and deploy.

```mdx
---
title: "Feature requests"
description: "Ask for a feature or vote for one."
---

Tell us what is missing. Vote for the requests that you need, or add your own.

<FeatureRequests />
```

--------------------------------

### Set page-specific SEO values in frontmatter

Source: https://context7.com/docs/docs7/seo

Define per-page metadata like title, description, keywords, image, and canonical URL in YAML frontmatter. Use 'noindex: true' to exclude a routable page from search results.

```yaml
---
title: Create an API key
description: Create and rotate API keys for the Acme API
keywords:
  - API key
  - authentication
image: /images/api-key-card.png
canonical: https://docs.acme.com/auth/api-keys
---
```

--------------------------------

### Enable sidebar filtering with filterSidebar

Source: https://context7.com/docs/docs7/configuration

Set filterSidebar to true to add a filter above the sidebar. Readers can press '/' to focus it. Default is false.

```json
{
  "filterSidebar": true
}
```

--------------------------------

### Usage: Color with Color.Item

Source: https://context7.com/docs/docs7/components/color

Add one <Color.Item> for each swatch. The value can be a string or an object with light and dark variants.

```mdx
<Color>
  <Color.Item name="Primary" value="#10B981" />
  <Color.Item
    name="Surface"
    value={{ light: "#FFFFFF", dark: "#18181B" }}
  />
</Color>
```

--------------------------------

### Usage: AccordionGroup with Accordion components

Source: https://context7.com/docs/docs7/components/accordions

Use `<AccordionGroup>` when several accordions belong together. `<Accordion>` accepts `title`, `description`, `icon`, and `iconType` props. The `defaultOpen` prop makes an accordion open by default.

```mdx
<AccordionGroup>
  <Accordion title="Does Docs7 support MDX?">
    Yes.
  </Accordion>
  <Accordion title="Is this open by default?" defaultOpen>
    Yes.
  </Accordion>
</AccordionGroup>
```

--------------------------------

### Card component usage in MDX

Source: https://context7.com/docs/docs7/components/cards

Use the `<Card>` component to group related content and link to another page. It can be static or clickable. Useful props include `title`, `href`, `icon`, `img`, `cta`, `horizontal`, and `arrow`. Use with Columns for a card grid.

```mdx
<Card title="Quickstart" icon="rocket" href="/docs7/quickstart">
  Get running in a few minutes.
</Card>
```

--------------------------------

### ParamField Component

Source: https://context7.com/docs/docs7/components/fields

Documents a request parameter. Use one of `query`, `path`, `body`, or `header` as the name of a request parameter. Accepts `type`, `required`, `deprecated`, and `default`.

```APIDOC
## ParamField Component

### Description
Documents a request parameter. Use one of `query`, `path`, `body`, or `header` as the name of a request parameter.

### Usage
```mdx
<ParamField query="limit" type="number" default="20">
  Maximum results to return.
</ParamField>
```

### Properties
- **name** (string) - Required - The name of the parameter. Use one of `query`, `path`, `body`, or `header`.
- **type** (string) - Optional - The data type of the parameter.
- **required** (boolean) - Optional - Indicates if the parameter is required.
- **deprecated** (boolean) - Optional - Indicates if the parameter is deprecated.
- **default** (any) - Optional - The default value of the parameter.

### Example
```mdx
<ParamField query="limit" type="number" default="20">
  Maximum results to return.
</ParamField>
```
```

--------------------------------

### Validate docs.json with Docs7 schema

Source: https://context7.com/docs/docs7/configuration

Point the $schema field at the Docs7 schema so your editor completes and checks Mintlify fields and Docs7-only fields.

```json
{
  "$schema": "https://context7.com/schema/docs7.json"
}
```

--------------------------------

### Tree component usage in MDX

Source: https://context7.com/docs/docs7/components/tree

Use nested Tree.Folder and Tree.File components to display a file and folder structure. Folders accept defaultOpen, openable, and highlight props. <FileTree> is an alias for <Tree>.

```mdx
<Tree>
  <Tree.Folder name="src" defaultOpen>
    <Tree.File name="index.ts" highlight />
  </Tree.Folder>
  <Tree.File name="package.json" />
</Tree>
```

--------------------------------

### Configure site metadata in docs.json

Source: https://context7.com/docs/docs7/seo

Set shared SEO values such as indexing mode, trailing slash, metatags, and organization data in the docs.json configuration file. The 'seo.indexing' option accepts 'navigable' (default) or 'all'.

```json
{
  "name": "Acme Docs",
  "seo": {
    "indexing": "navigable",
    "trailingSlash": false,
    "metatags": {
      "canonical": "https://docs.acme.com",
      "robots": "index, follow",
      "og:site_name": "Acme Docs"
    },
    "organization": {
      "name": "Acme",
      "url": "https://acme.com",
      "sameAs": ["https://github.com/acme"]
    }
  }
}
```

--------------------------------

### Usage: CodeGroup with JavaScript and Python tabs, and CodeBlock component

Source: https://context7.com/docs/docs7/components/code-groups

Shows how to place titled code fences inside `<CodeGroup>` and use `<CodeBlock>` for code from an MDX component. The `<CodeBlock>` accepts `icon`, `highlight`, `focus`, `wrap`, and `expandable` props.

```mdx
<CodeGroup>
```js JavaScript
console.log("hello")
```

```py Python
print("hello")
```
</CodeGroup>

<CodeBlock language="ts" filename="index.ts" lines>
  {"const ready = true"}
</CodeBlock>
```

--------------------------------

### Callout usage with named and custom callouts

Source: https://context7.com/docs/docs7/components/callouts

Use named callouts for short information that should stand out. `<Success>` is an alias for `<Check>`. Named callouts accept `emoji` and `type`; `<Callout>` accepts `icon`, `iconType`, and `color`.

```mdx
<Note>Useful context.</Note>
<Info>Neutral information.</Info>
<Tip>A helpful suggestion.</Tip>
<Warning>Something needs attention.</Warning>
<Check>Something worked.</Check>
<Danger>A risky action.</Danger>

<Callout icon="sparkles" color="#8B5CF6">
  A custom callout.
</Callout>
```

--------------------------------

### LaTeX usage in MDX with <Latex> component

Source: https://context7.com/docs/docs7/components/latex

Use the <Latex> component in MDX to render mathematical notation. The component takes the LaTeX expression as its children.

```mdx
<Latex>x^2 + y^2</Latex>
```

--------------------------------

### Ask for cookie consent with consentBanner

Source: https://context7.com/docs/docs7/configuration

Set consentBanner to true to ask visitors for cookie consent before analytics and marketing integrations load. The banner shows only when at least one supported integration is used, and does not control Intercom. Default is false.

```json
{
  "consentBanner": true,
  "integrations": {
    "ga4": { "measurementId": "G-XXXXXXXXXX" }
  }
}
```

--------------------------------

### <Color.Item> Component

Source: https://context7.com/docs/docs7/components/color

Represents a single color swatch. It displays a color value with a click-to-copy feature. The value can be a simple string or an object with light and dark variants.

```APIDOC
## <Color.Item> Component

### Description
Represents a single color swatch. It displays a color value with a click-to-copy feature. The value can be a simple string or an object with light and dark variants.

### Usage
```mdx
<Color.Item name="Primary" value="#10B981" />
<Color.Item
  name="Surface"
  value={{ light: "#FFFFFF", dark: "#18181B" }}
/>
```

### Properties
- **name** (string) - Required - The display name of the color.
- **value** (string | object) - Required - The color value. Can be a hex string (e.g., `"#10B981"`) or an object with `light` and `dark` properties for theme-aware colors.
```

--------------------------------

### <Color> Component

Source: https://context7.com/docs/docs7/components/color

A container component that displays a set of color swatches. It wraps one or more <Color.Item> components, each representing a color swatch with a name and value.

```APIDOC
## <Color> Component

### Description
A container component that displays a set of color swatches. It wraps one or more <Color.Item> components, each representing a color swatch with a name and value.

### Usage
```mdx
<Color>
  <Color.Item name="Primary" value="#10B981" />
  <Color.Item
    name="Surface"
    value={{ light: "#FFFFFF", dark: "#18181B" }}
  />
</Color>
```

### Properties
- **children** (ReactNode) - Required - One or more <Color.Item> or <Color.Row> components.
- **variant** (string) - Optional - Set to `"table"` to use a table layout with <Color.Row> for grouping a larger palette.

### Example
```mdx
<Color>
  <Color.Item name="Primary" value="#10B981" />
  <Color.Item
    name="Surface"
    value={{ light: "#FFFFFF", dark: "#18181B" }}
  />
</Color>
```
```

--------------------------------

### ResponseField Component

Source: https://context7.com/docs/docs7/components/fields

Documents a response field. Accepts `type`, `required`, `deprecated`, and `default`.

```APIDOC
## ResponseField Component

### Description
Documents a response field.

### Usage
```mdx
<ResponseField name="items" type="object[]" required>
  The returned items.
</ResponseField>
```

### Properties
- **name** (string) - Required - The name of the response field.
- **type** (string) - Optional - The data type of the field.
- **required** (boolean) - Optional - Indicates if the field is required.
- **deprecated** (boolean) - Optional - Indicates if the field is deprecated.
- **default** (any) - Optional - The default value of the field.

### Example
```mdx
<ResponseField name="items" type="object[]" required>
  The returned items.
</ResponseField>
```
```

--------------------------------

### Usage: <Expandable> inside <ResponseField>

Source: https://context7.com/docs/docs7/components/expandables

Place <Expandable> inside a field to document nested object properties. The default title is 'properties'.

```mdx
<ResponseField name="user" type="object">
  A user record.
  <Expandable title="properties" defaultOpen>
    <ResponseField name="id" type="string" required />
    <ResponseField name="name" type="string" />
  </Expandable>
</ResponseField>
```

--------------------------------

### Visibility component with for="humans" and for="agents"

Source: https://context7.com/docs/docs7/components/visibility

Use the Visibility component to show different content to humans and AI tools. The for attribute accepts "humans" or "agents". Content wrapped in for="humans" appears on the website, while for="agents" appears in the Markdown export.

```mdx
<Visibility for="humans">
  This appears on the website.
</Visibility>

<Visibility for="agents">
  This appears in the Markdown export.
</Visibility>
```

--------------------------------

### LaTeX usage in Markdown

Source: https://context7.com/docs/docs7/components/latex

Use dollar signs in Markdown to add inline or block mathematical notation. Inline math uses single dollar signs, while block math uses double dollar signs.

```markdown
Inline: $E = mc^2$

$$
\frac{1}{2}
$$
```

--------------------------------

### Define and use a custom React component in MDX

Source: https://context7.com/docs/docs7/components/react-components

Define a small custom component with an ESM export and use it in the page. Keep custom components small; use a shared MDX or JSX snippet when several pages need the same component.

```mdx
export const Status = ({ children }) => (
  <Badge color="green">{children}</Badge>
)

The API is <Status>ready</Status>.
```

--------------------------------

### <Color.Row> Component

Source: https://context7.com/docs/docs7/components/color

Used with `variant="table"` on the parent <Color> component to group a larger palette into rows. It takes a `title` prop to label the group.

```APIDOC
## <Color.Row> Component

### Description
Used with `variant="table"` on the parent <Color> component to group a larger palette into rows. It takes a `title` prop to label the group.

### Usage
```mdx
<Color variant="table">
  <Color.Row title="Brand Colors">
    <Color.Item name="Primary" value="#10B981" />
    <Color.Item name="Secondary" value="#3B82F6" />
  </Color.Row>
</Color>
```

### Properties
- **title** (string) - Required - The title for the row group.
- **children** (ReactNode) - Required - One or more <Color.Item> components.
```

--------------------------------

### Tabs component with Tab titles

Source: https://context7.com/docs/docs7/components/tabs

Use the Tabs component to switch between related blocks of content. Each Tab requires a title prop.

```mdx
<Tabs>
  <Tab title="npm">npm install my-package</Tab>
  <Tab title="pnpm">pnpm add my-package</Tab>
</Tabs>
```

--------------------------------

### Tree Component

Source: https://context7.com/docs/docs7/components/tree

The Tree component displays a file and folder structure. It uses nested folder and file components to represent the hierarchy.

```APIDOC
## Tree Component

### Description
Displays a file and folder structure using nested folder and file components.

### Usage
```mdx
<Tree>
  <Tree.Folder name="src" defaultOpen>
    <Tree.File name="index.ts" highlight />
  </Tree.Folder>
  <Tree.File name="package.json" />
</Tree>
```

### Properties
- **Tree.Folder**
  - `name` (string) - Required - The name of the folder.
  - `defaultOpen` (boolean) - Optional - Whether the folder is open by default.
  - `openable` (boolean) - Optional - Whether the folder can be opened/closed.
  - `highlight` (boolean) - Optional - Whether the folder is highlighted.
- **Tree.File**
  - `name` (string) - Required - The name of the file.
  - `highlight` (boolean) - Optional - Whether the file is highlighted.

### Aliases
- `<FileTree>` is an alias for `<Tree>`.
```

--------------------------------

### Cloudflare Worker JavaScript Proxy

Source: https://context7.com/docs/docs7/custom-domains

Worker script that forwards requests to the Docs7 origin, preserving method, body, and query string, and setting the Host header. The redirect is set to manual to avoid following redirects.

```js
const DOCS_ORIGIN = "https://acme.docs7.io";

export default {
  async fetch(request) {
    const incoming = new URL(request.url);
    const upstream = new URL(incoming.pathname + incoming.search, DOCS_ORIGIN);
    const headers = new Headers(request.headers);
    headers.set("Host", upstream.host);
    return fetch(new Request(upstream, {
      method: request.method,
      headers,
      body: request.body,
      redirect: "manual",
    }));
  },
};
```

--------------------------------

### Mermaid code fence usage

Source: https://context7.com/docs/docs7/components/mermaid

Use the `mermaid` language on a fenced code block to create diagrams. The source remains readable in Markdown exports.

```markdown
```mermaid
graph LR
  A[Write] --> B[Preview] --> C[Publish]
```
```