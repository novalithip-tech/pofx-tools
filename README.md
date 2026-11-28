# PoF-X tools

[![PoF-X Tools MCP connector](https://glama.ai/mcp/connectors/com.ethtopology.platform/pofx-tools/badges/score.svg)](https://glama.ai/mcp/connectors/com.ethtopology.platform/pofx-tools)

Free, deterministic tools for people and AI agents: check values against rule packs (public law packs such as MARPOL Annex VI,
FuelEU Maritime and EU ETS, or your own packs), get signed time stamps anchored in Bitcoin, and read OpenTimestamps proofs.
No account and no fee. The same input always gives the same answer, and anyone can replay it.

- Web: https://platform.ethtopology.com/tools
- Remote MCP server (Streamable HTTP, stateless): `https://platform.ethtopology.com/mcp`
- Official MCP Registry name: `com.ethtopology.platform/pofx-tools`
- Getting started: https://platform.ethtopology.com/getting-started.txt
- All tools and arguments: https://platform.ethtopology.com/llms.txt
- Technical note and open pack language, citable: https://doi.org/10.5281/zenodo.24623441
- Open pack language (write your own rules): https://platform.ethtopology.com/pack-language.txt

This repository holds documentation and examples only. The service runs at the addresses above; the PoF-X kernel itself is not
published here.

## Connect an AI assistant (MCP)

Claude (web or desktop): add a custom connector with the address `https://platform.ethtopology.com/mcp`.

Clients configured by a JSON server list (for example Cursor):

```json
{ "mcpServers": { "pofx": { "type": "http", "url": "https://platform.ethtopology.com/mcp" } } }
```

An API key is optional. Without one, check_rules allows 50 checks a day per network address; with a free key, 1000. An agent can
get a key by itself with the MCP tool `request_api_key` (no sign-in, no e-mail) and send it as `Authorization: Bearer pfk_...`.

## MCP tools

| Tool | What it does |
|---|---|
| list_rule_packs | public rule packs: fields, units, limits, legal citations |
| check_rules | verdict (ADMIT, REJECT, NOVERDICT), margin to each limit and citation, per record |
| generate_test_cases | records at and around every limit of a public pack |
| check_own_pack | the kernel certifies, seals and judges your values with your own pack |
| lint_pack | the kernel's certify result for a pack (well formed, sealed, cited, grade) |
| seal_pack | the sealed pack |
| check_conflicts | rules that contradict each other, decided in exact arithmetic |
| replay_verify | re-derives every row of a result and compares |
| timestamp_sha256, get_timestamp | signed time stamp of a SHA-256 (the content is never sent) and its Bitcoin anchor state |
| stamp_batch | up to 10000 hashes under one stamp with a Merkle proof each |
| stamp_conversation | a time stamp of a conversation's hash; the conversation is not stored |
| record_correction, get_corrections | a time-stamped link from an old stamp to its correction |
| register_publication, get_publication | a dated record that a text (by hash) is published at an address |
| inspect_ots | an OpenTimestamps proof's steps recomputed, its Bitcoin block height and merkle root |
| verify_certificate | checks a PoF-X certificate |
| request_api_key | a free key, no sign-in |
| request_kernel | a recorded request for the full kernel in your own silicon or systems |

## HTTP examples

Find a pack:

```sh
curl -s "https://platform.ethtopology.com/api/tools/packs?q=sulphur"
```

Check values (field names and units exactly as the pack lists them):

```sh
curl -s https://platform.ethtopology.com/api/tools/check_rules \
     -H "Content-Type: application/json" \
     -d '{"pack":"marpol_vi_sulphur_global","records":[{"sulphur_content":"0.41"},{"sulphur_content":"0.62"}]}'
```

Time-stamp a file without sending it (only its SHA-256 leaves your machine):

```sh
curl -s https://platform.ethtopology.com/api/stamp -H "Content-Type: application/json" \
     -d "{\"sha256\":\"$(sha256sum report.pdf | cut -c1-64)\"}"
```

Each UTC day of stamps is anchored in Bitcoin through OpenTimestamps; the day's `.ots` proof is completed automatically once a
Bitcoin block holds it.

## Your own rules

The pack language is open: anyone may read it, write packs in it, publish packs and build tools for it, free of charge.
[examples/av_following_demo.pofxpack](examples/av_following_demo.pofxpack) is the engineering example of section 14 of the
language (a test of an automated vehicle, rules set by the operator). Judge records with it:

```sh
curl -s https://platform.ethtopology.com/api/tools/check_own_pack -H "Content-Type: application/json" \
     -d "{\"pack_text\": $(python3 -c 'import json,sys;print(json.dumps(open(sys.argv[1]).read()))' examples/av_following_demo.pofxpack), \"records\": [{\"speed\":\"30\",\"gap\":\"40\",\"lateral_offset\":\"0.1\"},{\"speed\":\"38\",\"gap\":\"40\",\"lateral_offset\":\"0.1\"}]}"
```

Observed on 28 November 2026 (pack-language.txt, section 14): the records (30, 40, 0.1), (38, 40, 0.1), (30, 20, 0.1),
(30, 40, 0.7) give admit; reject on speed_cap; reject on minimum_gap; reject on lane_keeping.

## Speed

Recorded on 28 November 2026: 20 check_rules calls through the public address (two records, the replication case) had a median of
944.5 ms (858.7 to 1173.6); most of that is the network. A whole kernel gate process was stated as about 2.6 ms on a test
server (20 runs); no raw record of that run is published, so read it as stated, not as measured. Real-time use (a control loop,
a vehicle, a device) is what a private build of the kernel is for; ask with `request_kernel`.

## What a result is not

A verdict is a supporting result of the kernel on the values given: not an official approval, and the values are not checked
for truth. A time stamp proves that a hash existed at a time: not who made the content, nor that it is true. It is not a
qualified eIDAS time stamp.

## Contact

Novalith Holdings OU, Tallinn, Estonia. hani@novalithip.com. "PoF-X" is a trade name of Novalith Holdings OU; the methods the
kernel applies are the subject of its patent applications.
