+++
title = "REST API"
short = "REST API"
weight = 1
date = "2026-10-08"
tags = ["api", "data"]
ShowToc = false
+++

Base URL: `https://connect.cyberbrawl.io`

All endpoints below are public, `GET`, and answer JSON. Amounts are strings (seven decimals), unless noted. Card ids are the library's (`card_02_00011`); the matching onchain asset code is `CARD` plus the five digits (`CARD00011`), issued by `GBAKUWF2HTJ325PH6VATZQ3UNTK2AGTATR43U52WQCYJ25JNSCF5OFUN`.

---

## Library
Get the list of all cards currently available in the game. Optional `lang` for localized names.

**URL**: `https://connect.cyberbrawl.io/library`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "card_01_00001": {
    "id": "card_01_00001",
    "type": 1,
    "name": "Overload I",
    "stats": [2, 0, 0, 0],
    "boost": 0,
    "desc": ""
  },
  "card_02_00012": {
    "id": "card_02_00012",
    "type": 2,
    "name": "Card Name",
    "stats": [0, 4, 0, 0],
    "boost": 0,
    "desc": "Card description"
  }
}
```

---

## Unlocks
Get the ranked ladder with the card unlocked at each step, and the exclusive cards that are never unlocked by rank. Optional `lang` for localized names.

**URL**: `https://connect.cyberbrawl.io/unlocks`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "ladder": [
    {
      "stars": 0,
      "rank": "Recruit",
      "card": {
        "id": "card_02_00030",
        "type": 4,
        "name": "Hellfire\nDroid",
        "stats": [0, 0, 0, 0],
        "boost": 0,
        "group": "droid",
        "passive": true,
        "desc": "Deal +1 Damage on your turn. Passive."
      }
    }
  ],
  "exclusive": [
    {
      "id": "card_02_00040",
      "type": 6,
      "name": "Blood\nPact",
      "stats": [0, 6, 0, 0],
      "boost": 0,
      "desc": ""
    }
  ]
}
```

---

## Arena
Get the current Arena set: its id and the cards it allows.

**URL**: `https://connect.cyberbrawl.io/arena`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example** (abridged):
```json
{
  "id": "arena-9bf4588c-754f",
  "playable": ["card_02_00001", "card_02_00002", "card_02_00003"]
}
```

---

## Player
Get player profile and stats. A Battle ID that was transferred answers with the account it became.

**URL**: `https://connect.cyberbrawl.io/player?id={playerId}`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "id": "kyungjin",
  "name": "Kyungjin",
  "back": 8,
  "stats": [125, 1323800, 64, 0, 29, 5428, 7869, 60],
  "badges": {
    "legend": true,
    "elite": false,
    "dev": true
  }
}
```

---

## Leaderboard
Get leaderboard rankings. Only the live boards are served: the current season (`season:{index}`), the season before it until the new one opens, today (`daily:{YYYY-MM-DD}`), and the final alpha standings (`alpha`).

**URL**: `https://connect.cyberbrawl.io/server/leaderboard?name={name}`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
[
  {
    "id": "ihgux3",
    "name": "Pipay",
    "back": 10,
    "stats": [125, 1246575, 59, 2, 56, 30685, 40002, 11520],
    "score": 4194
  }
]
```

---

## Server Stats
Get overall game statistics.

**URL**: `https://connect.cyberbrawl.io/server/stats`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "credit": {
    "supply": 299792458,
    "earned": 29445948.3511987,
    "minted": 13388604.451198699,
    "authorized": 1526
  },
  "players": {
    "total": 34313
  },
  "cards": {
    "earned": 2665306,
    "minted": 4940
  },
  "battles": {
    "total": 6011740
  }
}
```

---

## Meta
Get the ranked meta: a summary of the last 2,000 ranked battles, a live feed, archetypes with their share, win rate and trend, the matchup table, the cards table, the common decks, the ladder and the deck shapes. Large, refreshed every minute.

**URL**: `https://connect.cyberbrawl.io/server/meta`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example** (abridged):
```json
{
  "time": 1791431613764,
  "summary": { "total": 184866, "battles": 2000, "firstWinRate": 58.1, "turns": 9.7, "seconds": 75 },
  "feed": [
    { "t": 1791431609718, "turns": 9, "win": 0, "ranks": ["Veteran III", "Veteran III"], "archetypes": ["Hellfire Spec · Hellfire Mastery", "No Spec · Overload Mastery"] }
  ],
  "archetypes": [
    { "key": "card_02_00050|card_02_00019", "label": "Hellfire Spec · Hellfire Mastery", "games": 2005, "share": 50.1, "winRate": 53.8, "turns": 7.4, "trend": -10.3, "cards": ["card_02_00019", "card_02_00050"] }
  ],
  "matchups": { "keys": ["…"], "rows": [["…"]] },
  "cards": [], "decks": [], "ladder": [], "earnings": {}, "pool": {}
}
```

---

## Battle Replays
Get recent battle replay data: the last 100 battles, newest last. Replays expire a day after the battle; `expire` is the Unix time in milliseconds when a replay leaves the list. With `id={replayId}` the full replay (the battle and its turn states) is returned instead, as the game plays it back.

**URL**: `https://connect.cyberbrawl.io/battles/replay`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "result": [
    {
      "id": "p87ajw",
      "expire": 1791517633000,
      "turns": 10,
      "players": [
        {"name": "Jieun", "id": "jieun", "winner": true},
        {"name": "Kyungjin", "id": "kyungjin", "winner": false}
      ]
    }
  ]
}
```

---

## Solo Gauntlet
Get the latest boss fights: who fought and when (`time`, Unix time in milliseconds), newest first. The boss and the outcome are not given.

**URL**: `https://connect.cyberbrawl.io/battles/gauntlet`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "result": [
    { "id": "izcg8b", "name": "Josh", "time": 1798610163015 }
  ]
}
```

---

## Just Earned
Get the latest of what players earned, newest first, up to 50. `type` is `boss` (a boss defeated: `title` is the boss, `turns` the length of the fight, `first` a world first), `legend` (Legend reached), `achievement` (`title` and `desc` are the achievement's) or `worldboss` (a World Boss taken down: `top` is the three best brawlers with their best damage).

**URL**: `https://connect.cyberbrawl.io/battles/earned`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "result": [
    { "type": "boss", "id": "8xdr6y", "name": "Abdu", "title": "./daemon", "turns": 16, "first": false, "at": 1798607552047 },
    { "type": "legend", "id": "kjg26b", "name": "Voleur", "at": 1798560321574 },
    { "type": "achievement", "id": "light", "name": "い・ろ・は・す", "title": "Dark Matter", "desc": "Survive 8+ turns and defeat Singularity", "at": 1797855064470 },
    { "type": "worldboss", "title": "Bastion", "top": [ { "id": "641m9e", "name": "FATIH", "best": 550 } ], "at": 1797976805190 }
  ]
}
```

---

## Tournaments
Get the Battle Nexus: the live tournament and its brackets, rounds, matches with scores and the replay ids of their battles, and the registered players.

**URL**: `https://connect.cyberbrawl.io/battles/nexus`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example** (abridged):
```json
{
  "live": { "id": "legends-6", "title": "Legends VI", "subtitle": "Tournament", "state": "registering", "cover": "https://static.cyberbrawl.io/posters/legends6-tournament.png", "enabled": false, "time": 1797638400, "registrations": true },
  "brackets": [
    {
      "id": "trailblazer",
      "test": false,
      "status": "round-2",
      "hash": "6d1451adda4f44d3a1a27118388ea34db5c6c8316141378bd9467d4d64644c3e",
      "seed": 2274470799,
      "seeded": ["…"],
      "rounds": [
        { "id": "round-32", "matches": [ { "bestof": 9, "players": ["6pqirj", "eesphk"], "score": [5, 3], "battles": ["3c6lt3", "y9nrqr"] } ] }
      ],
      "players": [ { "id": "gonz0", "name": "gonz0", "back": 2, "stats": [120, 134300, 69, 4, 40, 1343, 2234, 13334] } ]
    }
  ]
}
```

### History
Every tournament of the Battle Nexus with its prizes and podium, and every competitor with their record: tournaments played (`events`), `titles`, `finals`, `thirds`, `semis` and matches won (`wins`). `players` is the number of players registered, `commitment` the hash of the bracket's seed, published before the draw.

**URL**: `https://connect.cyberbrawl.io/nexus/data`  
**Method**: `GET`  
**Auth required**: No

```json
{
  "list": [
    {
      "id": "trailblazer",
      "title": "Trailblazer",
      "subtitle": "Tournament",
      "state": "closed",
      "time": 1734429240,
      "cover": "https://static.cyberbrawl.io/posters/trailblazers-tournament.png",
      "photo": null,
      "video": "https://www.youtube.com/watch?v=BPIWHTJ0FjQ",
      "source": null,
      "players": 31,
      "prizes": [ { "place": "winner", "cards": [], "text": "225 USDC" } ],
      "notes": "",
      "test": false,
      "season": 6,
      "commitment": "6d1451adda4f44d3a1a27118388ea34db5c6c8316141378bd9467d4d64644c3e",
      "rounds": 5,
      "winner": { "id": "master", "name": "Marlo", "back": 15, "rank": "Legend", "stars": 0, "rating": 1978, "legend": true },
      "finalist": { "id": "energy", "name": "Tarakanalada", "back": 6, "rank": "Legend", "stars": 0, "rating": 1966, "legend": true },
      "third": { "id": "zkneug", "name": "Good2Go", "back": 20, "badge": 0, "rank": "Veteran III", "stars": 2, "rating": 1317, "legend": false }
    }
  ],
  "competitors": [
    { "id": "master", "name": "Marlo", "back": 15, "rank": "Legend", "stars": 0, "rating": 1978, "legend": true, "events": 5, "titles": 3, "finals": 3, "thirds": 0, "semis": 0, "wins": 11 }
  ]
}
```

### One tournament
A tournament with its bracket: the seed and salt behind the draw, the roster, the players, every round and match with scores and replay ids, and the podium.

**URL**: `https://connect.cyberbrawl.io/nexus/data/{tournamentId}`  
**Method**: `GET`  
**Auth required**: No

```json
{
  "id": "trailblazer",
  "title": "Trailblazer",
  "state": "closed",
  "time": 1734429240,
  "prizes": [ { "place": "winner", "cards": [], "text": "225 USDC" } ],
  "season": 6,
  "commitment": "6d1451adda4f44d3a1a27118388ea34db5c6c8316141378bd9467d4d64644c3e",
  "bracket": {
    "status": "round-2",
    "hash": "6d1451adda4f44d3a1a27118388ea34db5c6c8316141378bd9467d4d64644c3e",
    "seed": 2274470799,
    "salt": "b3d10071-a0f1-e368-abc0-74db4a61b028",
    "roster": ["gonz0", "…"],
    "players": [ { "id": "gonz0", "name": "gonz0", "back": 2, "rank": "Legend", "stars": 0, "rating": 1762, "legend": true } ],
    "rounds": [
      { "id": "round-32", "current": false, "matches": [ { "players": ["6pqirj", "eesphk"], "score": [5, 3], "bestof": 9, "battles": ["3c6lt3", "y9nrqr"] } ] }
    ]
  },
  "podium": { "winner": "master", "finalist": "energy", "third": "zkneug" }
}
```

---

## Hall of Legends
Get the Hall of Legends, built from the boards the game inscribes on Stellar every day (`contract`, days as `YYYYMMDD`). `throne` is the first Legend, with the days held in a row (`reign`), the days spent first (`crowns`) and the rating ahead of second place (`lead`). `board` is the top 100 as it stands: `move` is the places gained since the day before, `next` the rating to the place above, `best` the highest place reached. Then the new Legends (`fresh`), the climbers of the day and the week, the records, the Daily Top's champions of the last 14 days, the top 10's places over 30 days (`chart`), the transaction of every day (`proofs`), and the names and card backs of the players listed (`players`).

**URL**: `https://connect.cyberbrawl.io/nexus/data/legends`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example** (abridged):
```json
{
  "id": "legends",
  "contract": "CCAAPCGWDKS3STD37OPEN42BG7EV2E7KPWMCZZIZDIJ4CO2TP3H22H2H",
  "since": 20261119,
  "last": 20261229,
  "days": 41,
  "throne": { "id": "master", "rating": 1978, "reign": 2, "crowns": 18, "lead": 12 },
  "board": [
    { "rank": 2, "id": "energy", "rating": 1966, "move": 0, "next": 12, "crowns": 4, "best": 1 }
  ],
  "legends": 100,
  "fresh": [ { "id": "kjg26b", "to": 67 } ],
  "climbers": { "day": [ { "id": "gftwla", "from": 82, "to": 39 } ], "week": [ { "id": "hwamni", "from": 90, "to": 35 } ] },
  "records": {
    "crowns": [ { "id": "master", "value": 18 } ],
    "tens": [ { "id": "light", "value": 41 } ],
    "peak": [ { "id": "energy", "value": 2000, "day": 20261216 } ],
    "kings": [ { "id": "baker", "value": 12 } ],
    "streaks": [ { "id": "baker", "value": 29, "day": 20261209 } ]
  },
  "champions": [ { "day": 20261229, "id": "baker", "streak": 15 } ],
  "chart": { "days": [20261130, 20261201], "series": [ { "id": "master", "ranks": [2, 1] } ] },
  "proofs": [ { "day": 20261229, "hash": "bd5412d8064c5f18e3440053a1d060d28ac3a603c2dec9b1675d8f464d96635a" } ],
  "players": { "master": { "name": "Marlo", "back": 15 } }
}
```

---

## Market Prices
Get the market quotes of every game asset in every supported currency, as found on the Stellar DEX by path. `ask` is the best price to buy one unit now, `bid` the best price to sell one now, each with the path of hops the trade goes through (empty for a direct order). `prices` is empty when no path exists. With `extended=1` every card of the game is listed, with `prices: null` for those never offered. Currencies: `XLM` (`native`), `USDC`, `CREDIT`, `KALE`.

**URL**: `https://connect.cyberbrawl.io/listings/prices?extended=1`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
[
  {
    "asset": { "code": "CARD00011", "issuer": "GBAKUWF2HTJ325PH6VATZQ3UNTK2AGTATR43U52WQCYJ25JNSCF5OFUN", "meta": { "id": "card_02_00011", "type": 4, "name": "Tactical\nHeal", "stats": [2, 2, 0, 0], "boost": 0, "desc": "" } },
    "market": { "code": "XLM", "issuer": "native" },
    "prices": {
      "ask": { "price": "25.0000000", "path": [] }
    },
    "updated": "2026-10-08T03:52:37.435Z"
  }
]
```

### One asset
The quotes of one asset in every currency, refreshed on demand.

**URL**: `https://connect.cyberbrawl.io/listings/price?code={code}&issuer={issuer}`  
**Method**: `GET`  
**Auth required**: No

```json
{
  "asset": { "code": "CARD00011", "issuer": "GBAKUWF2HTJ325PH6VATZQ3UNTK2AGTATR43U52WQCYJ25JNSCF5OFUN" },
  "prices": [
    { "market": { "code": "XLM", "issuer": "native" }, "prices": { "ask": { "price": "25.0000000", "path": [] } }, "updated": "2026-10-08T03:52:37.435Z" },
    { "market": { "code": "CREDIT", "issuer": "GBAKUWF2HTJ325PH6VATZQ3UNTK2AGTATR43U52WQCYJ25JNSCF5OFUN" }, "prices": { "ask": { "price": "158573.2657562", "path": [ { "asset_type": "credit_alphanum12", "asset_code": "LIBRE", "asset_issuer": "GAYCC…" }, { "asset_type": "native" } ] } }, "updated": "2026-10-08T03:53:46.955Z" }
  ]
}
```

---

## In-game Market
Every collectible card with its best ask and bid on the in-game market, where cards trade for CREDIT between accounts and the game server settles the trade. `asks` and `bids` are the number of open orders on the card, `last` the last sale. `fee` is the share of a sale taken by the game.

**URL**: `https://connect.cyberbrawl.io/market/book`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "fee": 0.05,
  "rows": [
    {
      "card": "card_02_00042",
      "ask": 120,
      "bid": 95.5,
      "asks": 2,
      "bids": 1,
      "updated": 1791985731355,
      "last": { "price": 110, "at": 1791900000000 }
    }
  ]
}
```

---

## Sui Market
Every card listed for sale on Sui, cheapest first, from the game's index of Kiosk listings. `price` is in MIST (1 SUI = 1,000,000,000 MIST). `royalty` is what the transfer policy takes on a sale, in basis points, with a minimum in MIST.

**URL**: `https://connect.cyberbrawl.io/sui/market`
**Method**: `GET`
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "network": "mainnet",
  "listings": [
    { "item": "0xdd95…ed19", "kiosk": "0x8241…32e6", "card": "card_02_00031", "code": "CARD00031", "name": "Primal\nOverload", "type": 6, "price": "50000000000", "seller": "0xca54…732e", "at": 1791785882342 }
  ],
  "royalty": { "bps": 500, "min": "0" }
}
```

---

## Sui Cards
The cards a Sui address holds, in its wallet and in the kiosks it owns.

**URL**: `https://connect.cyberbrawl.io/sui/cards?address={address}`
**Method**: `GET`
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "network": "mainnet",
  "cards": [
    { "id": "card_02_00031", "object": "0xdd95…ed19", "kiosk": "0x8241…32e6", "cap": "0xde78…9b7e", "listed": true, "exclusive": false },
    { "id": "card_02_00072", "object": "0xb4a6…2416" }
  ],
  "kiosks": [
    { "kiosk": "0x8241…32e6", "profits": "0" }
  ]
}
```

---

## Forge Price
Get what the ION Forge charges today and the rules the contract applies. `base` is CREDIT per ION stroop in basis points (the contract's unit), `ion` the same as CREDIT per ION; `premium` is the 24-entry table of the power premium in basis points, `duration` the seconds of a forge at power 1; `fee` is the in-game service fee. `contract` is the Forge contract on Stellar mainnet; its source and the cost formulas are at https://github.com/litemint/cyberbrawl-contracts.

**URL**: `https://connect.cyberbrawl.io/forge/price`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "contract": "CDJZCLXBQ6QRRQIPOV73HXOL5HWZBDUWHRESMD23PORSFAGZD3ELZQMH",
  "base": 242547,
  "ion": 24.254684684684683,
  "premium": [10000, 12708, 14620, 16148, 17443, 18578, 19595, 20520, 21373, 22166, 22908, 23608, 24270, 24900, 25501, 26076, 26629, 27160, 27673, 28168, 28647, 29111, 29562, 30000],
  "duration": 172800,
  "fee": { "fixed": 50, "percent": 2.5 }
}
```

---

## Beam
Get every card that can be etched on Stellar, with its price. `price` is the ION burned, `fee` the in-game service fee in CREDIT (worked out from the top-level `fee`), `tier` is 0 for a Common card and 1 for Epic and Legendary. `contract` is the Beam contract on Stellar mainnet.

**URL**: `https://connect.cyberbrawl.io/beam/cards`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "contract": "CDQNFEV6NNDEF2PEDI3MBBKZ4G6XBXNZTRB55KUZUDYLA42PI4ZK2XJS",
  "fee": { "fixed": 50, "percent": 2.5 },
  "cards": [
    { "id": "card_02_00044", "price": 300, "fee": 292.96, "tier": 0 },
    { "id": "card_02_00046", "price": 900, "fee": 778.86, "tier": 1 }
  ]
}
```

### Quote
The signed quote of a card for the address that receives it, for whoever etches from their own wallet (see [Etch a card yourself](/posts/etch-a-card-yourself/)). `receiver` is a Stellar account or contract address. The quote is good for 30 minutes (`expires` is a Unix time); `attestation` is what the contract checks, in hex.

**URL**: `https://connect.cyberbrawl.io/beam/quote?card={cardId}&receiver={address}`  
**Method**: `GET`  
**Auth required**: No

```json
{
  "contract": "CDQNFEV6NNDEF2PEDI3MBBKZ4G6XBXNZTRB55KUZUDYLA42PI4ZK2XJS",
  "card": "card_02_00046",
  "receiver": "GYOU…",
  "price": 900,
  "tier": 1,
  "expires": 1793074144,
  "attestation": "434248595a43…"
}
```

---

## Engram Key
Get the public key the game signs Engrams with, for a contract or a verifier.

**URL**: `https://connect.cyberbrawl.io/engram/key`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "version": 1,
  "curve": "babyjubjub",
  "Ax": "12963703689377830227771752044491732069369384291815960994246632693176477206579",
  "Ay": "1633245940114796114154380545571414945032886265460860179216552649565160133231"
}
```

---

## Armory

Get a player's standing, badges and collection.

**URL**: `https://connect.cyberbrawl.io/armory/data/{playerId}`  
**Method**: `GET`  
**Auth required**: No

```json
{
  "id": "kyungjin",
  "name": "Kyungjin",
  "back": 6,
  "badge": 3,
  "badges": [ { "id": 0, "name": "Trailblazer", "earned": true } ],
  "stars": 120,
  "rank": "Legend",
  "high": "Legend",
  "legend": 4,
  "rating": 1815,
  "season": 1,
  "streak": 1,
  "bestStreak": 12,
  "wins": 5428,
  "xp": 1323800,
  "achievementPoints": 60,
  "owned": ["card_02_00011"],
  "unlocks": { "ladder": [], "exclusive": [] },
  "ladder": { "starsPerRank": 5, "legend": 120, "fullLegend": 125 }
}
```

### Search
Players by name, Battle ID or wallet, up to ten, with their standing.

**URL**: `https://connect.cyberbrawl.io/armory/search?q={text}`  
**Method**: `GET`  
**Auth required**: No

```json
[
  { "id": "kyungjin", "name": "Kyungjin", "back": 6, "badge": 3, "rank": "Legend", "stars": 0, "legend": true }
]
```

### Legends
The season's top Legends, ten at most. Optional `count` for fewer.

**URL**: `https://connect.cyberbrawl.io/armory/legends`  
**Method**: `GET`  
**Auth required**: No

```json
[
  { "id": "master", "name": "Marlo", "back": 15, "stars": 0, "rank": "Legend", "rating": 1978, "legend": true, "position": 1 }
]
```

### Front page
The Armory's front page: the season, its top Legends, the number of players, and the players who brawled last, each with their latest battle. With `me={playerId}`, `recent` is that player's latest opponents instead and `mode` is `opponents`.

**URL**: `https://connect.cyberbrawl.io/armory/data`  
**Method**: `GET`  
**Auth required**: No

```json
{
  "app": false,
  "me": null,
  "season": 7,
  "legends": [
    { "id": "master", "name": "Marlo", "back": 15, "stars": 0, "rank": "Legend", "rating": 1978, "legend": true, "position": 1 }
  ],
  "recent": [
    { "id": "e0khcf", "name": "Conquête", "back": 3, "badge": 5, "stars": 0, "rank": "Legend", "rating": 1641, "legend": true, "battle": { "id": "rdaxlz", "turns": 9, "won": true, "opponent": { "id": "0pin94", "name": "Sokemo" }, "when": "1 min ago" } }
  ],
  "mode": "players",
  "players": 34339
}
```

---

## Events
The current in-game events, as the game's journal shows them. `worldboss` is the id of the World Boss up now, `null` when there is none. Optional `lang` for localized texts.

**URL**: `https://connect.cyberbrawl.io/events`  
**Method**: `GET`  
**Auth required**: No

```json
{
  "id": "7c2e91a4-b3f5",
  "list": [
    { "id": "e5d0a7c2-41f8", "cover": "/assets/aae6cb-poster_0003.png", "title": "Hero Protocol", "titleColor": "#8470ec", "desc": "One Hero at your side, one power per battle.", "sequence": "iris" }
  ],
  "worldboss": "worldboss00004"
}
```

---

## Bosses
Get the Solo bosses: name, subtitle, lore, the boss's own cards (`bossDeck`), and the record. `kills` and `wipes` are the fights won and lost by players, `best` the fastest kill, `board` the fastest kills (fewest `turns` first; `kills` is that player's count). A boss announced but not open yet has `teaser: true` and no lore or record. Optional `lang` for localized texts.

**URL**: `https://connect.cyberbrawl.io/bosses`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example** (abridged):
```json
[
  {
    "id": "boss00001",
    "boss": "boss00001",
    "name": "The Ironclad",
    "subtitle": "The Unbroken",
    "expansion": "origins",
    "lore": "A relic of the old industrial age, reforged with modern technology. The Ironclad guards the Refinery's deepest chambers, allowing only the worthy to pass.",
    "bossDeck": [
      { "id": "card_02_00012", "type": 4, "name": "Armor\nStrike", "stats": [0, 0, 0, 0], "boost": 0, "desc": "Deal Damage equal to your Armor X2." }
    ],
    "kills": 179,
    "wipes": 10717,
    "best": { "id": "energy", "name": "Tarakanalada", "back": 6, "kills": 6, "turns": 4, "at": 1792677684769 },
    "board": [
      { "id": "energy", "name": "Tarakanalada", "back": 6, "kills": 6, "turns": 4, "at": 1792677684769 }
    ]
  },
  { "id": "boss00008", "boss": "boss00008", "name": "Rupture", "subtitle": "The Bloodhound", "expansion": "vital", "teaser": true }
]
```

---

## World Boss
Get the World Boss: its shared Health (`hp` of `maxHp`), the bounty in CREDIT (`pot`) and the number of places it pays (`top`), the players who fought it (`brawlers`) and the fights it won (`deaths`), and the board, best damage first (`best` is a player's best fight, `tries` their fights). `end` is set once it has fallen. With `id={playerId}`, `me` is that player's row with their `rank`. Optional `lang` for localized texts.

**URL**: `https://connect.cyberbrawl.io/worldboss`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example** (abridged):
```json
{
  "boss": "boss00010",
  "id": "worldboss00004",
  "name": "Bastion",
  "subtitle": "World Boss",
  "scene": "refinery",
  "icon": "https://static.cyberbrawl.io/bosses/boss00010-icon.png",
  "banner": "https://static.cyberbrawl.io/bosses/boss00010-banner.png",
  "lore": "The Core is once again the object of the Council's ambitions. Behind BASTION lies the Refinery's last secret. Lay siege together.",
  "bossDeck": [
    { "id": "card_08_00019", "type": 5, "name": "Iron Rain", "stats": [0, 3, 0, 0], "boost": 0, "pierce": true, "desc": "Piercing. All Iron Rain get +1 Damage." }
  ],
  "hp": 0,
  "maxHp": 1000000,
  "pot": 50000,
  "top": 100,
  "brawlers": 788,
  "deaths": 17113,
  "board": [
    { "id": "641m9e", "name": "FATIH", "back": 10, "best": 550, "tries": 343, "multiplier": 100 }
  ],
  "me": { "id": "master", "name": "Marlo", "back": 15, "best": 466, "tries": 23, "multiplier": 100, "rank": 4 }
}
```

---

## Achievements
The list of achievements and their points. Optional `lang` for localized texts.

**URL**: `https://connect.cyberbrawl.io/achievements`  
**Method**: `GET`  
**Auth required**: No

---

## Badges
Get the list of available player badges. Optional `lang` for localized names.

**URL**: `https://connect.cyberbrawl.io/badges`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
[
  {"id": 0, "name": "Trailblazer", "property": "trailblazer"},
  {"id": 1, "name": "Champion", "property": "elite"},
  {"id": 2, "name": "Legend", "property": "legend"}
]
```

---

## Heroes
Get the list of available heroes. Optional `lang` for localized texts.

**URL**: `https://connect.cyberbrawl.io/heroes`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
[
  { "id": 1, "key": "hero00001", "name": "Kismet", "title": "The Dealer", "power": "Mulligan", "tier": 4, "price": 100, "desc": "Discard a random card and draw next. Once per battle." },
  { "id": 3, "key": "hero00003", "unlock": { "quest": "r1:overclock" }, "hint": "Complete the Overclock Heat quest.", "name": "Ohm", "title": "The Technician", "power": "Failsafe", "tier": 5, "price": 200, "desc": "All cards in your hand get +50% Overclock stability this turn. Once per battle." }
]
```

---

## Card Backs
Get the list of available card backs. Optional `lang` for localized texts.

**URL**: `https://connect.cyberbrawl.io/cardbacks`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
[
  {"id": 0, "name": "Cyber Brawl", "desc": "Cyber Brawl Logo"},
  {"id": 1, "name": "Red Dragon", "desc": "By Prasong Tadoungsorn"},
  {"id": 5, "name": "Insignia", "desc": "Show off your rank!"}
]
```

---

## Quests
Get the titles and descriptions of the quests. Optional `lang` for localized texts.

**URL**: `https://connect.cyberbrawl.io/quests`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
[
  { "id": "r1:overclock", "title": "Overclock Heat", "desc": "Win 10 battles while Overclock is active" },
  { "id": "r1:flawless", "title": "Flawless", "desc": "Win 3 battles at full Health" }
]
```

---

## Lab
Get the Lab: the cards designed by players, each with its `status` (`blueprint`, `prototype` or `production`) and the `history` of its statuses, the player behind it, and the card it became (`card`). `cards` holds the prototypes playable in the Lab, by id; `badge` is the badge a designer earns.

**URL**: `https://connect.cyberbrawl.io/lab`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example** (abridged):
```json
{
  "entries": [
    {
      "id": "402c3439-eedc-4616-9030-aad2f1288508",
      "created": 1791744737757,
      "updated": 1797100928548,
      "history": [ { "status": "blueprint", "at": 1791744737757 }, { "status": "production", "at": 1797100928548 } ],
      "name": "Remote Leech",
      "text": "Drain 15 Energy. Restore Health equal to Energy stolen.",
      "player": "hwamni",
      "discord": "…",
      "note": "",
      "status": "production",
      "card": "card_02_00088"
    }
  ],
  "cards": {
    "card_09_00002": { "id": "card_09_00002", "type": 7, "name": "Overkill", "stats": [0, 0, 0, 0], "boost": 0, "desc": "Double the damage of all cards in your hand." }
  },
  "badge": "cardsmith"
}
```

---

## Community
Get community content and featured videos.

**URL**: `https://connect.cyberbrawl.io/server/community`  
**Method**: `GET`  
**Auth required**: No

### Success Response
**Code**: `200 OK`

**Content example**:
```json
{
  "links": [
    {
      "id": "link-eb34e83d-wow1-0",
      "author": "Fred Kyung-jin Rezeau",
      "desc": "CyberBrawl Dev",
      "link": "https://www.youtube.com/watch?v=xLkj-wEfvsg",
      "image": "https://img.youtube.com/vi/xLkj-wEfvsg/hqdefault.jpg"
    }
  ]
}
```
