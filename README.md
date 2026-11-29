# Gibberish

Type English. Gibberish sends it through Google Translate into every supported language (except English) and back, then lists the distinct English results and which languages produced each.

It is one static file, `index.html`. Open it in a browser or host it anywhere (GitHub Pages works).

## Notes

- Uses Google's free, unofficial `translate.googleapis.com/translate_a/single?client=gtx` endpoint straight from the browser. No API key, no server. It can change or break without notice.
- One run is about 440 requests (2 per language). Requests run 4 at a time and retry with backoff on rate limits. Google may still throttle you after many runs; wait a bit if lots of languages fail.
- Results that match the input are hidden, and duplicates are merged. Both ignore case, punctuation and spacing.
- Newest results appear at the top. Switch to "Most different" to rank by character edit distance from the input. The first language that produced each one is shown beside it; click to see them all.
- Enter translates; Shift+Enter adds a new line.
