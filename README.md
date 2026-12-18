# ToolGuava MCP server

The tools from [toolguava.com](https://toolguava.com) for Claude, Cursor and any other app that speaks the
Model Context Protocol (MCP). 42 text, data, developer, SEO and calculator tools.

- Runs on your own computer. Nothing you pass to a tool is sent to ToolGuava or anywhere else.
- Makes no network requests and reads no files.
- No account and no API key.

Full install guide: https://toolguava.com/mcp/

## Install

Needs Node.js 20 or newer.

### Claude Code

```
claude mcp add toolguava -- npx -y https://toolguava.com/mcp/toolguava-mcp.tgz
```

### Claude Desktop and Cursor

Add this to `claude_desktop_config.json` (Claude Desktop) or `~/.cursor/mcp.json` (Cursor):

```json
{
  "mcpServers": {
    "toolguava": {
      "command": "npx",
      "args": ["-y", "https://toolguava.com/mcp/toolguava-mcp.tgz"]
    }
  }
}
```

On Windows, if the app cannot find `npx`, use `"command": "cmd"` and put `"/c", "npx"` at the start of `args`.

## Tools

Text: `count_words`, `convert_case`, `sort_lines`, `find_and_replace`, `compare_text`, `slugify`, `lorem_ipsum`,
`keyword_density`.

Data and code: `format_json`, `csv_to_json`, `json_to_csv`, `convert_yaml_json`, `format_xml`, `format_sql`,
`beautify_code`, `minify_code`, `markdown_to_html`, `base64`, `url_encode_decode`, `hash_text`, `decode_jwt`,
`test_regex`, `generate_uuid`, `generate_password`, `convert_timestamp`, `explain_cron`, `convert_color`.

Calculators: `convert_units`, `percentage`, `date_difference`, `add_to_date`, `calculate_age`, `loan_payment`,
`compound_interest`, `bmi`, `discount`, `tip`, `vat`, `profit_margin`.

SEO: `utm_link`, `meta_tags`, `robots_txt`.

The PDF, image and audio tools need a browser, so they stay on the website.

## Notes

- Finance and health calculators are for information only, not professional advice.
- `decode_jwt` reads a token. It does not check the signature.
- `generate_password` makes passwords on your computer, but they pass through your chat with the AI app.

## License

MIT. Bundled open source libraries are listed in THIRD-PARTY-NOTICES.md.

## About this repository

`dist/index.js` is the same single-file bundle that `https://toolguava.com/mcp/toolguava-mcp.tgz` installs. It is
built from the tool logic that runs on [toolguava.com](https://toolguava.com). To run it from a clone:

```
node dist/index.js
```
