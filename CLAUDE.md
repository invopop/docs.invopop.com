# Project instructions

This is the Mintlify-powered documentation site for [docs.invopop.com](https://docs.invopop.com). Content is authored in MDX, navigation is declared in `docs.json`, and the API reference is generated from OpenAPI specs.

## Writing style

- Always use sentence case for titles and headings, never title case (e.g. "TicketBAI supplier onboarding guide" not "TicketBAI Supplier Onboarding Guide").
- Preserve canonical brand spelling in body text (e.g. `VERI*FACTU`, `TicketBAI`, `Peppol`, `Chorus Pro`, `KSeF`, `SAT/CFDI`). When the asterisk or punctuation must be literal inside MDX, escape it (`VERI\*FACTU`).
- Frontmatter on every page must include `title` and `description`. Use `sidebarTitle` to override the navigation label when it would otherwise be long.

## Repository layout

Top-level content directories — each `.mdx` file under these maps directly to a page slug (`/<dir>/<file>`):

- `index.mdx` — site root.
- `get-started/` — quickstart, pricing.
- `compliance/` — per-country compliance pages (one `.mdx` per country, plus regional overviews like `americas.mdx`, `europe.mdx`).
- `timelines/` — country regulation timelines.
- `faq/` — per-country FAQ pages. These import a single composer from `snippets/faqs/<country>/composers/page-faq.mdx`.
- `guides/` — tutorials and how-tos, organised by country, feature, integration.
- `apps/` — one page per Invopop app (Network, Government, Notify, Format, Document, Validation, Storage, Databases, Automation, Integrations).
- `console/`, `admin/`, `workspace/` — Console and Admin platform docs.
- `api-ref/` — handwritten API guidance plus one `.mdx` per OpenAPI operation. The operation pages are very thin wrappers around the spec.

Supporting directories:

- `openapi/` — OpenAPI 3 specs. Each YAML is registered in `docs.json` under `openapi`; Mintlify generates reference pages from operations the registry references.
- `snippets/` — reusable MDX fragments imported by pages (see below).
- `assets/` — images, logos, diagrams referenced from MDX.
- `scripts/` — small shell scripts that maintain `snippets/faqs/` (`fill-empty-faqs.sh`).
- `gobl-build.sh`, `gobl-unbuild.rb` — GOBL invoice example tooling (see below).
- `skills/` — packaged authoring skills (currently `manage-faqs`, `mermaid-style`, `create-country-guide`, and `create-app-page`). Read the skill's `SKILL.md` before doing the work it covers. Use `mermaid-style` whenever you add or edit a `mermaid` diagram in an `.mdx` page so the brand palette stays consistent. Use `create-country-guide` when adding or restructuring guides for a country/regime, and `create-app-page` when adding or restructuring a page under `apps/`.

## Navigation (`docs.json`)

`docs.json` is the source of truth for site structure, theme, OpenAPI registration, redirects, and footer/navbar links. Whenever you add a new `.mdx` page, add it to the relevant `pages` array under `navigation.tabs` — otherwise it won't appear in the sidebar. When you move or rename a page, add a `redirects` entry rather than relying on URL stability.

Tabs (in order): Get Started, Platform, Guides, Apps, API Reference. The country compliance tree under Get Started groups countries by region (Americas, Asia, Europe, Middle East, Oceania). Country groups use flag emojis in their `group` label.

## Snippets system

`snippets/` holds MDX fragments imported by pages via absolute paths starting `/snippets/...`. Subtrees:

- `snippets/faqs/` — country FAQ leaves + composers. **Read `skills/manage-faqs/SKILL.md` before touching this tree.** Layout in brief: `<country>/leaves/<scope>/{compliance,invoicing,supplier,receiving,reporting}.mdx` hold bare `<Accordion>` blocks; `<country>/composers/<consumer>.mdx` wrap leaves in `<AccordionGroup>` for a specific consumer page (`page-faq`, `page-compliance`, `app-<regime>`, `guide-<regime>-<task>`). Consumer pages import exactly one composer.
- `snippets/invoices/<country>/` — GOBL invoice example fragments. Files come in pairs: `<name>.min.mdx` (minimal hand-authored input) and `<name>.mdx` (built output produced by `gobl-build.sh`). Edit the `.min.mdx`; rebuild to refresh the `.mdx`.
- `snippets/parties/` — country-scoped `org/party` examples with at least one `supplier.mdx` and one `customer.mdx` per regime (plus variants like `es/supplier-autonomo.mdx`, `de/customer-government.mdx`). Single files, no `.min`/built pairing; validate with `gobl build` when editing.
- `snippets/payments/`, `snippets/deliveries/`, `snippets/documents/`, `snippets/coverage/` — country-scoped GOBL examples for other document/flow types, same `.min.mdx`/`.mdx` pairing where applicable.
- `snippets/workflows/<country|integration>/` — reusable workflow descriptions, one combined `<name>.mdx` per workflow. Each file holds `export const <unique>Workflow = {…}` followed by the fenced ` ```json ` block of the same JSON. Guides import both from the one file (`import WorkflowExample, { <unique>Workflow } from '…/<name>.mdx'`): the default renders the code view, and the named export feeds `<WorkflowDiagram workflow={…} />` from `snippets/components/workflow.jsx`, which renders a console-style step list (branches, notes, state chips via `<Badge>`, per-provider icons from its `providerIcons` map). Most of these files are **generated**: [invopop/console](https://github.com/invopop/console) syncs them from its `templates/workflows/*.json` via `scripts/generate-workflow-data.py`, so edit the console template and let the sync PR update the snippet (hand-edits get overwritten). Docs-only workflows (dk nemhandel, fi finvoice, stripe-france, fr pa-ppf-responses) are maintained by hand in the same combined format — keep the export and the fence in sync when editing. Constraints: export names must be globally unique (never `workflow`; convention: camelCase of `<dir>-<file>` + `Workflow`, collapsing a leading slug word that repeats the directory, e.g. `it/italy-send-invoice` → `itSendInvoiceWorkflow`); import without aliasing (`{ x as y }` double-declares in Mintlify's inlining). Mixing the const export with markdown content in one snippet used to compile to an `undefined` stub on fresh builds — fixed as of Mintlify CLI 4.2.x (verified on a cold build); if a workflow section ever renders empty on a fresh deploy, suspect this first. Mintlify's built-in components (`Badge`, etc.) are in scope inside custom snippet JSX without imports. Beware that Mintlify only compiles Tailwind classes written as static `className` literals; dynamically-assembled class strings silently don't style.
- `snippets/tables/<country>-resources.mdx` — country resource tables embedded by compliance pages.
- `snippets/guides/<country>/` — prose shared verbatim by several guides for one country. Currently `es/valid-signatures.mdx` (accepted digital-signature providers), imported by the three Spain supplier guides. Only extract text that is literally identical; keep regime-specific wording in the guide.
- `snippets/tools/` — self-contained interactive helpers, each an `<Accordion>` wrapping a component from `snippets/components/` plus a `<CodeGroup>` carrying the same logic as copyable code. The code block is not redundant: custom JSX doesn't survive into the `.md` export, so it is the only version agents reading the docs can use. Currently `fr-test-party.mdx` (Chorus Pro test SIREN → GOBL party), imported by `guides/fr-chorus-pro-supplier.mdx` and `snippets/invoices/fr/chorus-pro-accordion.mdx`.

When you import a snippet, prefer giving the import a country-prefixed component name to avoid collisions when a page composes snippets from multiple countries (e.g. `EsCompliance`, `VfInv`).

## GOBL invoice examples workflow

The `.min.mdx` / `.mdx` pairing in `snippets/invoices/` (and the other GOBL-example subtrees) is maintained by two scripts. Both require the `gobl` CLI on `PATH`.

- `./gobl-build.sh` — finds every `*.min.mdx`, extracts the JSON code block, runs `gobl build` (which calculates totals, fills UUIDs, validates), and writes the full output to the matching `*.mdx`. The output block title is hardcoded to `Built version`.
- `ruby gobl-unbuild.rb <file>` — reverse direction: strip a built GOBL document down to the minimal input by removing fields that don't affect the digest, plus all UUIDs. Use `-i` to modify in place. Useful when promoting a hand-authored full example back to a `.min.mdx`.

Never edit `<name>.mdx` directly — your changes will be lost the next time `gobl-build.sh` runs. Edit `<name>.min.mdx` and rebuild.

## API reference pages

Each operation under `api-ref/<service>/...` is a small `.mdx` page that points Mintlify at a specific OpenAPI operation. The OpenAPI YAMLs in `openapi/` are the substantive source. To add an endpoint:

1. Add the operation to the relevant `openapi/<service>_v1.yaml`.
2. Create a thin `api-ref/<service>/<group>/<op>.mdx` mirroring the existing siblings.
3. Register the page in `docs.json` under the matching API Reference group.

`mint openapi-check <file>` validates an OpenAPI spec locally.

## FAQ tooling

One helper script maintains `snippets/faqs/`:

- `scripts/fill-empty-faqs.sh` — generates a single placeholder `<Accordion>` for every empty `leaves/*/(compliance|invoicing|supplier|receiving|reporting).mdx`, with a question tailored to the (country, scope, task, category). The placeholders carry a `*Placeholder — to be replaced with reviewed content.*` body and exist so composers don't import empty files.

## Local development

Prereqs: Node.js + the Mintlify CLI (`npm i -g mint`). For GOBL example tooling: the `gobl` CLI and Ruby 3+.

```
mint dev                 # local preview at http://localhost:3000
mint broken-links        # report broken cross-references
mint openapi-check FILE  # validate one OpenAPI spec
mint rename OLD NEW      # rename a page and rewrite every reference
mint update              # update the CLI if local preview drifts from prod
```

There is no `package.json`, build step, or test suite at the repo root — Mintlify owns the build, and PRs are previewed by the Mintlify GitHub app. The only repo-local scripts are the GOBL and FAQ tooling above.

## Agent-facing files

Mintlify publishes every root-level `.md` file verbatim (this file is live at `docs.invopop.com/CLAUDE.md`), so never put secrets or internal-only notes in a root `.md`. Three files exist specifically for AI agents that *consume* the docs; keep them consistent with each other when the product or GOBL changes:

- `llms.mdx` → `/llms` (nav: Get Started, after Quickstart; `/api-ref/llms` redirects here). The long-form primer: mental model, "GOBL in ten rules", "Invopop in ten rules", the seven-call curl loop, copyable prompts, and URL routing tables. Every JSON example on it must build with the current `gobl` CLI.
- `AGENTS.md` → `docs.invopop.com/AGENTS.md`. The condensed version integrators paste into their own agent instructions. It is **not** instructions for working in this repo — that is this file.
- `skill.md` → `/skill.md`, installed by `npx skills add https://docs.invopop.com`. Overrides Mintlify's auto-generated skill; follows the agentskills.io frontmatter (`name`, `description`, `metadata`). Keep it under ~6k tokens.

`<Prompt>` idiom (Mintlify component): `<Prompt description="…" icon="…" actions={["copy", "cursor"]}>` with the prompt text as children. Children are copied literally, so write prose only — no `{}` braces, no `<…>` placeholders (use `UPPER_CASE` words), and escape `*` as in body text. A good prompt is self-contained: it names the `.md` URLs to read first, says which env var holds the token (`INVOPOP_TOKEN`), states the task, and repeats the relevant constraints (no hand-computed totals, sandbox only, don't invent codes). Place at most one per page, after the intro or setup and before the hands-on section. Reference examples: `get-started/quickstart.mdx`, `guides/es-verifactu.mdx`, `guides/peppol.mdx`.

The `gobl` CLI now ships from `github.com/invopop/gobl.dev` (`go install github.com/invopop/gobl.dev/cmd/gobl@latest`); the old `invopop/gobl/cmd/gobl` path no longer exists. `gobl.dev` also exposes a public build API (`POST https://gobl.dev/v0/build`, body `{"data": …}`) that is handy for checking examples without a workspace.

## Conventions and gotchas

- **Asterisks in MDX**: escape `*` inside body text where it would otherwise start emphasis (`VERI\*FACTU`). Inside `<Accordion title="…">` or other JSX prop strings, the literal `*` is fine.
- **Imports**: snippets import paths are absolute and start `/snippets/...`. Page-to-page links are root-relative (`/guides/es-verifactu`), not file paths.
- **Country folder slugs are ISO-2 lowercase** in `snippets/` (`ar`, `be`, `br`, `de`, `es`, `fr`, `gr`, `it`, `mx`, `no`, `pl`, `pt`). Page filenames under `compliance/`, `faq/`, `timelines/` use the full country name (`compliance/spain.mdx`).
- **Region pages** (`compliance/americas.mdx`, `compliance/europe.mdx`, etc.) are the parent pages of each regional group in the nav — they generally summarise their region.
- **Redirects**: prefer adding to `docs.json` `redirects` over leaving stale slugs. Many existing redirects fold legacy `/guides/countries/...` and `/guides/features/...` paths into the flatter current structure.
- **No README/doc creation by default**: only create new top-level `.md`/`.mdx` files when explicitly asked, or when adding a new documentation page that belongs in the nav.
- **Branch policy**: develop on the branch specified in the session brief; never push to `main` directly.
