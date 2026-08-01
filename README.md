# News Digest

A Python script that fetches the top 5 headlines from three RSS feeds and delivers them as a formatted email digest — plain text and HTML.

## Feeds

| Source | Feed |
|---|---|
| BBC News | `feeds.bbci.co.uk/news/rss.xml` |
| Reuters | `feeds.reuters.com/reuters/topNews` |
| Hacker News | `hnrss.org/frontpage` |

## Setup

**1. Install the dependency**

```bash
pip3 install feedparser
```

**2. Configure credentials**

Open `news_digest.py` and fill in the config block near the top:

```python
SMTP_USER     = "you@gmail.com"          # Gmail address to send from
SMTP_PASSWORD = "xxxx xxxx xxxx xxxx"    # Gmail App Password (not your login password)
EMAIL_TO      = "recipient@example.com"  # Where the digest is sent
```

> To generate a Gmail App Password: Google Account → Security → 2-Step Verification → App passwords.

**3. Run**

```bash
python3 news_digest.py
```

The script prints a plain-text preview, then prompts before sending.

## Customising

- **Change feeds** — edit the `FEEDS` list; any valid RSS/Atom URL works.
- **Change story count** — set `TOP_N` to any number.
- **Automate it** — add a cron job to run on a schedule:
  ```
  0 8 * * * /usr/bin/python3 /path/to/news_digest.py
  ```
  (You'll want to remove the `input()` prompt and call `send_email()` directly for unattended runs.)
