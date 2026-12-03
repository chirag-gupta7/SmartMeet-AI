# Bolt's Performance Journal

## 2025-05-14 - Optimized External API Services
**Learning:** External API clients (ElevenLabs, HuggingFace) were being re-instantiated on every request, and identical text was being re-processed, causing unnecessary latency and overhead. Using `lru_cache` on a helper function that takes configuration (API keys) as arguments allows for safe memoization that respects configuration changes.
**Action:** Always consider memoizing external API calls and client initializations, especially for expensive operations like LLM generation and TTS. Ensure cache keys include configuration values to avoid stale caches.

## 2025-05-15 - TTS Memoization & Client Caching
**Learning:** ElevenLabs TTS service was initializing a new client on every request and making redundant API calls for identical text. Implementing `lru_cache` for results and caching the client instance drastically reduces latency (up to 50x in benchmarks) and saves on API costs.
**Action:** Always check for repeated API calls and expensive client initializations in voice/TTS services and apply memoization patterns where appropriate.

## 2025-05-15 - Optimizing AI Service Latency with Memoization
**Learning:** External API calls for Text-to-Speech (ElevenLabs) and LLM intent recognition (HuggingFace) are significant latency bottlenecks. Repeated requests for identical content (e.g., greetings, common commands) can be eliminated using memoization.
**Action:** Implement `functools.lru_cache` for API results. Ensure that configuration values like API keys or Voice IDs are included in the cache key to prevent stale data if settings change. Use client instance caching to avoid redundant SDK initialization overhead.

## 2025-05-15 - Memoization of AI Service Clients and Results
**Learning:** Initializing external API clients (Hugging Face, ElevenLabs) on every request and re-fetching identical results (like greetings or common intents) adds significant latency and overhead.
**Action:** Use `functools.lru_cache` to memoize client instances based on API keys and cache result mappings. Ensure failure states are not cached by raising exceptions in the memoized functions and catching them in public wrappers.

## 2025-05-15 - [Memoization for LLM and TTS Services]
**Learning:** Caching service client instances (like HuggingFace InferenceClient and ElevenLabs) using `lru_cache(maxsize=1)` significantly reduces initialization overhead and allows for HTTP connection reuse. Caching API results for identical queries further eliminates network latency and cost for repeated user interactions.
**Action:** Always implement memoization for idempotent external API calls, ensuring cache keys include relevant configuration (API keys, model IDs) to handle dynamic configuration changes safely.

## 2025-05-15 - Caching External API Responses
**Learning:** Implementing `lru_cache` for external API services (LLM, TTS) significantly reduces latency for repeated user inputs. It's critical to separate the API call from error handling so that failures are not cached. Additionally, passing configuration values like API keys as arguments to cached functions ensures the cache remains valid after configuration changes.
**Action:** Always use a wrapper pattern for caching API calls: a decorated internal function for the actual call (raising exceptions) and a public function that handles exceptions and provides fallbacks.

## 2025-05-15 - LLM/TTS Cache Wrapper Pattern
**Learning:** Implementing `lru_cache` for external API services (LLM, TTS) significantly reduces latency for repeated user inputs. It's critical to separate the API call from error handling so that failures are not cached. Additionally, passing configuration values like API keys as arguments to cached functions ensures the cache remains valid after configuration changes.
**Action:** Always use a wrapper pattern for caching API calls: a decorated internal function for the actual call (raising exceptions) and a public function that handles exceptions and provides fallbacks.

## 2025-05-15 - Optimizing AI service calls with memoization
**Learning:** External AI services (LLM and TTS) are significant performance bottlenecks. Result memoization with `lru_cache` and client instance caching can drastically reduce latency for repeated requests and avoid redundant initialization overhead.
**Action:** Always consider caching strategy for external API calls, especially when inputs are likely to repeat. Ensure cache invalidation by including configuration parameters (like API keys or model IDs) in the cache key.

## 2025-05-22 - TTS Service Optimization
**Learning:** External API calls for voice synthesis (TTS) are a major source of latency (often >1s) and cost. Frequent UI phrases like greetings are identical across sessions and should be cached.
**Action:** Use `functools.lru_cache` for synthesis results and cache the client instance. Avoid caching `None` or failure states by raising exceptions within the memoized function, ensuring retries on subsequent calls.

## 2025-05-22 - [AI Service Optimization]
**Learning:** External AI services (LLM and TTS) were being re-instantiated and called on every request, even for identical inputs, leading to unnecessary latency and potential cost. Using `lru_cache` significantly reduces latency for repeated phrases (like greetings or common commands).
**Action:** Always implement client instance caching and result memoization for external AI APIs. Ensure that failure states are NOT cached by raising exceptions in the memoized function and catching them in a wrapper. Pass configuration values as arguments to the memoized function to handle dynamic configuration changes correctly.
## 2026-06-29 - [Memoized External API Calls]
**Learning:** External API calls like ElevenLabs TTS and Hugging Face LLM are major bottlenecks due to network latency. Using `lru_cache` significantly improves responsiveness for repeated identical inputs.
**Action:** Always consider memoization for idempotent external API calls, ensuring cache keys include configuration values to handle changes correctly.

## 2026-07-15 - Dashboard Calculation Single-Pass Memoization
**Learning:** Unmemoized array operations in React page components (such as sorting meetings and filtering by date on every render) cause redundant array allocations, Date instantiations, and DOM re-renders whenever local UI state (e.g. voice panel toggle or speech status) updates.
**Action:** Use `useMemo` to combine multi-filter logic into a single-pass loop and memoize child presentation components with `React.memo`.
## 2026-06-29 - Fast ISO Datetime Parsing in Google Calendar Normalization
**Learning:** Normalizing arrays of external calendar events previously called `start_val.replace('Z', '+00:00')` on every event string, causing unnecessary string allocations. Reusing `parse_iso_datetime` takes advantage of Python 3.11+ direct fast `datetime.fromisoformat` without string allocations.
**Action:** Use `parse_iso_datetime` consistently for ISO8601 string parsing across services and route handlers.

## 2026-07-20 - Module-Level Imports with Module References
**Learning:** Moving in-function imports to module-level direct function imports (`from .google_calendar import func`) breaks unit tests that use `unittest.mock.patch("app.services.google_calendar.func")` because the importing module holds a direct reference to the original function. Importing the module object at module scope (`from . import google_calendar`) and referencing functions via `google_calendar.func` eliminates repeated in-function import overhead while maintaining compatibility with mock patches.
**Action:** Prefer importing module objects at top level rather than functions inside methods when methods need to support dynamic test monkeypatching.

## 2026-07-28 - Request-Context Aware Database Session Retention
**Learning:** Calling `db.session.remove()` in background service helpers (e.g. `VoiceCommandProcessor._log_command_to_database` or `take_note`) tears down the active SQLAlchemy scoped session when invoked during an HTTP request. This detaches ORM models mid-request and forces Flask-SQLAlchemy to dispose of the connection and re-query on subsequent ORM access.
**Action:** Use `has_request_context()` to skip `db.session.remove()` during HTTP request handling, leaving session lifecycle management to Flask's request teardown handler.

## 2026-09-17 - Composite Indexing for User Meeting Queries
**Learning:** Queries filtering by `owner_id` and ordering or filtering by `start_time` (`WHERE owner_id = ? AND start_time >= ? ORDER BY start_time ASC`) were triggering `USE TEMP B-TREE FOR ORDER BY` in SQLite because single-column indexes on `owner_id` and `start_time` cannot serve both filtering and sorting simultaneously.
**Action:** Always create a composite index on `(owner_id, start_time)` when queries frequently retrieve entity collections for a specific user ordered by date.

## 2026-09-19 - Module-level Constants for Hot-Path Datetime Parsing & Imports
**Learning:** Defining list structures inside hot-path functions (e.g. `day_keywords` in `parse_natural_language_datetime`) creates redundant object allocations on every function execution. Additionally, calling `.lower()` on already-lowercased strings inside search loops adds unnecessary string overhead.
**Action:** Extract static collection literals to module-level tuple constants and reuse pre-lowercased variables in string searches.

## 2026-07-20 - Guarding Fuzzy Date Parsing on Dateless Natural Language Inputs
**Learning:** Unconditionally invoking dateutil.parser.parse(text, fuzzy=True) on free-form transcripts or command text without digits or month keywords raises and catches unnecessary ParserError exceptions and logs warnings on dateless inputs.
**Action:** Guard fallback calls to dateutil.parser.parse(text, fuzzy=True) with regex checks for digits or month names (_DIGIT_PATTERN or _MONTH_PATTERN) to bypass expensive fuzzy parsing and exception overhead.

## 2026-10-09 - Primitive Prop Passing to React.memo Components
**Learning:** In React, passing inline object literals (such as style animationDelay objects) to components wrapped in React.memo creates a new object reference on every parent render, invalidating the shallow equality check and causing needless child re-renders when parent state updates.
**Action:** Pass primitive props (such as numbers or strings like index={i}) to memoized child components and compute style objects internally with useMemo.

## 2026-10-24 - Short-Circuit String Guards for Natural Language Parsing Loops
**Learning:** Iterating through lists of pre-compiled regular expressions (such as time patterns or weekday patterns) on every transcript evaluation causes unnecessary CPU overhead when simple prerequisites (like containing digits or the substring "next") are missing.
**Action:** Guard regex list scans with fast substring/pattern pre-checks (e.g. `_DIGIT_PATTERN.search(text)` or `"next" in text`) to short-circuit regex loop execution on non-matching inputs.

## 2026-11-02 - Short-Circuit Keyword Guards for Voice Intent Regex Scans
**Learning:** In `VoiceCommandProcessor.detect_and_process`, free-form transcripts classified as general inquiries sequentially evaluated multiple extraction regexes (`_CALCULATE_PATTERN`, `_NOTE_PATTERN`, `_SEARCH_PATTERN`, `_TRANSLATE_PATTERN`, `_TIMER_PATTERN`, `_REMINDER_PATTERN`). On non-matching text, running all regexes sequentially produced measurable CPU overhead. Guarding each regex invocation with fast string inclusion checks (`in lowered`) bypasses all 6 regexes on typical general queries, yielding a ~16x speedup.
**Action:** Always guard multi-pattern intent regex evaluations with fast substring pre-checks on lowercased input text.

## 2026-11-05 - Caching Parsed Data Structures in Memoized Functions
**Learning:** In LLM service caching, storing the raw response string in `@lru_cache` and performing `json.loads` parsing outside the cache forces string cleaning, JSON parsing, and dictionary creation on every cache hit (~3.2µs per hit). Returning the parsed `(action, reply)` tuple directly from the `@lru_cache` function eliminates all post-cache parsing overhead (~0.3µs per hit, ~10.8x faster).
**Action:** Always parse raw payload strings into immutable data structures (like tuples or frozen dataclasses) inside `@lru_cache` functions so cache hits return ready-to-use objects without redundant parsing.
