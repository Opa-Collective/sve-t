# SVE MCP server

Search and read the works of SVE (Systemic Verification Engineering) by Artiom Kovnatsky from Claude or any other MCP client,
and check every quote against the original PDF page. Read-only, no sign-in:

    https://mcp.sve-t.com/mcp

It covers 68 works (62 with their original PDFs), their published code and the license registry. Most works are research
proposals or hypotheses, not established results: the server is meant for reading, checking and criticising them.

## Connect

- **Claude (web, desktop):** [Customize → Connectors](https://claude.ai/customize/connectors) → Add → Add custom connector, paste the address above. If asked about
  authentication, choose \"No sign-in\".
- **Claude Code:** `claude mcp add --transport http sve https://mcp.sve-t.com/mcp`
- **Other clients:** add a remote server with the transport "Streamable HTTP" and the address above, without authentication.

## Tools

| Tool | What it does |
|---|---|
| `search(query)` | the 10 best passages with their PDF page and link; search in English and Russian |
| `fetch(id)` | reads a document, 20,000 characters at a time |
| `view_page(id, page)` | shows a page of the original PDF as an image: formulas, tables, figures |
| `list_files(prefix)` | lists documents: `texts/`, `code/` and `SVE_License_Registry/` |

## Try it

- "Search SVE for the Consequence Gap and cite the work with its PDF page."
- "Show me page 3 of A15."
- "List the SVE code files for F03."
- "Which SVE license is in force, and what does it say about commercial use?"

Texts were extracted from PDFs, so formulas and tables may be garbled: the PDF governs.

## Privacy

Search queries and IP addresses are not logged or stored. Details: [sve-t.com/privacy.html](https://sve-t.com/privacy.html).

## Links and contact

[sve-t.com](https://sve-t.com) · [project code on Hugging Face](https://huggingface.co/skovnats/sve-t) ·
[license registry](https://codeberg.org/skovnats/sve-archive/src/branch/master/sve-license-registry) · artiomkovnatsky@pm.me

This is the documentation page of the server. License: [SVE License v6.0](https://huggingface.co/skovnats/sve-t/blob/main/LICENSE).
