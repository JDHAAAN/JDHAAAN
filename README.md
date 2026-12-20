# Hi, I'm BIGHAN (JDHAAAN)

Independent web & edge systems developer based in Seoul, South Korea.
I build fast, privacy-first web utilities and structured data references on **Cloudflare Workers / Pages**, **Next.js / Vinext**, **D1 (SQLite)**, and **WebAssembly**.

---

## Live Web Projects

| Project | Description | Key Links |
| :--- | :--- | :--- |
| **[Find Game Codes](https://findgamecodes.com/)** | Publisher-verified mobile & PC game redeem codes with official source dates, region notes, and redemption guides (EN / KO). | [English Hub](https://findgamecodes.com/en/games) · [한국어 쿠폰](https://findgamecodes.com/ko/games) · [A–Z Directory](https://findgamecodes.com/en/games/directory) · [EN RSS](https://findgamecodes.com/en/feed.xml) · [KO RSS](https://findgamecodes.com/ko/feed.xml) |
| **[SaveLab](https://savelabs.app/)** | 100% browser-local, zero-upload game save file inspector and editor supporting JSON, XML, YAML, SQLite, RPG Maker MV/MZ, and compressed containers. | [한국어](https://savelabs.app/) · [English](https://savelabs.app/en) · [日本語](https://savelabs.app/ja) · [Game Save Guides](https://savelabs.app/games) · [Technical Guides](https://savelabs.app/guides) |
| **[CalcAppHub](https://calcapphub.com/)** | Korean financial & tax calculator suite (net salary, DSR, loan amortization, transfer/gift/acquisition tax) updated to 2026 Korean tax rules. | [연봉 실수령액 계산기](https://calcapphub.com/salary-calculator) · [대출·DSR 계산기](https://calcapphub.com/dsr-calculator) · [금융 워크북](https://calcapphub.com/blog) |
| **[BALLPICK](https://ball-pick.com/)** | Korean Lotto 6/45 complete historical draw archive (Round 1–Latest), regional 1st-prize store statistics, and probability verification guides. | [역대 당첨번호](https://ball-pick.com/history) · [전국 명당 순위](https://ball-pick.com/stores) · [확률 검증 블로그](https://ball-pick.com/blog) |

---

## Open Technical Reference Repositories

- **[savelab-format-specs](https://github.com/JDHAAAN/savelab-format-specs)** — Documentation of common PC & indie game save file formats, compression wrappers, checksums, and Steam Cloud conflict recovery workflows.
- **[findgamecodes-feeds](https://github.com/JDHAAAN/findgamecodes-feeds)** — Feed specifications (`RSS`, `Sitemap`, `llms.txt`) and evidence-based verification rules for Find Game Codes.
- **[ballpick-lotto-stats-notes](https://github.com/JDHAAAN/ballpick-lotto-stats-notes)** — Combinatorial probability notes and historical data verification methodology for Korean Lotto 6/45.

---

## Engineering Focus

- **Edge-First Architecture**: Cloudflare Workers, Pages, Edge `caches.default`, and D1 SQLite with sub-200ms cached TTFB.
- **Zero-Attack-Surface Design**: Edge default-deny query normalization, bounded API cache keys, strict CSP/security headers, and cache-poisoning isolation.
- **Client-Side Privacy**: Running heavy parsing (`sql.js` WebAssembly, `fflate`, `lz-string`, `@msgpack/msgpack`, `cbor-x`) entirely inside browser memory with zero server uploads.
- **Verifiable Data Publishing**: Source-backed dates, transparent official references, and deterministic regression tests across all live services.
