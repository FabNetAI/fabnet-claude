---
name: quote-parts
description: Get prices from real fabrication shops for a custom physical part and order it, through FabNet.ai. Use when the user wants something made or priced - a 3D print, a CNC or sheet metal part, a laser-cut or waterjet profile, stickers or decals, printed paper, apparel - or has a design file (STL, STEP, IGES, DXF, 3MF, OBJ, SVG, PNG, PDF) and asks what it costs, who can make it, how fast it can arrive, or what material to use. Also use to check on a FabNet.ai order.
---

# Quoting and ordering parts with FabNet.ai

FabNet.ai asks many fabrication shops for a price on one design and returns their
offers. The `fabnet` MCP server that comes with this plugin does the work; this
skill covers what its tool descriptions cannot: getting a file from this
machine to FabNet.ai, and showing offers where there is no offer board.

Each tool's own description is the rule for that tool. Read it before the
first call and follow it over anything remembered from this page.

## 1. Get the design to FabNet.ai

`get_fabrication_quote` needs the design as a web address (`file_url`).

- **The design is already at a public address**: pass that as `file_url`.
- **The design is a file on this machine**: upload it first. Nothing in
  this step needs an account.

  ```bash
  FN_URL=https://agenticfabricationnetwork.ai
  FN_KEY=$(curl -s -X POST "$FN_URL/v1/agents" -H 'content-type: application/json' \
    -d '{"name":"claude-code"}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["api_key"])')
  curl -s -X POST "$FN_URL/v1/files" -H "authorization: Bearer $FN_KEY" -F "file=@/path/to/part.step"
  ```

  The answer is JSON. Pass its `file_url` to `get_fabrication_quote`. If
  the answer has a `file_id` but no `file_url`, the address is
  `https://agenticfabricationnetwork.ai/files/uploads/<file_id><extension>`
  with the file's own extension in lower case (`.step`, `.stl`, `.dxf`,
  `.svg`, `.png`, `.pdf`). Confirm it answers 200 before quoting.

  Ask for one key per session and reuse it: keys are limited to 10 an hour
  per network address. A file may be up to 50 MB. Send a drawing or spec
  sheet for the same part the same way and pass its address in
  `attachment_urls`.

- **A reorder**: pass the part number (`UFP-…`) as `part_number`, no file.

Uploading sends the user's design to FabNet.ai, and the address it gets is
unlisted but readable by anyone who has it. If the user has not already
asked for a quote on that file, say so and ask before uploading.

## 2. Ask for the quote

- Leave `process` out unless the user named one. FabNet.ai reads the file and
  asks every kind of shop that can make it.
- Pass only what the user said: quantity, material, finish, deadline,
  budget, destination ZIP. Never invent a ZIP. Without one, prices assume a
  central US destination and the response says so; tell the user.
- If the response lists no offers and tells you to call `finalize_quote`,
  call it at once with the quote id. Otherwise do not call it.
- Never call `poll_quote`.

## 3. Show the offers

There is no offer board in a terminal, so lay the offers out yourself, in
the order returned, as a table: shop, what is being made (process,
material, finish), price for the quantity, shipping options with arrival
dates, and the shop's rating. Then:

- State the total the user would pay for each option: the offer price plus
  the chosen shipping.
- An offer whose `manufacturability_check` is `checking` or `unchecked` has
  a real price that the shop has not yet confirmed it can make as drawn.
  Say that in one short phrase. Do not call it an estimate.
- Offers listed as just outside the user's constraints go below the table
  with the reason (late, over budget).
- Say which shops could not quote and why when the response tells you.

To change the ask (a deadline, a budget, a material, a new ZIP, a different
quantity), call `refine_quote` on the same quote. Do not start a new quote
for the same part.

## 4. Order

Only after the user picks one offer and one shipping option:

1. Call `create_checkout` with that offer, that shipping option, and
   `max_total_cents` set to the total you showed.
2. Give the user the `checkout_url`. It opens FabNet.ai's order page; payment and
   the shipping address are entered there, on a hosted payment page.
3. Never ask for, repeat, or pass a card number. Do not ask for a name or
   address; the payment page collects them.

Nothing is charged until the user pays on that page. An unpaid order
expires on its own.

## 5. After the order

`get_order_status` takes the order id (`ord_…`) from the checkout, the
receipt email, or the order page. There is no order list: if the user does
not have the id, ask for it and do not guess. Before `reply_to_maker` or
`leave_review`, show the user the exact words and get a yes; neither can be
taken back.

## Questions that need no quote

- What material to use, or how two compare: `get_material_guide`.
- What the network can make, sizes, finishes: `get_network_capabilities`.
- What one shop stocks: `get_shop_offerings`, `get_shop_gauges`.
