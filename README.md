# UGC Pay

Pay-per-video UGC ads in USDC on Stellar.

Small businesses in Latin America order a custom AI-made UGC video ad and pay for it in USDC on Stellar through a SEP-7 payment link. A Horizon listener detects the confirmed payment, matches it to the order (memo, amount, asset) and triggers the content pipeline: brief, script variants, scoring and render request. The agency is paid in the same operation, with an optional split to a freelance creator using native Stellar payments.

## Status
Prototype. The content pipeline exists as a dry-run MVP; the Stellar payment layer is being built during the BAF x Stellar Instaward sprint (Dec 14, 2026 to Jan 12, 2027).

## Roadmap (30-day sprint)
- Week 1: pipeline code published, order service, SEP-7 payment link and QR
- Week 2: Horizon payment listener on testnet, payment triggers order and pipeline
- Week 3: optional creator split payout, order/payment page, end-to-end flow
- Week 4: public testnet demo, docs, demo video and final report

## Stack
Stellar (USDC, SEP-7, Horizon), Freighter / Stellar Wallets Kit, Python, LLM-based script generation.

## Author
Agustín Ken, Chaco, Argentina. Telegram @Agustintexme

## License
MIT
