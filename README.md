I would stick to Absolute Gibberish generator, this gets ratelimited fast

# Gibberish

Type English. Gibberish sends it through Google Translate into every supported language (except English) and back, then lists the distinct English results and which languages produced each.

It is one static file, `index.html`. Open it in a browser or host it anywhere (GitHub Pages works).

## Notes

- Two free sources, called straight from the browser (no API key, no server):
  - Scratch's translate service (`translate-service.scratch.mit.edu`, what Scratch's Translate blocks use) for the languages it supports.
  - Google's unofficial `translate.googleapis.com/translate_a/single?client=gtx` endpoint for everything else, and as a fallback if Scratch fails.
  Either can change or break without notice. Each source has its own paced queue.
- One run is about 440 requests (2 per language). Each source sends them one at a time, about 3 a second, so a run takes 2–3 minutes. If Google rate limits (HTTP 429, which shows in the console as a CORS error), the whole queue pauses with backoff from 5 s up to 2 min. Results are cached for the session, so re-running the same text only retries what failed.
- Results that match the input are hidden, and duplicates are merged. Both ignore case, punctuation and spacing.
- Newest results appear at the top. Switch to "Most different" to rank by character edit distance from the input. The first language that produced each one is shown beside it; click to see them all.
- Enter translates; Shift+Enter adds a new line.
