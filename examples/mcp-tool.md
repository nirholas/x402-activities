# Exposing x402-activities as an MCP tool

[MCP](https://modelcontextprotocol.io) lets Claude (and other MCP clients) call
this service directly. The wrapper below holds the wallet, pays the x402
invoice, and hands the artifact straight back to the model.

## Minimal server

```ts
// mcp-x402-activities.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { privateKeyToAccount } from "viem/accounts";
import { z } from "zod";

const BASE_URL = process.env.ACTIVITIES_URL ?? "http://localhost:4021";

const client = new x402Client().register(
  "eip155:*",
  new ExactEvmScheme(privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`)),
);
const payFetch = wrapFetchWithPayment(fetch, client);

const server = new McpServer({ name: "x402-activities", version: "0.1.0" });

server.tool(
  "search_activities",
  "Search bookable tours and activities around a coordinate",
  {
    lat: z.number().describe("Latitude, -90…90."),
    lon: z.number().describe("Longitude, -180…180."),
    radius: z.number().optional().describe("Search radius in kilometres, 0…20. Default 1."),
  },
  async (args) => {
    const url = `${BASE_URL}/search?lat=${args.lat}&lon=${args.lon}&radius=${args.radius ?? 1}`;
    const res = await payFetch(url);
    if (!res.ok) throw new Error(`GET /search → ${res.status}`);
    return { content: [{ type: "text", text: JSON.stringify(await res.json(), null, 2) }] };
  },
);

await server.connect(new StdioServerTransport());
```

## Wire it into Claude Desktop

`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "x402-activities": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/mcp-x402-activities.ts"],
      "env": {
        "PRIVATE_KEY": "0xYourFundedTestKey",
        "ACTIVITIES_URL": "http://localhost:4021"
      }
    }
  }
}
```

## Spending caps

Each GET /search call costs $0.003. Add a budget check to the
client so a runaway loop cannot drain the wallet:

```ts
let spentMicros = 0n;
const CAP_MICROS = 1_000_000n; // $1.00 in USDC atomic units

// Runs before every payment is signed; returning abort stops the payment.
// (x402 v2 receipts carry no amount, so the cap reads the requirement.)
client.onBeforePaymentCreation(async ({ selectedRequirements }) => {
  const amount = BigInt(selectedRequirements.amount);
  if (spentMicros + amount > CAP_MICROS) return { abort: true, reason: "x402 spend cap reached" };
  spentMicros += amount;
});
```

## Notes

- The tool descriptions above come from [`skill.md`](../skill.md) — keep them in
  sync so the model knows exactly what it is buying.
- Paying on Solana instead? Register `ExactSvmScheme` from `@x402/svm/exact/client`
  for `"solana:*"` on the same `x402Client`; the 402 challenge already advertises
  the Solana rail, so nothing on this server changes.
- Discovery for autonomous agents: [`/.well-known/x402`](../public/.well-known/x402).
