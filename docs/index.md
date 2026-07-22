# Pixiray Docs

Welcome to the Pixiray documentation & knowledge base.

This site collects **public-facing** engineering docs, tooling guides, and shared
knowledge. It is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/)
and deployed automatically to [docs.pixiray.ninja](https://docs.pixiray.ninja/).

!!! warning "Public site"
    This site is **public**. Do not add internal, sensitive, or customer-specific
    information here. Internal knowledge belongs in the private
    `pixiray-ai/knowledge` repository, not on this page.

## Sections

<div class="grid cards" markdown>

-   :material-tools: **Tooling**

    ---

    Developer environment & workflow guides.

    [:octicons-arrow-right-24: Tooling](tooling/index.md)

-   :material-cog: **Engineering**

    ---

    Technical write-ups, runbooks, and infrastructure notes.

    [:octicons-arrow-right-24: Engineering](engineering/index.md)

-   :material-book-open-variant: **Knowledge**

    ---

    Shared, public-safe knowledge and references.

    [:octicons-arrow-right-24: Knowledge](knowledge/index.md)

</div>

## Contributing

Docs live in [`pixiray-ai/docs`](https://github.com/pixiray-ai/docs). Add a Markdown
file under `docs/`, wire it into the `nav:` in `mkdocs.yml`, and open a PR — the
[deploy workflow](https://github.com/pixiray-ai/docs/actions) builds and publishes on
merge to `main`.

Local preview:

```bash
pip install -r requirements.txt
mkdocs serve
```
