# Web Scraping Skill

## Tool Selection

| Tool | Use when | Language |
|------|----------|---------|
| BeautifulSoup + requests | Static HTML, no JS rendering needed | Python |
| cheerio + axios | Static HTML, Node.js project | JavaScript |
| Playwright | JS-rendered content, SPAs, need to interact with page | Python/JS |
| Puppeteer | JS-rendered content, Node.js only | JavaScript |
| Scrapy | Large-scale crawling (thousands of pages), need middleware/pipelines | Python |
| curl + jq | Quick one-off API scraping | Shell |

**Decision flow:** Is the content in the initial HTML source? Use BeautifulSoup/cheerio. Does it load via JS? Use Playwright. Need to scrape thousands of pages with retries and scheduling? Use Scrapy.

## Scraping Workflow

1. **Inspect**: Open DevTools, examine the DOM. Check Network tab for API calls the page makes (often easier to hit the API directly than scrape the rendered HTML).
2. **Identify selectors**: Prefer `data-*` attributes > `id` > semantic HTML > class names. CSS classes change often with framework updates.
3. **Prototype**: Write a script that fetches one page and extracts one item. Get this working before scaling up.
4. **Handle pagination**: Follow "next" links or increment page parameters. Stop when no more results.
5. **Clean and validate**: Strip whitespace, normalize formats, handle missing fields with defaults or skip.
6. **Store**: CSV for simple data, JSON for nested data, database for ongoing scraping.

## Ethical Guidelines

- **Check robots.txt** (`/robots.txt`) and respect disallow rules
- **Rate limit your requests**: 1-2 seconds between requests minimum. Faster = more likely to get blocked and more load on their servers.
- **Identify yourself**: Set a descriptive User-Agent with contact info if doing substantial scraping
- **Don't scrape personal data** without legitimate purpose and legal basis
- **Check Terms of Service**: Some sites explicitly prohibit scraping
- **Cache aggressively**: Don't re-fetch pages you've already scraped

## Anti-Detection Basics

When scraping sites that actively block scrapers:

- Rotate User-Agent strings (maintain a list of current browser UAs)
- Add random delays between requests (1-5 seconds, not exactly the same every time)
- Use residential proxies if IP blocking is an issue
- Set realistic headers (Accept, Accept-Language, Referer)
- Handle cookies and sessions properly
- For Playwright/Puppeteer: use stealth plugins (`playwright-extra` + `stealth`)

**Don't bother with** if you're being ethical and rate-limiting: CAPTCHA solving services, headless browser detection bypasses, fingerprint spoofing. If a site is actively fighting your scraper, reconsider whether you should be scraping it.

## Data Cleaning Patterns

```python
# Strip whitespace and normalize
text = element.get_text(strip=True)

# Extract numbers from text like "$1,234.56"
price = float(re.sub(r'[^\d.]', '', price_text))

# Normalize dates
from dateutil import parser
date = parser.parse("March 5th, 2025")

# Handle missing data
title = element.select_one('.title')
title_text = title.get_text(strip=True) if title else None
```

## Common Patterns

**Pagination loop:**
```python
page = 1
while True:
    response = session.get(f"{base_url}?page={page}")
    items = parse_items(response.text)
    if not items:
        break
    all_items.extend(items)
    page += 1
    time.sleep(random.uniform(1, 3))
```

**Session with login:**
```python
session = requests.Session()
session.post(login_url, data={"username": user, "password": pwd})
# Session now carries auth cookies for subsequent requests
response = session.get(protected_url)
```

**Playwright for JS-rendered content:**
```python
async with async_playwright() as p:
    browser = await p.chromium.launch()
    page = await browser.new_page()
    await page.goto(url)
    await page.wait_for_selector('.content-loaded')
    html = await page.content()
    # Parse html with BeautifulSoup from here
```

## Legal Awareness

- CFAA (US): Accessing a computer "without authorization" is a federal crime. Unclear how it applies to scraping public data. Don't bypass access controls.
- GDPR (EU): Scraping personal data of EU residents requires a legal basis.
- Copyright: Facts can't be copyrighted, but creative expression can. Scraping and republishing content verbatim is risky.
- When in doubt: consult a lawyer, use official APIs, or ask permission.
