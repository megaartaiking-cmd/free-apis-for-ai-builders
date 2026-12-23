# Free APIs for AI Builders

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Focus](https://img.shields.io/badge/focus-free%20APIs-blue) ![License](https://img.shields.io/badge/license-MIT-green)

> Free APIs every AI builder should know.

Premium AI agent skills: https://www.agensi.io/creators/ahmad-hasnain

Great AI products are rarely one model. They are a model plus weather, maps, news, speech, images, and data — stitched together through APIs. This list collects well-known APIs with free tiers or free access that are genuinely useful when building AI apps and agents.

> Free tiers change often. Always check current limits, pricing, and terms on the provider's site before building on any API.

## Table of Contents

- [How to Use This List](#how-to-use-this-list)
- [LLMs and AI Models](#llms-and-ai-models)
- [Image and Video Generation](#image-and-video-generation)
- [Speech and Audio](#speech-and-audio)
- [Weather](#weather)
- [Finance](#finance)
- [News](#news)
- [Maps and Location](#maps-and-location)
- [Translation and Language](#translation-and-language)
- [Data and Knowledge](#data-and-knowledge)
- [Fun and Demos](#fun-and-demos)
- [API Safety Checklist](#api-safety-checklist)
- [Contributing](#contributing)
- [License](#license)

## How to Use This List

1. Find the category your agent needs.
2. Compare auth effort and free-tier generosity.
3. Read the provider's current limits and terms.
4. Prototype with the free tier behind a small wrapper.
5. Cache responses and handle rate-limit errors from day one.

### Reading the Tables

| Column | Meaning |
|---|---|
| Auth | None, API key, or OAuth |
| Free tier notes | General shape — check current limits |
| Best for | The job it shines at |

## LLMs and AI Models

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| Google Gemini API | Multimodal LLM access | API key | Free tier available; check current limits | Chat, vision, prototypes |
| Groq | Very fast open-model inference | API key | Free tier; check current limits | Low-latency agents |
| Hugging Face Inference | Hosted open models | API key | Free credits; check current limits | Experimenting with models |
| OpenRouter | Many models behind one API | API key | Some free models; check current limits | Model comparison |
| Mistral AI | European LLM family | API key | Free tier options; check current limits | Coding and chat |
| Cohere | LLMs plus embeddings and rerank | API key | Trial keys; check current limits | Search and RAG |

Tip: put every model behind your own interface so swapping providers is a config change, not a rewrite.

## Image and Video Generation

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| Replicate | Runs many image/video models | API key | Trial credits; check current limits | Trying new models fast |
| fal.ai | Fast generative media endpoints | API key | Credits; check current limits | Production-style media apps |
| Stability AI | Image generation models | API key | Credits; check current limits | Image features |
| Pexels | Free stock photos and video | API key | Free with limits; check current limits | Real imagery for content |
| Unsplash | Free stock photography | API key | Free with limits; check current limits | App backgrounds, blogs |
| GIPHY | GIF search and stickers | API key | Free tier; check current limits | Chat and social features |

## Speech and Audio

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| ElevenLabs | Realistic text-to-speech | API key | Free tier; check current limits | Voice agents, narration |
| Deepgram | Speech-to-text | API key | Credits; check current limits | Transcription pipelines |
| AssemblyAI | Transcription plus audio intelligence | API key | Free tier; check current limits | Meeting and call analysis |
| OpenAI Whisper (via API) | Multilingual transcription | API key | Paid usage; check current limits | Accurate transcripts |
| Freesound | Community sound effects | API key | Free with attribution rules | Game and video audio |

## Weather

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| Open-Meteo | Forecasts, historical weather | None | Free for non-commercial use; check current limits | Agents needing weather, no key |
| OpenWeather | Weather, forecasts, air quality | API key | Free tier; check current limits | Consumer weather features |
| WeatherAPI | Weather plus astronomy, sports | API key | Free tier; check current limits | Rich location context |

## Finance

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| Alpha Vantage | Stocks, forex, crypto data | API key | Free tier; check current limits | Market dashboards |
| CoinGecko | Crypto prices and metadata | API key | Free tier; check current limits | Crypto agents |
| ExchangeRate-API | Currency conversion rates | API key | Free tier; check current limits | Travel and commerce apps |
| Frankfurter | ECB exchange rates | None | Free, no key; check current limits | Simple currency conversion |

Finance data is often delayed on free tiers. Never present it as real-time trading data.

## News

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| NewsAPI | Headlines and article search | API key | Developer tier; check current limits | News summarizers |
| GNews | News search in many languages | API key | Free tier; check current limits | Multilingual briefings |
| The Guardian Open Platform | Guardian articles and tags | API key | Free developer key; check current limits | Rich article metadata |
| Hacker News API | Stories, comments, jobs | None | Free, no key; check current limits | Tech trend agents |

## Maps and Location

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| OpenStreetMap / Nominatim | Geocoding and place search | None | Free with usage policy; check current limits | Address lookup |
| OpenRouteService | Directions and isochrones | API key | Free tier; check current limits | Routing features |
| ipapi | IP geolocation | API key | Free tier; check current limits | Personalizing by region |
| REST Countries | Country facts and flags | None | Free, no key; check current limits | Country data in apps |

## Translation and Language

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| LibreTranslate | Open-source translation | API key / self-host | Free options; check current limits | Privacy-friendly translation |
| DeepL API | High-quality translation | API key | Free tier; check current limits | Polished multilingual content |
| dictionaryapi.dev | English definitions | None | Free, no key; check current limits | Vocabulary features |
| Datamuse | Word-finding and rhymes | None | Free, no key; check current limits | Writing assistants |

## Data and Knowledge

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| Wikipedia API | Articles and summaries | None | Free, no key; check current limits | Grounding agent answers |
| Wikidata | Structured knowledge graph | None | Free, no key; check current limits | Entity facts |
| GitHub API | Repos, issues, users | Token optional | Free with rate limits; check current limits | Developer agents |
| NASA APIs | Space imagery and data | API key | Free key; check current limits | Science content |
| Open Library | Book metadata and covers | None | Free, no key; check current limits | Reading apps |
| JSONPlaceholder | Fake REST data for testing | None | Free, no key; check current limits | Prototypes and tutorials |

## Fun and Demos

| API | What it does | Auth | Free tier notes | Best for |
|---|---|---|---|---|
| PokéAPI | Pokémon data | None | Free, no key; check current limits | Learning APIs playfully |
| Dog CEO | Random dog images by breed | None | Free, no key; check current limits | Demo apps |
| JokeAPI | Programming and general jokes | None | Free, no key; check current limits | Chatbot personality |
| Quotable | Famous quotes | None | Free, no key; check current limits | Daily-quote features |
| Numbers API | Facts about numbers and dates | None | Free, no key; check current limits | Trivia agents |

## API Safety Checklist

- [ ] Keys live in environment variables, never in code
- [ ] Browser apps call your backend, not the API directly with your key
- [ ] Every call has a timeout and a retry policy with backoff
- [ ] Rate-limit (429) responses are handled gracefully
- [ ] Responses are cached where the terms allow
- [ ] User data sent to third parties is minimized and disclosed
- [ ] A fallback exists when a free tier runs out

### Choosing Between Two APIs

| Factor | Ask |
|---|---|
| Reliability | Is there a status page and changelog? |
| Limits | Requests per minute and per day? |
| Terms | Commercial use allowed on free tier? |
| Data rights | Can you store and display results? |
| Exit cost | How hard is swapping later? |

## Contributing

Additions must be well-known, real APIs with a genuine free tier or free access. Include auth type and best-for notes, mark limit details as "check current limits", and describe everything in your own words. Dead or paywalled-only APIs will be removed.

## License

Released under the MIT License. Use this list in your projects with attribution.
