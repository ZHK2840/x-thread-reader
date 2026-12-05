# x-thread-reader

Read X (Twitter) posts the way they were meant to be read — the full author
thread, quoted posts and long-form note tweets — over plain HTTPS.

No API key. No login. No browser. One Python file, standard library only.

## Why

X's official API is paywalled, and most "reader" tools need a logged-in
browser session. This tool reconstructs a complete thread from public web
endpoints only, so it runs anywhere Python runs: a laptop, a server, a cron
job, or inside an AI agent's toolbox.

I use it daily to research posts for my AI-tools content workflow on X.

## Features

- **Whole thread tree** — walks up to the root post via reply links, then
  follows the author's self-reply chain down to the end.
- **Replies separated** — replies from other users are listed apart from the
  thread body, so the author's argument stays readable.
- **Quote chains** — quoted posts are followed recursively until no new
  quote appears.
- **Note tweets in full** — long-form posts are recovered in full text, with
  `t.co` links expanded.
- **Media download** — with `--media`, photo attachments are saved locally
  and their paths printed next to each post.
- **Zero dependencies** — Python 3 standard library only.

## Usage

```bash
python3 x_thread.py https://x.com/eris_create_lab/status/1985660000000000000
python3 x_thread.py https://x.com/user/status/1234567890 --media
python3 x_thread.py 1234567890 --json
python3 x_thread.py <url> --mode post   # single post only, no thread walk
```

Exit codes: `0` ok, `2` bad target, `3` start post unavailable,
`4` fetch failed.

## How it works

- Post bodies come from the public syndication endpoint
  (`cdn.syndication.twimg.com/tweet-result`), no auth required.
- X status pages (unauthenticated HTML) are used only as an ID index and as
  the source for note-tweet full text. Raw HTML never leaves the script.

## Credits

Ported from nyanshiba's OpenCode plugin `x-thread`
(harness-bonsai, `.config/opencode/plugins/x-thread/index.ts`, MIT) to a
standalone Python helper, with the `--media` download support added.

## License

MIT — see [LICENSE](LICENSE).
