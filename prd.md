MOODFLICK
AI Mood-Based Movie & Series Engine
PRODUCT REQUIREMENTS DOCUMENT

Version v1.0
Status Active Development
Author MoodFlick Team
Stack HTML + CSS + JS + Node.js (local) / Vercel (prod)
APIs Groq (Llama 3.3 70B) · Reddit (no key) · TMDB
Environment Local: Node.js server.js · Production: Vercel serverless

 

1. Product Overview
   MoodFlick is a neo-brutalist AI-powered web application that transforms how people discover movies and TV series. Instead of browsing by genre or title, users express how they feel in natural language — and the system deeply understands the emotional subtext, searches real human opinions from Reddit, and surfaces the most relevant content with TMDB ratings and posters.

Core insight: People don't know what they want to watch — they know how they feel. MoodFlick bridges that gap.

1.1 Problem Statement
Existing movie recommendation systems are genre-based, algorithmic, or popularity-driven. They fail when:
• A user feels a complex emotion ("got a breakup, want to move on" ≠ "sad")
• The user wants human-curated opinions, not algorithmic guesses
• Mood and intent diverge (heartbreak + forward-looking intent → empowerment, not grief)

1.2 Solution
A three-layer AI pipeline:

1. Groq (Llama 3.3 70B) reads emotional subtext and returns top 3 ranked mood labels
2. Reddit API fetches posts from r/movies, r/MovieSuggestions, r/netflix that match mood-specific queries
3. Groq again analyzes Reddit content — filters noise, scores relevance, extracts titles
4. TMDB enriches each title with rating, poster, year
5. Blend sort: 60% relevance score + 40% TMDB rating → top 5 shown

6. System Architecture
   2.1 Project Structure
   Local development uses a single Node.js HTTP server (no framework). Production uses Vercel serverless functions. The folder structure is identical — only the runtime differs.

moodflick/
├── api/
│ ├── mood.js ← Groq: emotion extraction
│ ├── reddit.js ← Reddit: fetch posts by mood queries
│ └── movies.js ← Orchestrator: Reddit → Groq → TMDB → results
├── public/
│ └── index.html ← Full frontend (HTML + CSS + JS, single file)
├── server.js ← Local Node.js HTTP server (no npm deps)
├── vercel.json ← Vercel routing config
└── package.json ← { "type": "module" }

2.2 Request Pipeline
Step Component Detail
1 Frontend → /api/mood POST { text: "user input" }
2 mood.js → Groq Llama 3.3 70B extracts top 3 mood labels as JSON
3 Frontend → /api/movies POST { moods: [...], mode: "movie"|"tv" }
4 movies.js → reddit.js Fetches Reddit posts using mood-specific queries
5 movies.js → Groq Analyzes Reddit posts, scores & filters movie titles
6 movies.js → TMDB Searches each title, gets rating + poster
7 movies.js → Frontend Returns blend-sorted top 5 with source flag

2.3 Fallback Strategy
Every step has a graceful fallback. The system never surfaces a raw error to the user if TMDB is reachable.
Failure Condition Fallback Action
Reddit returns < 3 posts Skip to TMDB genre-based discover
Groq analysis fails / times out Skip to TMDB genre-based discover
Groq returns < 2 movie titles Skip to TMDB genre-based discover
TMDB enrichment returns < 2 items Skip to TMDB genre-based discover
Unknown mood label returned Fuzzy match or default to "bored"
Complete failure of all steps Return 500 with "All sources failed"

  3. API Specifications
3.1 POST /api/mood
Request
{ "text": "I got a breakup and want to move on" }
Response
{ "moods": ["moving_on", "heartbreak", "empowered"] }

Groq model: llama-3.3-70b-versatile · max_tokens: 60 · temperature: 0.2

The system prompt instructs Groq to analyze across four dimensions:
• Primary emotion — what they feel most strongly
• Secondary emotions — implied or layered feelings
• Emotional need — what kind of content they need right now
• Intent signal — "want to move on" overrides raw "sad" classification

3.2 POST /api/movies
Request
{ "moods": ["moving_on", "heartbreak", "empowered"], "mode": "movie" }
Response — Reddit source
{ "results": [{
"title": "Legally Blonde",
"year": "2001",
"rating": "6.9",
"poster": "https://image.tmdb.org/t/p/w300/...",
"tmdbScore": 6.9,
"relevanceScore": 9,
"blendScore": 8.16,
"source": "reddit"
}], "source": "reddit" }

Response — TMDB fallback
{ "results": [{ ..., "source": "tmdb" }], "source": "tmdb_fallback" }

Blend sort formula: (relevanceScore × 0.6) + (tmdbScore × 0.4)

  4. Mood System
4.1 Mood Categories (20 total)
Mood Emoji TMDB Genre IDs
happy 😄 35, 16, 10751
sad 😢 18, 10749
heartbreak 💔 18, 10749, 10402
moving_on 🚀 35, 28, 12, 18
excited ⚡ 28, 12, 878
scared 😱 27, 53
romantic ❤️ 10749, 18, 10402
angry 🔥 53, 80, 28
anxious 😬 9648, 53, 18
bored 😑 28, 12, 35, 16
lonely 🌧️ 18, 10751, 10749
nostalgic 🌅 10402, 16, 35, 18
inspired ✨ 18, 99, 36
confused 🌀 9648, 878, 18
peaceful 🌿 10751, 10402, 99
dark 🌑 80, 27, 53, 18
hopeful 🌤️ 18, 12, 35
empowered 💪 28, 18, 12, 36
adventurous 🧭 12, 28, 878, 37
cozy ☕ 10751, 35, 10402, 16

4.2 Reddit Query Map
Each mood maps to 2+ targeted Reddit search queries. The pipeline runs 2 queries (primary mood + secondary mood) across general Reddit search AND specific subreddits: r/movies, r/MovieSuggestions, r/netflix, r/film, r/flicks.

Example — moving_on queries:
• "movies about moving on healing movie film"
• "empowering movies after breakup moving forward movie film"

  5. Groq Prompt Design
5.1 Mood Extraction Prompt
The system prompt for /api/mood is engineered for emotional depth, not surface-level keyword matching:

Key insight baked into prompt: "someone saying 'I got a breakup and want to move on' feels heartbreak but NEEDS empowerment and distraction, not wallowing in sadness"

Prompt dimensions:
• 20 mood categories with semantic descriptions
• Explicit instruction to weight INTENT as much as emotion
• Rule: "want to move on" → moving_on, NOT sad
• Returns JSON: { "moods": ["primary", "secondary", "tertiary"] }
• temperature: 0.2 — low for consistent classification

5.2 Reddit Analysis Prompt
The system prompt for Groq's Reddit analysis pass:

Strict rules enforced by prompt:
• Only extract movies/TV (exclude books, music, podcasts, games)
• Score 1-10 per title on emotional fit
• EXCLUDE negatively mentioned titles ("don't watch X when sad")
• EXCLUDE off-topic or low-confidence mentions
• Boost score for titles mentioned multiple times
• Consider emotional NEED, not just surface emotion
• Return max 12 titles as clean JSON only
• temperature: 0.1 — very low for precise extraction

  6. Frontend Specification
6.1 Design System — Neo-Brutalism
Token Value
--black #0A0A0A
--white #F5F0E8 (warm off-white)
--yellow #FFD600 (primary accent)
--red #FF3B3B (error / logo accent)
--border 3px solid #0A0A0A
--shadow 4px 4px 0 #0A0A0A (hard, no blur)
--shadow-lg 6px 6px 0 #0A0A0A
Font: Display Bebas Neue — headers, logo, buttons
Font: Mono IBM Plex Mono — body, labels, inputs
Font: Cards Barlow Condensed — movie titles
Hover effect translate(-3px, -3px) + shadow increase
Active effect translate(2px, 2px) + shadow decrease

6.2 UI Components
Header
• Logo: MOOD in black, FLICK in red — Bebas Neue 52px
• Tagline badge: black bg, yellow text

Mood Input Section
• Black background section — creates contrast
• Yellow-bordered textarea — 90px height
• Enter key triggers analysis (Shift+Enter = new line)
• ANALYZE MOOD → button — yellow, hard shadow
• Mood badges appear after analysis: primary (yellow, bold), secondary (white, 80%), tertiary (gray, 60%)

Status Bar
• Loading state: yellow bg + pulsing animation
• Error state: red bg + white text
• Clears on success

Toggle
• MOVIES / SERIES — full-width, split button
• Active: black bg + yellow text; Inactive: white bg
• No re-trigger if same mode selected or loading

Source Badge
• "⬆ sourced from reddit" — black bg, yellow text
• "◎ sourced from tmdb" — white bg, black text

Movie Cards Grid
• 5-column grid — collapses to 2 on mobile
• Each card: poster image (2:3 ratio) + title + year + star rating
• Large rank number (1-5) overlaid top-right of poster
• Hover: translate(-3px, -3px) + shadow grows

  7. Local Development Setup
7.1 Running Locally (No Vercel, No npm install)
server.js is a pure Node.js HTTP server — zero dependencies, zero npm install needed.

6. Unzip project into any folder
7. Open server.js and paste your API keys on lines 8-9
8. Ensure package.json has "type": "module"
9. Run: node server.js
10. Open browser: http://localhost:3000

WSL users: Windows and WSL share localhost. Run node server.js in WSL, open http://localhost:3000 in Windows browser.

7.2 server.js Architecture
The local server emulates Vercel's serverless handler interface by creating a mock req/res object:
• readBody() — reads POST body as JSON
• makeMockRes() — implements status(), json(), setHeader(), end() chain
• Routes: POST /api/mood, POST /api/movies, GET /\* → serves public/
• Falls through to index.html for any unknown GET (SPA support)

7.3 Environment Variables
Variable Where to Get It
GROQ_API_KEY console.groq.com — free account, no credit card
TMDB_API_KEY themoviedb.org/settings/api — v3 auth key, free

Local: set directly in server.js (never commit this file to git)
Production (Vercel): set in Project Settings → Environment Variables UI

  8. Known Limitations & Constraints
8.1 Reddit API
• Rate limit: ~60 requests/min unauthenticated — sufficient for normal usage
• No OAuth needed for read-only JSON API
• Post quality varies — Groq filtering is the quality gate
• Reddit may temporarily block if User-Agent is missing or spammy

8.2 Groq
• Free tier: ~30 requests/min — sufficient for normal usage
• llama-3.3-70b-versatile occasionally returns non-JSON despite strict prompting → cleaned with regex strip
• mood.js has fallback: if JSON parse fails, extracts first word

8.3 TMDB
• Free API: 50 requests/10 seconds — safe for this use case
• Search accuracy depends on exact title match — year hint passed when available
• Some Reddit-recommended titles may not exist on TMDB → filtered out

8.4 General
• Response time: 3-8 seconds end-to-end (Reddit + 2x Groq + TMDB enrichment)
• No caching implemented in v1 — same query hits all APIs every time
• No user accounts or history — stateless

  9. Future Roadmap
Phase 2 — Quality & Performance
• Response caching: Redis or Vercel KV — cache mood+mode → results for 1 hour
• Parallel Reddit + TMDB fetches to cut response time
• Letterboxd scraping as additional source alongside Reddit
• Confidence threshold UI — show "low confidence" warning when fallback triggers

Phase 3 — Personalization
• Watch history: localStorage — mark films as watched, exclude from future results
• Dislike button — negative feedback improves future results in session
• Mood history: show past analyses with their recommendations
• Shareable links: encode mood + results in URL

Phase 4 — Expansion
• Streaming availability: where to watch each title (JustWatch API)
• Trailer links: YouTube embed on card click
• Multi-language support: mood detection in any language via Groq
• Mobile app: PWA wrapper

Phase 5 — Scale
• OAuth Reddit API — higher rate limits, access to comments (richer analysis)
• Vector embeddings: store movie-mood associations, skip Reddit for known patterns
• A/B testing: test different Groq prompts for mood accuracy

  10. Codex Implementation Instructions
10.1 File Ownership
File Modify?
api/mood.js Yes — prompt improvements, mood list expansion
api/reddit.js Yes — query map, subreddit list, post scoring
api/movies.js Yes — pipeline orchestration, blend sort formula
public/index.html Yes — UI changes, new components
server.js Only if routing changes needed
vercel.json No
package.json Only to add "type": "module" if missing

10.2 Critical Rules for Codex
NEVER put API keys in any file other than server.js (local) or Vercel env vars (production).

• All files use ES module syntax (import/export) — never require()
• api/ files export a single default async function handler(req, res)
• req.body is already parsed JSON — no body parsing needed inside handlers
• Always implement try/catch with fallback — never let a single API failure break the response
• reddit.js exports named function fetchRedditPosts(moods, mode) — not a handler
• Frontend sends moods as array, never single string
• Source badge must always reflect actual source ("reddit" or "tmdb_fallback")
• Keep all CSS/JS inside index.html — single file frontend

10.3 Testing Locally
Use curl to test individual endpoints without opening browser:

# Test mood extraction

curl -X POST http://localhost:3000/api/mood \
 -H "Content-Type: application/json" \
 -d '{"text": "I got a breakup and want to move on"}'

# Test movie fetch

curl -X POST http://localhost:3000/api/movies \
 -H "Content-Type: application/json" \
 -d '{"moods":["moving_on","heartbreak"],"mode":"movie"}'

 

MOODFLICK
PRD v1.0 — End of Document

Built different. Feels right.
