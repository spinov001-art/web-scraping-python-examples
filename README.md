# Web Scraping Python Examples — 30+ Ready-to-Run Scripts

Copy-paste Python scripts for scraping popular websites. **No API keys needed** for most examples.

## Quick Start

```bash
pip install requests beautifulsoup4 lxml
```

## Examples by Category

### Social Media

#### Reddit (No API Key)
```python
import requests

url = "https://www.reddit.com/r/programming/top.json?limit=25&t=week"
headers = {"User-Agent": "ScrapingExamples/1.0"}
data = requests.get(url, headers=headers).json()

for post in data["data"]["children"]:
    p = post["data"]
    print(f"{p['score']:>5} | {p['title'][:60]}")
```

#### Hacker News (No API Key)
```python
import requests

# Get top 30 stories
top_ids = requests.get("https://hacker-news.firebaseio.com/v0/topstories.json").json()[:30]

for story_id in top_ids[:10]:
    story = requests.get(f"https://hacker-news.firebaseio.com/v0/item/{story_id}.json").json()
    print(f"{story.get('score', 0):>4} | {story.get('title', '')[:60]}")
```

#### Bluesky (No API Key)
```python
import requests

url = "https://public.api.bsky.app/xrpc/app.bsky.feed.searchPosts"
params = {"q": "python web scraping", "limit": 10}
posts = requests.get(url, params=params).json()

for post in posts.get("posts", []):
    print(f"@{post['author']['handle']}: {post['record']['text'][:80]}")
```

### Package Registries

#### npm Package Info
```python
import requests

package = "express"
data = requests.get(f"https://registry.npmjs.org/{package}").json()
latest = data["dist-tags"]["latest"]
print(f"{package} v{latest} | {data.get('description', '')[:60]}")
```

#### PyPI Package Info
```python
import requests

package = "requests"
data = requests.get(f"https://pypi.org/pypi/{package}/json").json()
info = data["info"]
print(f"{info['name']} v{info['version']} | Downloads: check pypistats.org")
```

### Research & Academic

#### arXiv Papers (No API Key)
```python
import requests
import xml.etree.ElementTree as ET

query = "machine+learning"
url = f"http://export.arxiv.org/api/query?search_query=all:{query}&max_results=5"
response = requests.get(url)
root = ET.fromstring(response.text)
ns = {"atom": "http://www.w3.org/2005/Atom"}

for entry in root.findall("atom:entry", ns):
    title = entry.find("atom:title", ns).text.strip().replace("\n", " ")
    print(f"  {title[:70]}")
```

#### Semantic Scholar (No API Key)
```python
import requests

query = "transformer architecture"
url = f"https://api.semanticscholar.org/graph/v1/paper/search?query={query}&limit=5"
papers = requests.get(url).json().get("data", [])

for p in papers:
    print(f"  {p['title'][:70]}")
```

### Security

#### SSL Certificates (crt.sh)
```python
import requests

domain = "example.com"
certs = requests.get(f"https://crt.sh/?q={domain}&output=json").json()
print(f"Found {len(certs)} certificates for {domain}")
for c in certs[:5]:
    print(f"  {c['common_name']} | Issuer: {c['issuer_name'][:40]}")
```

#### IP Geolocation
```python
import requests

ip = "8.8.8.8"
data = requests.get(f"http://ip-api.com/json/{ip}").json()
print(f"{ip}: {data['country']}, {data['city']} | ISP: {data['isp']}")
```

### General Data

#### Wikipedia Summary
```python
import requests

title = "Web_scraping"
url = f"https://en.wikipedia.org/api/rest_v1/page/summary/{title}"
data = requests.get(url).json()
print(f"{data['title']}: {data['extract'][:200]}")
```

#### Exchange Rates
```python
import requests

base = "USD"
data = requests.get(f"https://open.er-api.com/v6/latest/{base}").json()
for curr in ["EUR", "GBP", "JPY", "RUB"]:
    print(f"1 {base} = {data['rates'][curr]} {curr}")
```

## Production-Ready Scrapers

Need something more robust? Check out my pre-built scrapers:

- [77 Apify Scrapers](https://apify.com/knotless_cadence) — Production-ready, handles proxies, rate limits, and retries
- [Reddit Scraper Pro](https://apify.com/knotless_cadence/reddit-scraper-pro) — Full Reddit extraction
- [Social Media Data Extractor](https://github.com/spinov001-art/social-media-data-extractor) — Multi-platform tool

## More Resources

- [Awesome Free APIs](https://github.com/spinov001-art/awesome-free-apis-2026) — 500+ free APIs
- [Hidden JSON APIs](https://github.com/spinov001-art/hidden-json-apis) — Secret endpoints
- [Awesome Research APIs](https://github.com/spinov001-art/awesome-research-apis) — Academic APIs
- [API Monetization Guide](https://github.com/spinov001-art/free-api-monetization-guide) — Make money with APIs
- [Dev.to Tutorials](https://dev.to/spinov001) — 300+ API articles

## License

MIT

---

Built by [Aleksej Spinov](https://github.com/spinov001-art) · [Portfolio](https://spinov001-art.github.io)
