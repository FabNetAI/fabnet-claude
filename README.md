# FabNet.ai for Claude

Get real prices from fabrication shops for a custom part, compare the
offers, and order the one you choose, without leaving Claude. Works for 3D
printing, CNC machining, sheet metal, laser cutting, stickers and decals,
printed paper, and apparel.

## Install

In Claude Code:

```
/plugin install fabnet-ai --marketplace FabNetAI/fabnet-claude
```

On claude.ai, in the desktop app or in Cowork: open **Customize > Plugins >
Add > Add marketplace**, enter `FabNetAI/fabnet-claude`, and add FabNet.ai.

Then ask for what you need:

- "How much to 3D print `bracket.stl` in something stronger than PLA?"
- "Get me quotes for 10 of `plate.step` in 6061, anodized, shipped to 78701 by Friday."
- "What aluminum sheet thicknesses can I get laser cut?"

## What is in it

| Part | What it does |
|---|---|
| `.mcp.json` | Connects Claude to FabNet.ai's server at `https://agenticfabricationnetwork.ai/mcp`. No account, no login. |
| `skills/quote-parts` | Tells Claude how to send a file from your machine to FabNet.ai, lay out the offers, and hand you the payment link. |

The plugin holds no code. Quotes are free. Choosing an offer gives a link
to an order page on agenticfabricationnetwork.ai; payment and the shipping
address are entered on a hosted payment page run by Stripe, never in the
chat.

## What leaves your machine

To quote a design file that is on your machine, Claude uploads it to FabNet.ai.
The stored file gets an unlisted address that anyone holding it can read.
FabNet.ai shares the design with the shops it asks for a price.

- Privacy: https://agenticfabricationnetwork.ai/privacy
- Terms: https://agenticfabricationnetwork.ai/terms
- Support: https://agenticfabricationnetwork.ai/support

## License

Copyright (c) 2026 FabNet AI Inc. All rights reserved. You may install and
use this plugin with FabNet.ai; you may not copy, change or redistribute it.
See [LICENSE](LICENSE).
