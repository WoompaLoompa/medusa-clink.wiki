# medusa-plugin-bitcoin-lightning-via-clink

Welcome to the **medusa-plugin-bitcoin-lightning-via-clink** wiki!

This plugin enables [Bitcoin](https://Bitcoin.org/Bitcoin.pdf) [Lightning](https://lightning.network) payments for [MedusaJS](https://MedusaJS.com) eCommerce stores via the [CLINK protocol](https://clinkme.dev).

## Quick Links

- [Getting Started](Getting-Started) - Installation and basic setup
- [Configuration](Configuration) - All available options
- [Guide for Merchants](Guide-for-Merchants) - Setting up your store
- [Guide for Customers](Guide-for-Customers) - How to pay
- [Subscriptions](Subscriptions) - Auto-renewal with nDebit
- [Currency Sources](Currency-Sources) - Exchange rate providers
- [Troubleshooting](Troubleshooting) - Common issues and fixes
- [Contributing](Contributing) - How to contribute
- [Changelog](Changelog) - Version history
- [FAQ](Frequently-Asked-Questions) - Frequently asked questions

## What is CLINK?

**CLINK** (Common Lightning Interface for Nostr Keys) is a protocol for Lightning Network payments that uses Nostr for transport. Unlike traditional methods, it doesn't require a web server for your Lightning node.

### Benefits

- ⚡ **Instant payments** - Settled in seconds
- 🔒 **Self-custodial** - Your node, your funds
- 🌐 **No server required** - Uses Nostr relays
- 🔐 **Privacy-preserving** - Ephemeral keys for requests

## Getting Started in 3 Steps

### 1. Install

```bash
npm install medusa-plugin-bitcoin-lightning-via-clink
```

### 2. Configure

```typescript
// medusa-config.ts
{
  resolve: "medusa-plugin-bitcoin-lightning-via-clink",
  id: "clink",
  options: {
    noffer: "noffer1...",  // Your CLINK offer
    currencySource: "coingecko"
  }
}
```

### 3. Enable

Go to **Settings > Regions** and enable **Lightning (CLINK)**.

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Customer   │────▶│  Storefront │────▶│   Medusa    │
│  (Wallet)   │◀────│  (QR Code)  │◀────│  (Plugin)   │
└─────────────┘     └─────────────┘     └─────────────┘
                           │                    │
                           │      Nostr         │
                           └────────────────────┘
                                    │
                           ┌────────────────────┐
                           │  Merchant's Node   │
                           │  (Lightning.Pub)   │
                           └────────────────────┘
```

## Support

- Open GH Issues: https://github.com/WoompaLoompa/medusa-clink/issues
- GH Discussions: https://github.com/WoompaLoompa/medusa-clink/discussions
- In Medusa Discord: https://discord.com/channels/876835651130097704/1529853260276437123/1533081096026067014
- In SN announcement: https://stacker.news/items/1534561/r/06bc1a977d

## License

GPL-3.0
