# MCPlix QA Tools — Gemini CLI context

This extension adds ten remote MCPlix MCP servers (36 tools) to Gemini CLI. Every server is a public, stateless Streamable HTTP endpoint: **no API key, no sign-up, 3 free calls a day per tool**. All tools are deterministic — no LLM is called by the server — and return a compact JSON receipt.

## When to use which server

| Need | MCP server prefix | Key tools |
| --- | --- | --- |
| Audit a public web page's SEO meta, Open Graph / Twitter cards, WCAG contrast and broken links | `mcplix-web-seo-a11y` | `audit_web_page`, `check_color_contrast` |
| QA a game thumbnail, app screenshot or social image before release | `mcplix-completion-receipt-qa` | `audit_single_asset`, `audit_asset_bundle` |
| Check a Roblox `.glb` against UGC / prop specs (triangles, meshes, textures, UVs, bounds) | `mcplix-roblox-glb-spec-qa` | `validate_roblox_glb`, `validate_roblox_glb_batch` |
| Check Roblox UGC item names, attachment names, texture policy, rejection messages, Robux net | `mcplix-roblox-ugc-policy` | `audit_ugc_metadata`, `validate_attachment_category`, `check_texture_policy`, `triage_ugc_rejection`, `calc_ugc_robux_net` |
| Check invoice math, duplicate charges, fraud red flags, normalize dates/money, margin | `mcplix-invoice-receipt-qa` | `audit_invoice_math`, `detect_duplicate_charges`, `screen_invoice_fraud`, `normalize_financial_fields`, `calc_margin_breakeven` |
| Check a customer reply for PII, refund promises, tone; spam reviews; refund policy; redact PII | `mcplix-cs-review-qa` | `audit_cs_reply`, `detect_spam_review`, `check_refund_eligibility`, `redact_pii`, `check_tone_brand` |
| Get a YouTube / Shorts transcript and analyze the first 3-second hook | `mcplix-youtube-hook-analyzer` | `extract_transcript_hook`, `extract_transcript_batch` |
| Convert clothing, shoe, ring, belt, hat and pet sizes across US / UK / EU / JP / KR | `mcplix-global-size-converter` | `convert_single_size`, `convert_size_chart_bundle`, `list_supported_categories` |
| Scale a recipe, convert cups / oven temperatures, decode allergens, kimchi salt % | `mcplix-tastefullyjoy-kitchen` | `scale_recipe`, `convert_cooking_unit`, `convert_appliance`, `decode_allergens`, `calc_kimchi_salt` |
| Convert wood lengths, board feet (incl. Korean 재), lumber sizes, wood terms, screws, sandpaper grit | `mcplix-grain-woodworking` | `convert_wood_length`, `calc_board_feet`, `lookup_lumber_size`, `lookup_wood_term`, `convert_hardware_grit` |

## How to call them well

1. Call `tools/list` (or `/mcp`) first if you are unsure of a tool's exact argument names — every tool ships a JSON input schema, examples and an `outputSchema`.
2. Pass inputs exactly as their schema says (for example base64 or a public HTTPS URL for images / GLB files; exact decimal strings for money).
3. Read the receipt: `verdict` (`pass | needs_fix | unverified`), `score` (0–100 where applicable), `issues` with evidence, `fixes`, and the explicit `unverified` / `studio_unverified` list.
4. Quote `error_code` from a failed receipt instead of guessing what went wrong.

## Honest limits to repeat to the user

- **Cold start:** the first call after ~15 minutes idle can take up to ~50 seconds (free Render instance). Later calls answer in 0.1–1.5 s.
- **Rate limit:** 60 tool calls per minute per IP on the direct endpoints. `youtube-hook-analyzer` may return `error_code: rate_limited` because YouTube throttles shared cloud IPs.
- **Public URLs only:** private, loopback and non-http(s) URLs are rejected on purpose.
- **Static analysis only** where relevant: the SEO audit does not execute JavaScript or fetch external CSS; the Roblox GLB checker cannot prove avatar clipping, lighting or upload eligibility (`studio_unverified`).
- **Not professional advice:** invoice fraud screening, CS review scoring, UGC policy signals, kitchen guidance, size charts and woodworking values are rule-based indicators. Not legal, tax, medical, food-safety or official Roblox moderation decisions. Roblox is a trademark of Roblox Corporation; MCPlix is not affiliated with or endorsed by Roblox Corporation.
- **Pricing:** 3 free calls a day on every tool. Paid per-check checkout, where live, is handled on Apify Store and is separate from this extension.
