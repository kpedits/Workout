# Yt Browse

A mobile-friendly YouTube browser with upload-date and view-count filters, automatic loading while scrolling, a back-to-top button, and a draggable embedded mini-player. Search uses an Invidious-compatible instance and does not need an API key.

## Run it

Publish `index.html` and `custom-websites.txt` together with GitHub Pages or another HTTPS host. The app loads its saved searches automatically from the same folder. Browsers block loading the text file when `index.html` is opened directly from disk (`file://`).

Each preset in `custom-websites.txt` is a brace-delimited block with `query_name`, `query`, optional `start_date` and `end_date` in `DD-MM-YYYY` (set both to `today` for a rolling current-day filter), and optional `Min_views` and `Max_views`. Missing dates mean any time; missing view limits mean any views. Selecting a preset fills the controls, filters results inside the app, and scrolls to the first matching video.

Search results come from `https://yt.chocolatemoo53.com`; public search instances may change availability or browser access. YouTube may block embedded playback from a local `file://` page, so use HTTPS hosting or open the video directly on YouTube. Some videos also disallow embedding.
