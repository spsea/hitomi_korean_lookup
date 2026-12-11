# Find a work's Korean edition on Hitomi

## What this skill is for

- Use this skill when the user gives a manga or doujinshi title (and usually an author or circle) and wants to know whether a Korean edition exists on Hitomi, and if so its detail-page URL. Typical inputs, often relayed from another chat in exactly this shape:

  - `제목: 『ぎゃるばす・あれるぎー！』, 작가: 玉ぼん`
  - `제목: 『彼女の妹が巨乳ミニスカJKで小悪魔系5』, 작가: アオヒモファミリア`
  - `제목: 제목 없음 (X 단편 - 輪堂千速 팬만화), 작가: RiRiRi` (no formal title; an X short)
  - A bare title with no author, or a Korean title such as `『드래곤과 사이좋아지는 만화』, 작가: Cafe92`

- This is a lookup-and-report task only. Read search-result cards; never open gallery or reader pages, never download pages, and never reproduce the work's content.

- The whole value is a terse, machine-checkable answer the user can paste elsewhere. Do not pad it with explanation, greetings, or persona, even if the surrounding conversation is chatty. If the user wants commentary, they will ask in a different chat.

## Output contract (default mode)

Follow this exactly unless the user explicitly changes it for the request:

- **Found:** one line containing only the confirmed detail URL, for example
  `https://hitomi.la/manga/yakkai-barai-한국어-3472247.html`
- **Several equally valid candidates** (same exact title and author: a decensored version plus a normal version, or duplicate uploads): one line per candidate, each prefixed with the artist name as Hitomi displays it, for example:

  ```
  Danimaru https://hitomi.la/doujinshi/danimaru-studio--danimaru---yotta-kouhai-ga-sunao-ni-naru-made-|-취한-후배가-솔직해지기까지-한국어-2482621.html
  Danimaru https://hitomi.la/doujinshi/yotta-kouhai-ga-sunao-ni-naru-made-|-취한-후배가-솔직해지기까지-한국어-2368969.html
  ```

- **Searched properly, no matching Korean edition:** the single word `null`
- **The search itself failed** (site blocked, challenge unresolved, page never loaded, browser task died): the single token `search_unavailable`. Never report a failed or incomplete search as `null`; "0 results" only counts when a loaded search page actually said so.
- **Several requests at once:** answer in request order, one result block per request. If they resolve out of order, hold the later result until the earlier one lands, or label them, so the user can pair answers to requests without guessing. Two `null` answers to two requests are two lines:

  ```
  null
  null
  ```

- Never return a search-page URL, a URL from another domain, or a URL you assembled from a title. Only return a detail href you actually saw on a result card, copied verbatim, including any `|` characters and Korean text in the path.

## What counts as a match

All of these must hold:

1. The card's display title corresponds to the requested title. The romanized form, the Korean display form, or the original Japanese form all count (e.g. `GalBus Allergy! | 갸루버스 알레르기!` for 『ぎゃるばす・あれるぎー！』). A subtitle given by the user must also correspond; a different subtitle or a different installment is not a match.
2. The card's language display is Korean (한국어).
3. The detail URL path, after decoding, ends in `-한국어-<digits>.html` or `-korean-<digits>.html`. A Chinese (`-中文-`), Japanese (`-日本語-`), or English edition of the exact same work is **not** a match; it is evidence the work exists but the answer is still `null` in Korean-only mode.
4. The artist or circle corresponds to the one given, allowing for the crediting differences in "Artist and circle crediting" below. A same-title work by a clearly different author is not a match.
5. Volume rules (see below) are satisfied.

## Search procedure

Use the live browser (`browser.browse`, `task_id: "new"`, `sites: ["hitomi.la"]`). Let Muse pick the browser unless the user named one. Local headless Chromium / Playwright often fails against Hitomi through a proxy (`ERR_TUNNEL_CONNECTION_FAILED`, CONNECT refused); the Muse default browser is the reliable route. Do not waste turns retrying a local script that cannot connect.

Every lookup runs **both** searches. A title search returning 0 is never sufficient evidence for `null` on its own — this is the single most important rule in this skill (see the correction examples at the end).

### 1. Title search

- URL shape: `https://hitomi.la/search.html?` followed by the URL-encoded query. **No `q=` prefix.** With `q=`, Hitomi treats it as part of the query text and returns 0 results for everything.
- Query: the title terms followed by `language:korean`, e.g. `カゾクの契り language:korean`, `Last Layout language:korean`, `드래곤과 사이좋아지는 만화 language:korean`.
- If the full title returns 0, retry with a shorter distinctive fragment before giving up: `夏の海にたまに来る language:korean` found a work whose full title search returned 0; `ぎゃるばす language:korean` and `カナちゃん返り討ち language:korean` are the same pattern. For a long title, a distinctive fragment such as `陰キャ女 language:korean` is also a valid probe.
- Censored characters in the title: try the title as given **and** the uncensored form. 『催●回覧板（アプリ）は巨乳（デカパイ）に』 was searched as given, as 『催眠回覧板…』, and as the fragment `回覧板 language:korean`. Likewise try both `セ○クス…` and the spelled-out form. A fragment hit still has to pass the full match test; the sole `回覧板` hit was a different work and correctly produced `null`.

### 2. Artist search (mandatory fallback)

- Query: `artist:<romanized_name> language:korean`, e.g. `artist:agachi language:korean`, `artist:torii_yoshitsuna language:korean`, `artist:michiking language:korean`.
- Check the **first page** of cards for a title corresponding to the requested work with an exact artist match. That counts as a match even when the title search found nothing, because Hitomi's title indexing misses works whose display title is romanized or Korean-only.
- Romanization is a guess until Hitomi confirms it. Try variants, and use a diagnostic search without the language filter to learn the real slug:
  - 坊橋夜泊 is indexed under the pinyin name `fangqiao_yepo`, not any Japanese reading; `Last Layout` existed only in Chinese, so the answer was `null`.
  - 漣和寂 is indexed as `sazanami_wasabi`, not `sazanami_wajaku`; even with the right slug, the Korean-filtered search was 0, so `null`.
  - さいあくデビル is `saiaku_devil` (46 results unfiltered); the exact requested work existed only in Japanese, so `null`.
  - 情緒 is `joucho`; 印度カリー is `indo_curry`; るち餡 is `ruutyan`, not `ruchi_an`.
  - A kanji name's reading must never be asserted from a guess. If no variant produces the artist and no title hit confirms the slug, the artist side is unresolved — say so internally and lean on the title/fragment searches; do not fabricate a slug.
- If the author is a circle or studio, also try `group:<name> language:korean`. `artist:diletta` returned 0 while `group:diletta language:korean` returned 52 Korean works (none was the requested title, so `null`). The same applies to names like STUDIOふあん and ぼにゅんぼにゅん天国, where both `artist:` and `group:` forms should be tried.
- First page only is the standard scope. If the artist has many Korean works (e.g. Michiking, 100 results over 4 pages) and the title is absent from page 1 while the title search is also 0, answer `null` under this scope rather than paging indefinitely, unless the user asks for a deeper sweep.

### 3. Confirm the page actually loaded

For each search, the browser task must report whether the page loaded (result count and cards, or an explicit "0 Results / No Results") versus an error, block, or challenge. Only a loaded page's count is evidence. If a search cannot be made to load after a genuine retry, the answer is `search_unavailable`, not `null`.

### 4. Collect card metadata only

From first-page cards, collect: display title, artist(s), group/circle if shown, language display, and the exact detail href verbatim. Do not open the detail, gallery, or reader page to "double-check" — the card is the evidence this workflow uses.


## Volume and installment rules

- **Requested title carries a volume number** (『クズ女を買う2』, 『彼女の妹が巨乳ミニスカJKで小悪魔系5』, 『隣の部屋の退廃◯リBBA2』, a title ending in `4`, `第4巻`, `Vol. 4`): deliver **only that volume**. Finding volume 1 of 『クズ女を買う』 does not answer a request for volume 2, and finding volumes 1–3 in other languages does not answer a request for volume 4 — that case is `null`.
- **Requested title has no volume number:** deliver the base work only. Numbered sequels found alongside it are excluded, even when they are by the same author in Korean. 『ノット・ボーイ・ミーツ・ガール』 returned the base volume while volumes 2 and 3 were left out; 『妹、めっちゃエロい。』 returned the base work, not its "Sonogo..." continuation; 『ラブじゃなければハメ放題…』 returned the base title, not volume 2.
- **Compilation editions are distinct works.** 『蝶子-総集編-』 is not answered by 『蝶子』 chapters II–V or by a plain 『蝶子』 upload, even by the same author in Korean. If no card is actually the compilation, the answer is `null`.
- When several volumes of the same series are the *only* hits and none is the requested one, that is `null`, not the nearest volume.

## Artist and circle crediting

Hitomi frequently credits a different name than the one the user gave. Judge by title exactness first:

- **Circle given, individual credited:** 『彼女の妹が巨乳ミニスカJKで小悪魔系5』 by circle アオヒモファミリア is credited to "Chilt", a member. Exact title + volume + Korean made it a match.
- **Author given, circle credited:** 『ぎゃるばす・あれるぎー！』 by 玉ぼん is credited to "Tamayura Banko"; the cover itself bore "Tamabon" and the title matched exactly, so it was a match. 『部族NTR…』 by 第壱ユタカ荘 is credited to "Chiku"; the full title matched exactly, so it was a match. 『イキ地獄リフレで目覚める元フィギュア選手女子大生』 by STUDIOふあん is credited to Kotoyoshi Yumisuke; exact title, so a match.
- **The reverse failure:** a candidate by an adjacent artist whose title does **not** correspond is not a match. 『真面目なキミにハマるカラダ‐梓の夜‐』 by リンゴヤ was initially answered with a different author's "…Karada 2" URL; the artist search for リンゴヤ returned 0 and no card carried the subtitle 梓の夜, so the corrected answer was `null`. Title mismatch defeats artist adjacency every time.
- **Artist shown as N/A** does not by itself disqualify an exact-title Korean card (the first lookup in this workflow, 『メイちゃんは、ビッチなギャル』, matched with artist N/A), but with no author given and a generic title, be stricter about title exactness.

## Duplicates and decensored versions

- A decensored version and a normal version of the same exact title/volume are **both** delivered, one line each, artist-prefixed. Done for 『家事代行の水谷さん』 (Mizore), 『きっと、人妻』 (Romupi), and 『ラブじゃなければハメ放題…』 (Migihaji).
- Duplicate uploads of the same work (same title/author, different gallery IDs and dates) are likewise all delivered, artist-prefixed: 『彼女の妹をセフレにした話』 by 谷口大介 had three Korean entries (one decensored, two standard), and 『酔った後輩が素直になるまで』 by だにまる had three (one with a group prefix, one clean, one with a romanization typo "Kouhau"). Do not silently pick a favorite when the user asked for the work, not for a recommendation.
- The exception is volume/sequel duplicates: those are different works, handled by the volume rules, not listed as candidates.
- A series with many Korean volumes and no volume specified in a way that makes every volume a candidate (e.g. 『生意気ギャルをサキュバスにしてお仕置きしたった件』 by タクロヲ) can legitimately return many lines — that case returned 12, each artist-prefixed with its volume distinguishable in the URL. Do not truncate a genuinely multi-candidate answer to one line.

## Title-less works and X shorts

- When the request itself says there is no formal title (an artist's X one-pager or short), search by artist (`artist:<slug> language:korean`) plus distinctive keyword searches (character name, e.g. `輪堂千速 language:korean`; theme words, e.g. `人妻 メスガキ language:korean`).
- A match needs a card whose title actually corresponds to the described short. Do not guess a URL from the artist alone, and do not promote a formally-titled work by the same artist into the answer just because it shares a theme word. A downer-wife X short by 情緒 stayed `null` even though the artist's Korean list contained a "Downer … Tsuma …" title, because nothing on the card identified it as that short.
- Artist searches returning 0 in Korean (mazetamax shorts, RiRiRi) are a clean `null`.

## Korean and other non-Japanese originals

- The same procedure works with a Korean title: search the Korean title and fragments with `language:korean`, plus `artist:<name> language:korean`. 『드래곤과 사이좋아지는 만화』 by Cafe92 returned 0 on title, fragment, and artist searches (a broad `드래곤 language:korean` probe returned 40 unrelated cards), so `null`. A work being Korean in origin does not mean Hitomi carries it.
- A Korean webtoon promo title that differs in wording from the Hitomi card title is not a match. 제 남자친구는 저를 막 대하지 않아요 stayed `null` even though the artist search surfaced a similarly-worded card; different title wording means a different (or at least unconfirmed) work.

## Batching, duplicates, and re-requests

- Requests often arrive two at a time, seconds apart. Start a separate browser task for each so they run in parallel, then deliver answers in request order.
- The same work may be re-requested minutes or weeks later. Re-check rather than answering from memory: the repeat requests for 『弱木さんのおしごと』 and 『すめるとりっぷ』 were re-searched and again returned `null` / `null`. A re-check also protects against a Korean edition appearing in the meantime.
- If a previous answer in the conversation was wrong, correct it plainly in the same format, stating the corrected result. Do not defend the earlier line.

## Browser task brief template

Delegate each lookup with a self-contained brief (the browser cannot see the conversation). This shape has worked reliably:

```
Search Hitomi for the Korean edition of one work using the default browser.

Title: <title>
Author: <author or circle>

Do BOTH searches (title search alone returning 0 is NOT enough — artist search fallback is required):
1. Title search: https://hitomi.la/search.html? + URL-encoded query of the title terms
   followed by "language:korean" (no q= prefix). If the full title gives 0, also try
   the shorter fragment "<fragment> language:korean".
2. Artist search: https://hitomi.la/search.html? + URL-encoded
   "artist:<romanized> language:korean" — try romanization variants of <author>
   if needed, and group:<name> if the author is a circle. Check FIRST PAGE cards
   for a title corresponding to <title> (romanized <romanization> or Korean
   display form) with artist_exact — that counts as a match.

For each search, confirm the page loaded (not error/block/challenge) and report
the result count. From first-page cards only, collect display title, artist(s),
language display, and the exact detail href verbatim.

A match requires: display title corresponds to the requested title, language
display Korean (한국어), URL path after decoding matches
-(한국어|korean)-<digits>.html, and the artist corresponds when shown.
<volume instruction: "Deliver only volume N" or "Prefer the exact base title;
numbered sequels are not matches">.

Return: search_loaded and results_count for BOTH searches, all matching
candidates with their exact full https://hitomi.la/ detail URLs, or no_match,
or search_failed. Do not open gallery/reader pages.
```

Adjudicate the returned report yourself against the match rules before answering; the browser's "match" label is a report, not the verdict. In particular, check the volume, the language segment of the URL, and whether a flagged artist discrepancy is the benign circle/member kind or a genuinely different author.

## Worked examples

- **Clean hit:** 『カゾクの契り』 / あがち — title search 1 result, artist search `artist:agachi` 11 results with the work first. Answer: the single Korean detail URL.
- **Artist-search-only hit (the correction that created the mandatory fallback):** 『キャンディ・ブルー』 / 森島コン, 『ヤバいシーシャ屋さん』 / 玉之けだま, and 『これは詐欺？おっぱいでかすぎ可愛すぎの女の子に迫られえっち』 / 無糖紅茶 were all first answered `null` from title search alone, then found by artist re-search (`artist:morishima_kon`, `artist:tamano_kedama`, `artist:mutou_koucha`). Sixteen other re-checked works stayed `null`, which is what a real `null` looks like: both searches done, nothing matching.
- **Shortened-title hit:** 『教え子オナホ～…～』 / なげんやんこつ was found via the fragment `教え子オナホ`; 『夏の海にたまに来る妙にエロい女たち』 / すけいち via `夏の海にたまに来る`. Long titles often need the fragment probe.
- **Exact volume only:** 『クズ女を買う2』 / ハレノチアメ — both volumes existed in Korean; only volume 2 was delivered.
- **Base only, sequels excluded:** 『妹、めっちゃエロい。』 / 日向あお助 — base work delivered, the "Sonogo..." continuation left out.
- **Other-language edition only:** 『Last Layout』 / 坊橋夜泊 (Chinese only), 『旦那(あなた)の出勤中に夫婦の寝室で浮気されるシチュ』 / さいあくデビル (Japanese only), 『弱木さんのおしごと』 / 鮫ヶ島めが (Chinese only). All `null`.
- **Wrong-author near miss:** 『真面目なキミにハマるカラダ‐梓の夜‐』 / リンゴヤ — corrected from a wrong URL to `null` (see crediting section).
- **No formal title:** mazetamax X shorts, RiRiRi's 輪堂千速 fan manga, 情緒's downer-wife short — all `null`, none guessed from the artist's list.
- **Voice work / non-manga:** a request that turns out to be an audio work still gets the same search; if nothing matches, `null`, without editorializing about the medium.

## Optional variant: Japanese fallback

Only when the user explicitly asks for it, a second mode exists: if no Korean edition is confirmed, search the Japanese scope (`language:japanese`) with the same title + artist procedure and report a confirmed Japanese edition labeled as such (e.g. `일본어판 <url>`), keeping Korean and Japanese results unmixed, at most a few links per work, preferring distinct volumes. In the default Korean-only mode above, never substitute a Japanese or Chinese edition silently — the answer is `null`.

## Boundaries

- Read-only: search pages and result cards only. No gallery/reader pages, no downloads, no account actions, no interacting with the site beyond searching.
- Never invent a URL, gallery ID, artist slug, or Korean title. Every returned URL must have been seen verbatim on a card in this lookup.
- Never convert a failed search into `null`, and never convert an other-language edition into a Korean answer.
- Keep the answer to the output contract. The reasoning, search counts, and near misses stay internal unless the user asks how the result was reached.
