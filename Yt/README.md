# Yt Browse

A mobile-friendly YouTube browser with upload-date, view-count, duration, channel, and Shorts filters, automatic loading while scrolling, a back-to-top button, and a draggable embedded mini-player. Shorts candidates use portrait cards and a full-screen vertical player with up/down navigation through loaded Shorts. Search uses an Invidious-compatible instance and does not need an API key.

## Run it

Publish `index.html` and `custom-websites.txt` together with GitHub Pages or another HTTPS host. The app loads its saved searches automatically from the same folder. Browsers block loading the text file when `index.html` is opened directly from disk (`file://`).

Each preset in `custom-websites.txt` is a brace-delimited block with `query_name`, `query`, optional `start_date` and `end_date` in `DD-MM-YYYY` or `DD-MM-YYYY HH:mm` (local time; set both to `today` for Today), optional `Min_views` and `Max_views`, optional `max_duration` (`Any`, `30S`, `1M`, `3M`, `5M`, `10M`, `1H`, `3H`, `4H`, `5H`, `10H`, or `Range`), optional `duration_min` / `duration_max` in `HH:MM:SS` format for a Range, optional `include_channels` / `exclude_channels`, and optional `include_shorts` (`true` by default). Duration choices are maximum lengths (for example, `3M` means up to 3 minutes). The default duration cap is 4 hours; a custom Range defaults to `00:00:00`–`04:00:00`. Date-only bounds cover the full day. Channel lists accept names, `@handles`, or channel IDs separated by commas or `|`; excluded channels take precedence. Missing dates mean any time and missing view limits mean any views. Preset links include these values in their URL and apply them when opened.

When Shorts are enabled, the app also requests results for the query plus `#shorts` and `shorts`, and merges those with regular results. The duration filter offers Any, 30 seconds, 1/3/5/10 minutes, 1/3/4/5/10 hours, and a custom `HH:MM:SS` range. The search source does not consistently identify actual YouTube Shorts, so the toggle uses explicit Shorts metadata when available and otherwise treats videos up to three minutes (or tagged `#shorts`) as Shorts. This remains an approximation, and the source may still omit some Shorts.

Quick date filters include 1/6/12 hours, 1/2/3/7 days, 1/6 months, and 1 year. Selecting Custom range pre-fills the range from two years ago through the current local date and time.

Search results come from `https://yt.chocolatemoo53.com`; public search instances may change availability or browser access. YouTube may block embedded playback from a local `file://` page, so use HTTPS hosting or open the video directly on YouTube. Some videos also disallow embedding.
