# Awesome Public Streaming Datasets

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

This list is a complement to [awesome public datasets](https://github.com/awesomedata/awesome-public-datasets), a list of datasets that provide a streaming interface, typically via WebSockets.

The list includes both free APIs, and those which you have to pay to use - 💰

 - [Coinbase](https://docs.pro.coinbase.com/#websocket-feed) - Coinbase provides a free market data fee; giving access to real-time price updates, level 2 data, orders and matches. This is a high frequency feed with hundreds of events each second.
 - [Bitquery.io](https://docs.bitquery.io/v1/) - Bitquery provides blockchain data, offering real-time streaming APIs for 40+ chains, NFT APIs, and a money flow investigation tool.
 - [IEX Trading](https://iextrading.com/developer/docs/) - IEX was created in response to questionable trading practices that had become widely used across traditional exhcanges! Their API provides streaming Stock market data.
 - [Blockchain transactions](https://www.blockchain.com/api/api_websocket) - Provides real-time notifications about new transactions and blocks.
 - [Open Rail Data](https://wiki.openraildata.com/index.php/Rail_Data_FAQ) - A collection of APIs that provide data relating to the UK rail network, including reference data, train timetables, and live service updates. The live data is streamed using the STOMP protocol.
 - [CoinCap](https://docs.coincap.io/) - provides real-time pricing and market activity for over 1,000 cryptocurrencies.
 - [DexPaprika](https://api.dexpaprika.com) - DEX data for 30+ blockchains via SSE streaming, pushed as swaps land. 36M+ pools, 33M+ tokens. Free tier, no API key needed to start ([plans and limits](https://dexpaprika.com/api/pricing)). [Streaming docs](https://docs.dexpaprika.com/streaming/introduction).
 - [SiftingIO](https://sifting.io/docs/websocket) - Real-time US stock, ETF, forex, commodity and crypto prices over WebSocket. API key required; a limited free plan is available for evaluation and internal non-commercial use.
 - [Finnhub Stock API](https://finnhub.io/) - Real-Time RESTful APIs and Websocket for Stocks, Currencies, and Crypto.
 - [CoinCheck](https://coincheck.com/documents/exchange/api#websocket) - a cryptocurrency API that has a WebSocket interface (in beta)
 - 💰 [Twitter](https://developer.twitter.com/en/docs/tutorials/consuming-streaming-data.html) - Twitter provides a streaming interface for Enterprise clients 
 - 💰 [Saxo Bank OpenAPI](https://www.developer.saxo/) - This API provides access to Saxo Bank's trading engine, which includes streaming price feeds.
 - [EventSim](https://github.com/viirya/eventsim) - Program that generates event data for a fake music web site (similar to Spotify).
 - 💰 [ShadowTraffic](https://shadowtraffic.io/) - ShadowTraffic provides free and paid editions of a developer tool for generating synthetic streaming data. Mostly useful for stream processing data.
 - [TikTool Live](https://tik.tools/docs) - Real-time TikTok LIVE stream events (chat, gifts, viewers, battles) via WebSocket. Free tier: 50 req/day. 
 - 💰 [Live Tennis API](https://livetennisapi.com/) - WebSocket push feed for live tennis across ATP, WTA, Challenger and ITF: every point as it happens, with the scoreline, who is serving and match events. Speaks the Centrifugo client protocol rather than plain JSON frames. Streaming is a paid tier; the REST live-score endpoint has a free tier (100 calls/day, no card).
 - 💰 [PinnFeed](https://pinnfeed.io/docs/websocket?utm_source=github.com&utm_medium=referral&utm_campaign=directory-202612) - Pinnacle sports betting odds, prematch and live, over one WebSocket: a snapshot first, then deltas as prices move, with server-side filters (moneyline/1X2, handicaps and totals, alternate lines and periods) and a no-vig fair price on every outcome. Streaming starts at the paid Builder plan (from $139/mo, 3-day trial); the free tier is REST only with a 30 s delay (1,000 requests/day, no card). Not affiliated with Pinnacle.
 - [Helium MCP](https://heliumtrades.com/mcp-page/) - Free REST + MCP API combining ML-derived options pricing (fair value, prob_ITM, Greeks) with structured news intelligence (3.2M+ articles, 31-dimension bias scoring). 10 endpoints, JSON in/out, 50 free queries per IP. [Source](https://github.com/connerlambden/helium-mcp).
 - [openradar](https://openradar.fun) - Continuously re-polled feed of job vacancies and freelance orders from job boards, RSS, Telegram channels and ATS career pages. No-key REST API (guests see leads with a 12 h delay), per-query RSS, delta sync, webhook push for subscriptions, and an MCP server at https://openradar.fun/mcp. Research data CC BY 4.0.
 - [Sports Odds API](https://apify.com/publicrecords/sports-odds-api) - Live odds from 24 Kambi-powered sportsbooks (BetRivers, Unibet, Paf...) with best price per outcome (Apify Actor, API + MCP).
 - 💰 [1322](https://1322.io/docs) - Real-time posts from the accounts you choose on X (Twitter), Truth Social, Instagram, YouTube, TikTok, Binance Square, FOMO and 15+ news outlets, pushed as JSON over WebSocket with a separate feed and key for each source. Paid; a one-day evaluation is available on request, reviewed by the team, no card.
 - [FinHot](https://finhot.wangdada8208.xyz/en/agent) - Continuously polled bilingual (English/Chinese) global financial, macro, crypto, and tech news feed with a free no-key REST API ([OpenAPI 3.1](https://finhot.wangdada8208.xyz/openapi-v1.json)), ETag/delta-sync `/changes` polling, RSS feeds ([EN](https://finhot.wangdada8208.xyz/en/feed.xml)), and a remote read-only MCP server (7 tools at `/api/mcp`). Poll-based (no WebSocket or SSE push channel). Hosted closed-source backend; [docs & smoke tests](https://github.com/wangdada8208/finhot-mcp) are MIT-licensed.
