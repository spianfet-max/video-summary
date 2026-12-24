# video-summary

A quiet, minimalist daily market video for a private-bank team in Tokyo, made to watch before the Tokyo open.

Vertical (1080×1920, 30 fps), white, black and grey with one red accent. Each scene carries one idea. The Japanese edition is narrated, about three minutes long.

![format](https://img.shields.io/badge/format-1080×1920%20mp4-black) ![lang](https://img.shields.io/badge/language-日本語%20%7C%20English-black)

## Example

`Market recap 2026-12-23 Japanese.mp4`: the edition for the New York session of 23 December 2026 and the Tokyo session of the same day (narrated, 3:10).

## What each edition covers

| # | Scene | What it shows |
|---|-------|---------------|
| 1 | Risk | One word, risk-on, risk-off or neutral, and whether it continues, turns or starts something new against the past week |
| 2 | Prices | Last New York close across the main assets |
| 3 | What moved | The main story of the day and the markets that moved most against their normal range |
| 4 | Tokyo | Last Tokyo close: Nikkei 225, TOPIX, the top and bottom large caps |
| 5 | Rates and yen | US and Japanese 10-year yields, USD/JPY over 20 sessions |
| 6 | Trend | 3- and 6-month changes across equities, rates, FX, commodities and crypto |
| 7 | Chart | One asset worth watching: 200-day average, 12-month range, an earlier high or low |
| 8 | Results | Whether it is earnings season, recent reports and the next ones |
| 9 | Nikkei | Three headlines that matter to clients in Japan, rewritten in short form |
| 10 | Bloomberg | Five morning stories, rewritten (when the newsletter has arrived) |
| 11 | For clients | Three talking points and one risk |
| 12 | Calendar | Market-moving events for the next five days, in Tokyo time |
| 13 | Central banks | Countdown to the next BOJ, Fed, ECB, Bank of England and Bank of Canada meetings, with what the market prices |

## How it is made

1. **Data**: daily bars for about 40 markets and 50 large-cap stocks (US and Japan), plus government yields, from a market-data server built on OpenBB (Yahoo Finance as the source).
2. **Build**: a Python script computes every figure: changes, moves against normal volatility, the risk reading, trends, chart levels and meeting countdowns.
3. **Words**: short English and Japanese text for each scene, checked against published closes and dated sources. Central bank pricing is taken from BlueGamma and cross-checked.
4. **Voice**: Japanese narration with VOICEVOX (voice: 九州そら).
5. **Render**: a headless browser films the page scene by scene, and ffmpeg adds the narration.

## Principles

- Every number comes from the data or a dated source. Nothing is estimated.
- Causes are stated only when a source gives them.
- Headlines are rewritten in our own words, never copied.
- Politically neutral, with no forecasts and no product names.

## Disclaimer

For information only. This is not investment advice, a recommendation or an offer to buy or sell any security. Market data comes from free public sources and can be delayed or wrong.

## Credits

- 音声 VOICEVOX:九州そら. The voice licence requires this credit, and it also appears in the video's last scene.
- Font: IBM Plex Sans JP (SIL Open Font License)

---

### 日本語

東京市場が開く前に見る、静かでミニマルな毎日のマーケット動画です。プライベートバンクのチーム向けで、日本語版はナレーション付き、約3分です。リスク判定、NY・東京の終値、金利と円、3か月・6か月のトレンド、注目チャート、企業決算、日経の見出し、お客様向けのポイント、予定、G7中央銀行の次回会合までの日数と織り込みを、1場面1テーマで伝えます。

情報提供のみを目的としており、投資助言ではありません。
