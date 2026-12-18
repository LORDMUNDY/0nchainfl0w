```text
0n chain fl0w intelligence

real time monitoring service that tracks large holder and
institutional wallet activity across four blockchains,
classifies each movement and delivers alerts within seconds.

status: live, running continuously
language: javascript (node.js)
source: private
updated: december 2026

> what it does
  - streams activity from four chains at once and turns raw
    transfers into classified events
  - scores each wallet against proprietary registries with
    confidence rules
  - publishes a rolling flow feed that the desk's other
    services read as an input
  - delivers formatted alerts to telegram within seconds of a
    move

> engineering
  - streaming connections with automatic multi provider
    failover
  - restart safe state and a heartbeat watchdog that detects a
    stalled process
  - 8,740 lines of code and 12 test suites
  - runs as a supervised service with restricted permissions
    and no inbound ports

> stack
  - node.js
  - websockets
  - json rpc
  - telegram bot api
  - systemd / launchd

> preview
  node card.mjs

source code is proprietary · sevenoflondon.xyz
```

<p><a href="https://github.com/LORDMUNDY/0nchainfl0w"><img src="https://img.shields.io/badge/status-live-00e5ff?style=flat-square&labelColor=1c1c1c&color=00e5ff" alt="status: live"></a> <a href="https://github.com/LORDMUNDY/0nchainfl0w"><img src="https://img.shields.io/badge/language-javascript-00e5ff?style=flat-square&labelColor=1c1c1c&color=00e5ff&logo=javascript&logoColor=00e5ff" alt="language: javascript"></a> <a href="https://nodejs.org"><img src="https://img.shields.io/badge/runtime-node.js-00e5ff?style=flat-square&labelColor=1c1c1c&color=00e5ff&logo=nodedotjs&logoColor=00e5ff" alt="runtime: node.js"></a> <a href="https://github.com/LORDMUNDY/0nchainfl0w/blob/main/LICENSE.md"><img src="https://img.shields.io/badge/source-private-00e5ff?style=flat-square&labelColor=1c1c1c&color=00e5ff" alt="source: private"></a> <a href="https://sevenoflondon.xyz"><img src="https://img.shields.io/badge/site-sevenoflondon.xyz-00e5ff?style=flat-square&labelColor=1c1c1c&color=00e5ff" alt="site: sevenoflondon.xyz"></a></p>

<p><a href="https://github.com/LORDMUNDY"><img src="https://avatars.githubusercontent.com/u/370743645?v=4&s=40" width="20" height="20" alt="LORDMUNDY"></a><a href="https://github.com/LORDMUNDY"><img src="https://img.shields.io/badge/built%20by-LORDMUNDY-00e5ff?style=flat-square&labelColor=1c1c1c&color=00e5ff" height="20" alt="built by LORDMUNDY"></a></p>
