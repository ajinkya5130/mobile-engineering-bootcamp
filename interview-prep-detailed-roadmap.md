# 6-Week Detailed Interview Prep Roadmap (Senior Mobile Engineer)

This plan assumes 60–90 minutes per day, ~5–6 days per week. It is organized by week and day with:
- Focus & practice for that day
- 1–2 suggested resources (article or video) to read/watch

---

## Week 1 – Foundations & Setup
**Goal:** Re-establish coding habits, refresh big-O and basic mobile concepts, set up AI as a study tool.

- **Day 1 – Coding (Arrays/Strings + Big-O)**  
  Focus/Practice: time/space complexity, 1–2 easy array/string problems.  
  Resources: NeetCode 150 – Arrays & Hashing intro (YouTube playlist); any "Big-O notation for coding interviews" primer.

- **Day 2 – System/CS (Big-O + HTTP basics)**  
  Focus/Practice: asymptotic complexity; HTTP methods, status codes, latency vs throughput.  
  Resources: MDN "An overview of HTTP"; any 10–20 min "HTTP basics" YouTube explainer.

- **Day 3 – Mobile (Lifecycles & App States)**  
  Focus/Practice: Android Activity/Fragment lifecycle and process death; iOS app and view controller lifecycle; write 5–10 Q&A.  
  Resources: Android docs "Understand the activity lifecycle"; Apple docs "Managing your app’s life cycle".

- **Day 4 – AI as Tool (Prompting Basics)**  
  Focus/Practice: practice prompts for code review, explanation, test generation using AI; apply to yesterday’s Q&A.  
  Resources: "Large language models, explained with a minimum of math and jargon" (understandingai.org); any short blog on prompt engineering for developers.

- **Day 5 – Coding + Behavioral**  
  Focus/Practice: 1 easy–medium array/string or hashing problem timed (30–40 min); draft 1 STAR story (biggest project).  
  Resources: NeetCode 150 Arrays & Hashing problems list; any concise article on STAR format for behavioral interviews.

- **Day 6 – Review (optional)**  
  Focus/Practice: re-solve 1–2 missed problems; summarize Week 1 learnings in 10–15 bullets; quick AI quiz on HTTP and lifecycles.  
  Resources: your own notes + AI assistant as quizmaster.

---

## Week 2 – Hashing, Two Pointers & Networking Basics
**Goal:** Get comfortable with hash maps/sets and two-pointer patterns; strengthen networking fundamentals.

- **Day 1 – Coding (Hash Maps/Sets)**  
  Focus/Practice: frequency maps, de-duplication, lookups; 2 easy/low-medium problems (Contains Duplicate, Valid Anagram, Two Sum).  
  Resources: NeetCode 150 – Arrays & Hashing section (GitHub or YouTube explanations).

- **Day 2 – Coding (Two Pointers / Sliding Window)**  
  Focus/Practice: left/right pointers; 1–2 problems such as Valid Palindrome, 3Sum, or a basic sliding-window substring problem.  
  Resources: NeetCode "Two Pointers" video; any "sliding window pattern" article (e.g., from LeetCode/Medium).

- **Day 3 – System/Mobile (Networking Fundamentals)**  
  Focus/Practice: REST basics, status codes, idempotency, error categories; where and how mobile apps handle errors/timeouts.  
  Resources: any "REST API design best practices" article; Retrofit or URLSession getting-started docs.

- **Day 4 – Mobile Architecture (Networking Layer)**  
  Focus/Practice: sketch your ideal networking layer (API client, interceptors/middleware, repositories, error mapping) for Android & iOS.  
  Resources: Android "Guide to app architecture" (repository pattern); a short article on "MVVM networking with URLSession".

- **Day 5 – AI/Behavioral (Networking + STAR)**  
  Focus/Practice: use AI to critique your networking-layer sketch (error handling, retries, offline); refine 1 STAR story about a production networking or reliability issue.  
  Resources: incident postmortem/retrospective blog posts (to see how to structure impact stories).

- **Day 6 – Review (optional)**  
  Focus/Practice: create flashcards for HTTP methods, status codes, retry/backoff, common mobile networking pitfalls; re-solve 1–2 earlier hash map/two-pointer problems from memory.  
  Resources: your notes + MDN HTTP reference for status codes.

---

## Week 3 – Stacks, Queues, Trees & Concurrency Basics
**Goal:** Learn stack/queue patterns and basic tree traversals; connect to concurrency and async in Android/iOS.

- **Day 1 – Coding (Stacks/Queues)**  
  Focus/Practice: stack-based parsing, min-stack, queue via stacks; 2 problems (Valid Parentheses, Min Stack, Implement Queue using Stacks).  
  Resources: NeetCode stack/queue videos; any blog on "stack and queue interview patterns".

- **Day 2 – Coding (Intro Trees)**  
  Focus/Practice: DFS (preorder, inorder, postorder), BFS; 1–2 problems (Max Depth of Binary Tree, Same Tree, Level Order Traversal).  
  Resources: NeetCode "Binary Tree" basics video; a primer on binary tree traversals.

- **Day 3 – Concurrency (Android)**  
  Focus/Practice: coroutines, structured concurrency, Dispatchers, main-safety, cancellation; short note on combining network + DB with coroutines.  
  Resources: Android docs "Kotlin coroutines on Android"; "Improve app performance with Kotlin coroutines".

- **Day 4 – Concurrency (iOS)**  
  Focus/Practice: GCD, OperationQueue, async/await; comparison with coroutines (5–10 bullets).  
  Resources: WWDC "Meet async/await in Swift"; optionally "Embracing Swift concurrency".

- **Day 5 – AI Concepts (LLM Basics)**  
  Focus/Practice: tokens, temperature, context window, hallucination; write a 1-page explanation as if teaching a junior.  
  Resources: "Large language models, explained with a minimum of math and jargon" (understandingai.org); a short overview article on LLMs from a reputable tech blog.

- **Day 6 – Review (optional)**  
  Focus/Practice: summarize concurrency pitfalls and patterns on Android/iOS; answer 5 AI-generated concurrency interview questions aloud.  
  Resources: your notes + AI assistant to generate questions.

---

## Week 4 – Trees, Linked Lists & Caching / Offline Basics
**Goal:** Strengthen tree and linked-list skills; understand caching and offline patterns for mobile apps.

- **Day 1 – Coding (Trees – Medium)**  
  Focus/Practice: 1 medium tree problem (e.g., symmetric tree, path sum) with full verbal explanation.  
  Resources: NeetCode medium tree problems; any article on common binary tree patterns.

- **Day 2 – Coding (Linked Lists)**  
  Focus/Practice: reverse list, middle of list, detect cycle; 1–2 problems.  
  Resources: NeetCode "Linked List" playlist; a short blog on pointer manipulation pitfalls.

- **Day 3 – System Design (Caching)**  
  Focus/Practice: client vs server cache, cache invalidation, HTTP cache headers, LRU cache, basic Redis-style cache concepts.  
  Resources: a "Caching strategies" article (e.g., from Cloudflare/Akamai blogs); a short explainer on LRU cache.

- **Day 4 – Mobile Offline-First Design**  
  Focus/Practice: design a simple offline-first feature using local DB + sync (Android Room / iOS Core Data or equivalent).  
  Resources: Android docs on Room and offline; iOS docs or a Medium article on Core Data/SQLite offline patterns.

- **Day 5 – AI Product Thinking (Spec Writing)**  
  Focus/Practice: draft a 1–2 page spec for a small AI-powered mobile feature (problem, users, flows, success metrics).  
  Resources: any product-spec/PRD template article; blog posts on designing AI features (e.g., "LLM product design" posts).

- **Day 6 – Review (optional)**  
  Focus/Practice: refine your offline design and AI feature spec using AI feedback; list tradeoffs (latency, consistency, UX).  
  Resources: your spec + AI assistant as reviewer.

---

## Week 5 – Binary Search, Sorting & Intro System Design
**Goal:** Master binary search patterns; connect sorting/intervals to real system design problems.

- **Day 1 – Coding (Binary Search Variants)**  
  Focus/Practice: classic binary search, first/last occurrence, rotated array search.  
  Resources: NeetCode "Binary Search" video; an article on "binary search on answer" patterns.

- **Day 2 – Coding (Sorting / Intervals)**  
  Focus/Practice: 1–2 interval or sorting problems (Merge Intervals, Meeting Rooms, Top-K Elements).  
  Resources: NeetCode "Intervals" and "Heaps" videos; a short blog on interval scheduling problems.

- **Day 3 – System Design (News/Activity Feed)**  
  Focus/Practice: high-level design (requirements, APIs, data model, fan-out, caching).  
  Resources: ByteByteGo or similar "design news feed" video; any blog post breaking down feed architecture.

- **Day 4 – Mobile Design (Feed Client Architecture)**  
  Focus/Practice: client architecture for feed (pagination, caching, error states, loading UX, offline behavior).  
  Resources: Android paging library overview; any article on implementing infinite scroll/pagination on iOS.

- **Day 5 – AI/Architecture (AI Feature Architecture)**  
  Focus/Practice: outline architecture for your AI feature (client ↔ backend ↔ AI API; latency handling, error fallback, token limits).  
  Resources: OpenAI or similar API quickstart docs; an article on "LLM app architecture" (RAG vs direct calls).

- **Day 6 – Review (optional)**  
  Focus/Practice: run a 45–60 min mock coding session on binary search or intervals; spend 15–20 min reviewing your feed design.  
  Resources: your notes + any mock interview platform or AI interviewer.

---

## Week 6 – Dynamic Programming Intro & End-to-End Design Practice
**Goal:** Get basic DP comfort; practice complete designs combining mobile, backend and AI thinking.

- **Day 1 – Coding (Intro DP – 1D)**  
  Focus/Practice: 2 easy DP problems (Climbing Stairs, House Robber); write recurrence relations and bottom-up solutions.  
  Resources: NeetCode "1D Dynamic Programming" video; a beginner DP article (e.g., "DP for beginners" on Medium/LeetCode).

- **Day 2 – Coding (Grid DP)**  
  Focus/Practice: 1 grid-based DP problem (Unique Paths, Min Path Sum); explain thought process out loud.  
  Resources: NeetCode "2D Dynamic Programming" video; any blog explaining grid DP patterns.

- **Day 3 – System Design (Chat/Messaging)**  
  Focus/Practice: design a chat or messaging system (requirements, APIs, data model, delivery guarantees, read receipts).  
  Resources: ByteByteGo or similar "design chat system" video; a text-based walkthrough of chat architecture.

- **Day 4 – Mobile + AI Integration**  
  Focus/Practice: integrate your AI feature conceptually into a chat/feed system (e.g., smart replies, summarization, moderation).  
  Resources: articles on "AI in messaging apps" or "smart reply" systems; any case study of AI in consumer apps.

- **Day 5 – Mock Interview Day**  
  Focus/Practice: 45–60 min timed coding (mixed topic) + 30 min mini design (feed or chat); note gaps to target next month.  
  Resources: use AI or a friend as interviewer; any mock interview platform.

- **Day 6 – Consolidation (optional)**  
  Focus/Practice: review all Week 1–6 notes; refine your personal roadmap for months 3–4 based on what felt weak (coding topic, system design area, mobile detail, or AI).  
  Resources: your notes + AI assistant to help prioritize next steps.
