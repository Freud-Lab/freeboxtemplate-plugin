# FreeBoxTemplate plugin

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-freud-lab-freeboxtemplate-plugin-24c30560/badge.svg)](https://www.tensorblock.co/mcp/servers/github-freud-lab-freeboxtemplate-plugin-24c30560)

<img src="assets/icon.png" alt="FreeBoxTemplate icon" width="96" height="96">

Find FEFCO and ECMA box templates, check size limits, and get flat sheet sizes with a link to the dieline editor.

This repository holds the plugin manifests and setup notes that connect AI apps to the hosted [FreeBoxTemplate](https://freeboxtemplate.com) MCP server. The server itself runs at `https://freeboxtemplate.com/mcp`, and its code is not in this repository.

## Connect

| Setting | Value |
|---|---|
| Server URL | `https://freeboxtemplate.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in or API key | None |
| Official MCP Registry name | `com.freeboxtemplate/box-templates` |

Claude Code:

```bash
claude mcp add --transport http freeboxtemplate https://freeboxtemplate.com/mcp
```

Codex:

```bash
codex mcp add freeboxtemplate --url https://freeboxtemplate.com/mcp
```

Kiro:

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=freeboxtemplate&config=%7B%22url%22%3A%22https%3A%2F%2Ffreeboxtemplate.com%2Fmcp%22%7D)

For other apps, add the server URL as a remote MCP server. The [setup page](https://freeboxtemplate.com/tools/mcp) has more examples, the full tool reference, and current usage limits.

## Tools

All three tools are read-only.

| Tool | What it does |
|---|---|
| `search_box_templates` | Finds box templates by name, code, category, or the box size you need. |
| `get_box_template` | Shows the smallest and largest size and the board thicknesses a template supports. |
| `get_box_dieline` | Works out the flat sheet size, outside size, and cut and crease lengths. Checks the fit on A4, A3, Letter, or Tabloid paper. |

## Try asking

- Find mailer box templates that work for a 200 x 150 x 75 mm box.
- What sizes and board thicknesses does the FEFCO 0427 mailer box support?
- Size a straight tuck end box at 3 x 2 x 5 in with 0.5 mm board. Does the flat sheet fit on Letter or Tabloid paper?

## Good to know

- The plugin runs no code on your computer. The sizes and search terms your AI app sends to a tool go to `freeboxtemplate.com`.
- The server returns numbers and links, not PDF, SVG, or DXF files. Open the editor link to preview the box in 2D and 3D, then sign in with a free account to download.
- Sizes work in millimeters or inches. Board thickness is in millimeters.
- FreeBoxTemplate does not print, order, or ship boxes, and it does not create artwork.
- Make a test sample before a production run.

## Support

Email support@freeboxtemplate.com. See also the [privacy policy](https://freeboxtemplate.com/privacy) and [terms](https://freeboxtemplate.com/terms).

## License

The files in this repository are under the [MIT License](LICENSE). It does not cover the hosted service, the box templates, or the FreeBoxTemplate name and logo.
