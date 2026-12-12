# ApplicationProgrammingInterfaces

Small Python API demos: Art Institute of Chicago HeartHistory (CLI and Streamlit app), a NewsAPI headline feed, a QuoteAPI happiness-quote printer, and a book-recommendations CLI.

Status: learning project. Live app: [hearthistory.streamlit.app](https://hearthistory.streamlit.app).

## Projects

### HeartHistory (Art Institute of Chicago)

- `hearthistory.py` — CLI that searches AIC artworks by query (up to 100 results), picks one at random, prints its title, artist and date, and opens the image with Pillow's default viewer
- `hearthistory_streamlit.py` — Streamlit UI for the same search: enter a query, click "Get Random Artwork", and the title, artist, date and image are shown

```bash
pip install requests pillow streamlit
python hearthistory.py "monet"
streamlit run hearthistory_streamlit.py
```

Live app: [hearthistory.streamlit.app](https://hearthistory.streamlit.app) (Streamlit Community Cloud; if the app has been idle it may need to be woken up first, which takes a moment).

AIC public search does not require an API key.

### NewsAPI (`news_api.py`)

Terminal ticker that clears the screen and prints US top headlines plus Health, Science, and Technology categories, refreshing every 5 minutes.

```bash
pip install requests pytz
export NEWS_API_KEY=your_newsapi_key
python news_api.py
```

Requires `NEWS_API_KEY`.

### QuoteAPI (`quote_api.py`)

Fetches one happiness-category quote from API Ninjas at startup, then clears the screen and reprints that same quote every 10 minutes. It does not fetch a new quote on each refresh; restart the script to get a different quote.

```bash
pip install requests
export API_NINJAS_KEY=your_api_ninjas_key
python quote_api.py
```

Requires `API_NINJAS_KEY`.

### WhatShouldIReadNext (`whatshouldireadnext.py`)

CLI that searches Big Book API by title/author and prints similar books.

```bash
pip install requests
export BIGBOOK_API_KEY=your_bigbook_api_key
python whatshouldireadnext.py "Pride and Prejudice"
```

Requires `BIGBOOK_API_KEY`.

## Requirements

No `requirements.txt` is checked in. The scripts import these third-party packages (everything else is from the standard library):

- `requests`: all five scripts
- `pillow`: `hearthistory.py`, `hearthistory_streamlit.py`
- `streamlit`: `hearthistory_streamlit.py`
- `pytz`: `news_api.py`

To install everything at once in a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install requests pillow streamlit pytz
```

The `export` lines above are for bash/zsh. In Windows PowerShell set a variable with, for example, `$env:NEWS_API_KEY = "your_newsapi_key"`.

## Environment variables

`news_api.py`, `quote_api.py`, and `whatshouldireadnext.py` load API keys from the environment. Copy `.env.example` to `.env`, fill in your own keys, and export them before running a script. `.env` is gitignored. Each script exits with an error that names the missing variable and does not print key values.

- `NEWS_API_KEY`: `news_api.py` (NewsAPI)
- `API_NINJAS_KEY`: `quote_api.py` (API Ninjas)
- `BIGBOOK_API_KEY`: `whatshouldireadnext.py` (Big Book API)

HeartHistory uses the Art Institute of Chicago public API and does not need a key.

Keys that were previously committed in this repository should be rotated with each provider.

## Known issues

- `hearthistory_streamlit.py` calls `st.image(..., use_column_width=True)`. That argument is deprecated in newer Streamlit releases, so recent versions may show a deprecation warning.
- HeartHistory builds the image URL from the artwork's `image_id` without checking it. If the randomly chosen search result has no image, the download is expected to fail: the CLI prints "Failed to download the image." and the Streamlit app shows the same error; try again for another result.
- `news_api.py` and `quote_api.py` do not check the HTTP status of the API response. With an invalid key or an exhausted quota the API returns an error object and the script stops with a Python traceback (for example `KeyError`) instead of a readable message.
- `hearthistory.py`'s `AICApi` class takes an `api_key` argument that is never used; the Art Institute of Chicago API is called without a key.

## License

Released under the [MIT License](LICENSE).
