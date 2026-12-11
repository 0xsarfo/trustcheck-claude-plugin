# TrustCheck for Claude

Check before you pay in Ghana. This plugin connects Claude to [TrustCheck](https://trustcheckapp.com), Ghana's trust platform. Ask Claude about a phone number, a seller's Instagram, a website, a business, a company licence, a MoMo message, a used car or a price, and Claude answers from TrustCheck's data, with links.

## What's inside

- **A connector** to TrustCheck's remote MCP server at `https://trustcheckapp.com/mcp` (no sign-in, read-only). It has 15 tools:
  - check a Ghana phone number, Instagram/TikTok/Facebook account or website for scam reports and official warnings
  - search businesses, see a business's trust score and reviews
  - check licences with Ghana's regulators (Bank of Ghana, SEC, NIC, Gaming Commission, CSA, Labour Department, GTEC, NCA)
  - Scam Watch: official scam warnings
  - check a MoMo or payment message for warning signs
  - Car Check by VIN or chassis number: decode, US auction history, recalls, owner complaints, crash ratings, fuel cost, import age rule, duty band, TrustCheck's own history of the car
  - car model report by make, model and year
  - Price Check across Ghana's online shops, with a "too cheap to trust" line
  - cedi exchange rates, Treasury bill rates, fuel prices, MoMo charges, a loan calculator and a TraffiTech late fine calculator
- **A skill** (`skills/trustcheck/SKILL.md`) that tells Claude when to use these tools and how to report results honestly. For example, "no reports" is never treated as proof of safety.

## Install

**Claude Code:**

```
/plugin marketplace add 0xsarfo/trustcheck-claude-plugin
/plugin install trustcheck@trustcheck
```

**Claude.ai and the Claude apps:** add TrustCheck from the connector directory, or add a custom connector with the URL `https://trustcheckapp.com/mcp`.

## What it sends and runs

The plugin runs no code on your computer. It contains a skill, which is text, and the address of TrustCheck's server. When Claude uses a tool, it sends TrustCheck only that tool's input, such as the number, VIN, product name or message text. TrustCheck does not receive your name, your Claude account or your conversation. Details: [TrustCheck in Claude](https://trustcheckapp.com/claude) and the [privacy policy](https://trustcheckapp.com/legal/privacy-policy#claude).

## TrustCheck's own paid service in results

Every tool is free to use. One result carries a line about a paid TrustCheck service: `check_number_or_account` returns `next_steps.investigation`, which offers hand research of the number by TrustCheck staff for GH₵20, paid on trustcheckapp.com. The skill tells Claude to share that link only when the person wants more than the data shows. Results carry no affiliate links and no other promotion.

## Support

support@trustcheckapp.com · https://trustcheckapp.com/contact

## License

MIT
