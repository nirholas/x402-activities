# Raw HTTP walkthrough — 402 → pay → 200

Everything below is plain `curl`. No SDK required.

## 0. Start the server

```bash
npm install
npm run dev      # http://localhost:4021
```

## 1. Free routes need no payment

```bash
curl -s http://localhost:4021/health
curl -s http://localhost:4021/ | jq
curl -s http://localhost:4021/.well-known/x402 | jq
```

## 2. Call a paid route with no payment → 402, both rails

```bash
curl -s -i "http://localhost:4021/search?lat=41.3851&lon=2.1734&radius=2"
```

```http
HTTP/1.1 402 Payment Required
Content-Type: application/json
PAYMENT-REQUIRED: eyJ4NDAyVmVyc2lvbiI6Miwi…
```

The `PAYMENT-REQUIRED` header is the base64 of the same object the body carries:

```json
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "http://localhost:4021/search",
    "description": "Search bookable tours and activities around a coordinate",
    "mimeType": "application/json",
    "serviceName": "x402-activities"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:84532",
      "amount": "3000",
      "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
      "payTo": "0x40252CFDF8B20Ed757D61ff157719F33Ec332402",
      "maxTimeoutSeconds": 120,
      "extra": { "name": "USDC", "version": "2" }
    },
    {
      "scheme": "exact",
      "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1",
      "amount": "3000",
      "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",
      "payTo": "WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW",
      "maxTimeoutSeconds": 120,
      "extra": { "feePayer": "<the facilitator's fee payer>" }
    }
  ],
  "extensions": { "bazaar": { "info": { "input": { … }, "output": { … } }, "schema": { … } } },
  "hint": "Pay in USDC on Base or Solana with any x402 v2 client; your client picks the rail. See /.well-known/x402"
}
```

Networks are CAIP-2 ids: `eip155:84532` is Base Sepolia and
`solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` is Solana Devnet (the defaults). With
`NETWORK=base` they are `eip155:8453` and `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`.

`amount` is in USDC atomic units (6 decimals): `3000` = $0.003.

## 3. Build the payment

Pick **one** entry from `accepts`.

**EVM (Base):** sign an EIP-3009 `transferWithAuthorization` for
`amount` USDC to `payTo`. No gas needed from you — the facilitator
submits it.

**Solana:** build an SPL `transferChecked` of `amount` USDC to
`payTo`, with `extra.feePayer` as the transaction fee payer, and sign it. You
need USDC only — the facilitator sponsors the SOL fee.

Either way, base64-encode the x402 v2 `PaymentPayload`, which echoes the entry
you picked in `accepted`:

```json
{ "x402Version": 2, "resource": { … }, "accepted": { <the accepts entry you picked> }, "payload": { … } }
```

In practice, let a library do it:

```bash
PRIVATE_KEY=0xYourTestKey npm run client
```

## 4. Repeat the request with the header → 200 + artifact

```bash
curl -s -i "http://localhost:4021/search?lat=41.3851&lon=2.1734&radius=2" \
  -H "PAYMENT-SIGNATURE: <base64 payload>"
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
PAYMENT-RESPONSE: eyJzdWNjZXNzIjp0cnVlLCJ0cmFuc2FjdGlvbiI6…
```

```json
{
  "source": "fixture",
  "query": {
    "latitude": 41.3851,
    "longitude": 2.1734,
    "radiusKm": 2
  },
  "count": 5,
  "activities": [
    {
      "id": "FIX-1HQ4KZ-1",
      "name": "Food tasting near 41.39, 2.17 #1",
      "shortDescription": "Progressive tasting across five family-run spots: street food, market stalls, and a hidden wine bar.",
      "latitude": 41.386204,
      "longitude": 2.17198,
      "price": {
        "amount": "55.00",
        "currencyCode": "EUR"
      },
      "rating": 4.6,
      "pictures": [],
      "bookingLink": "https://example.com/book/FIX-1HQ4KZ-1",
      "minimumDuration": "PT3H"
    },
    {
      "id": "FIX-1HQ4KZ-2",
      "name": "Sunset cruise near 41.39, 2.17 #2",
      "shortDescription": "Golden-hour boat cruise with onboard commentary and a welcome drink.",
      "latitude": 41.383911,
      "longitude": 2.176042,
      "price": {
        "amount": "40.00",
        "currencyCode": "EUR"
      },
      "rating": 4.2,
      "pictures": [],
      "bookingLink": "https://example.com/book/FIX-1HQ4KZ-2",
      "minimumDuration": "PT2H"
    }
  ],
  "retrievedAt": "2026-08-07T02:14:33.512Z"
}
```

Decode the receipt:

```bash
echo '<PAYMENT-RESPONSE value>' | base64 -d | jq
# { "success": true, "transaction": "0x…", "network": "eip155:84532", "payer": "0x…" }
```

The artifact is in the body of that same 200. There is nothing else to fetch.
The payment is settled only because the route answered 200: a 4xx or 5xx
answer settles nothing, so you are not charged for it.

## All paid routes

```bash
curl -s "http://localhost:4021/search?lat=41.3851&lon=2.1734&radius=2" -H "PAYMENT-SIGNATURE: <payload>"   # $0.003
```
