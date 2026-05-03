> **REPLIT AGENT — START BUILDING IMMEDIATELY**
> Read this entire file, then start on Task 1 right now. Do not ask questions. Do not wait for input. Build everything in the task list, commit each completed task with prefix `replit: `, and push to main. When all tasks are done, run the project and verify it works.


# SEO Pipeline — Replit Agent Build Spec

Build from scratch. Commit with "replit: " prefix.

## Purpose
Scrapes competitor keywords → generates SEO-optimized blog posts, product descriptions, and meta tags via Claude → optionally pushes content to WordPress/Ghost CMS. Runs on schedule to build organic traffic for NYC Tailblazers businesses.

## Stack
- Python 3.11+, anthropic, requests, beautifulsoup4, schedule, python-dotenv, tqdm

## Tasks

### 1. keyword_researcher.py
Scrape keyword data without paid APIs:
```python
def scrape_google_suggestions(seed_keyword: str, lang="en", country="us") -> list[str]:
    """Uses Google Autocomplete API (free). Returns related keyword list."""
    # GET https://suggestqueries.google.com/complete/search?q={keyword}&client=firefox

def scrape_competitor_keywords(url: str) -> list[str]:
    """Scrapes a competitor page, extracts H1/H2/H3 tags and meta description keywords."""

def get_trending_topics(niche: str) -> list[str]:
    """Uses Google Trends RSS (free) to get trending topics in a niche."""
```

### 2. content_planner.py
Uses Claude to build a content calendar:
```python
def plan_content(
    business: str,          # "Green Lantern Ink tattoo studio Brooklyn"
    keywords: list[str],
    months: int = 1,
    posts_per_week: int = 3,
) -> list[dict]:
    """Returns [{title, keyword, search_intent, word_count, publish_date}]"""
```

### 3. blog_writer.py
Full SEO blog post generation:
```python
def write_post(
    title: str,
    keyword: str,
    word_count: int = 1000,
    business: str = "",
    include_faq: bool = True,
) -> dict:
    """Returns {title, meta_description, slug, content_markdown, faq_schema}"""
```
System: "You are an SEO expert writing for {business}. Write a {word_count}-word blog post targeting '{keyword}'. Include: compelling intro, H2/H3 structure, internal linking placeholders [LINK:topic], FAQ section, meta description under 160 chars. Write naturally, not like AI."

### 4. meta_generator.py
Generate meta tags for existing pages:
```python
def generate_meta(page_content: str, target_keyword: str) -> dict:
    """Returns {title_tag, meta_description, og_title, og_description, schema_json}"""
```

### 5. cms_publisher.py
Push content to CMS:
```python
def publish_wordpress(post: dict, wp_url: str, auto_publish=False) -> str:
    """Creates draft (or publishes) via WP REST API. Returns post URL."""
    # Auth: WP_USERNAME + WP_APP_PASSWORD env vars

def publish_ghost(post: dict, ghost_url: str) -> str:
    """Publishes via Ghost Admin API. Auth: GHOST_ADMIN_API_KEY"""
```

### 6. scheduler.py
Run SEO pipeline on schedule:
- Every Sunday: keyword research + content planning
- Every Mon/Wed/Fri: write + publish a post
- Daily: check Google Search Console for ranking updates (if GSC API key set)

### 7. business_configs/
One config file per business:
```json
{
  "name": "Green Lantern Ink",
  "niche": "tattoo studio Brooklyn NYC",
  "target_keywords": ["tattoo shop brooklyn", "best tattoo artist nyc"],
  "competitors": ["https://competitor1.com", "https://competitor2.com"],
  "cms": "wordpress",
  "cms_url": "https://greenlanternink.com"
}
```
Create configs for: green-lantern-ink, cpainting-services, royalkims, trapables, blazing-tails.

### 8. main.py CLI
```
python main.py keywords --seed "tattoo brooklyn" --output keywords.txt
python main.py plan --business green-lantern-ink --weeks 4
python main.py write --title "Best Tattoo Shops in Brooklyn 2026" --keyword "tattoo brooklyn"
python main.py publish --post outputs/post.md --cms wordpress --business green-lantern-ink
python main.py run --business green-lantern-ink  # full weekly pipeline
python main.py run --business all               # all businesses
```

### 9. requirements.txt
```
anthropic>=0.39.0
requests>=2.31.0
beautifulsoup4>=4.12.0
schedule>=1.2.0
python-dotenv>=1.0.0
tqdm>=4.66.0
markdown>=3.5.0
```

### 10. .env.example
```
ANTHROPIC_API_KEY=
WP_USERNAME=
WP_APP_PASSWORD=
GHOST_ADMIN_API_KEY=
```