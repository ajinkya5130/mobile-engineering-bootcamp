# 6-Week Interview Prep Plan for Senior Mobile Engineer

This plan assumes 60–90 minutes per day, ~5–6 days per week, and is focused on:
- Coding/DSA
- System & architecture design
- Mobile (Android/iOS) depth
- AI/ML literacy and one small AI-powered feature
- Behavioral & leadership prep

## Week 1 – Foundations & Setup
**Goal:** Re-establish coding habits, refresh big-O and basic mobile concepts, set up tools.

**Daily plan (approx 60–90 min/day)**
- **Day 1 – Coding (Arrays/Strings + Big-O)**  
  - Topics: time/space complexity, arrays, strings.  
  - Problems: 1–2 easy LeetCode-style array/string questions.  
  - Suggested resources:  
    - Video: "NeetCode 150 – Arrays & Hashing (intro video)" – YouTube playlist: https://www.youtube.com/playlist?list=PL_97vI-C8EX87glwX2xcMfFZTCinDEm8n  
    - Article: Any "Big-O Notation for Coding Interviews" primer (pick one concise article and skim).

- **Day 2 – System/CS (Big-O + HTTP basics)**  
  - Topics: asymptotic complexity; HTTP methods, status codes, request/response lifecycle, latency vs throughput.  
  - Suggested resources:  
    - Article: MDN – "An overview of HTTP" (search: *MDN Overview of HTTP*).  
    - Video: Any 10–20 min "HTTP basics" explainer on YouTube (choose one, watch at 1.25x–1.5x).

- **Day 3 – Mobile (Lifecycles & App States)**  
  - Topics: Android Activity/Fragment lifecycle, process death; iOS UIViewController & app state transitions (foreground/background).  
  - Practice: write 5–10 interview-style Q&A on edge cases (rotation, kill & restore, background tasks).  
  - Suggested resources:  
    - Android doc: "Understand the activity lifecycle" (developer.android.com).  
    - Apple doc: "Managing your app’s life cycle" (developer.apple.com).

- **Day 4 – AI as Tool (Prompting Basics)**  
  - Topics: how to ask AI to review code, explain concepts, create test cases.  
  - Practice: take yesterday’s lifecycle Q&A and ask AI to critique/improve them.  
  - Suggested resources:  
    - Article: "Large language models, explained with a minimum of math and jargon" – https://www.understandingai.org/p/large-language-models-explained-with (skim for intuition).  
    - Exercise: write 3–5 prompts you will reuse (for code review, explanation, test generation).

- **Day 5 – Coding + Behavioral**  
  - Coding: 1 easy–medium problem (arrays/strings or hashing) with a 30–40 min timer.  
  - Behavioral: draft 1 STAR story about your biggest project/impact.  
  - Suggested resources:  
    - Coding: pick any problem from the "Arrays & Hashing" section of NeetCode 150.  
    - Behavioral: read a short article on STAR format for behavioral interviews (any reputable career blog).

- **Day 6 – Review (optional)**  
  - Revisit missed/flagged problems, summarize Week 1 learnings in 10–15 bullet points.  
  - Ask AI to quiz you on HTTP and lifecycles for 10–15 min.

## Week 2 – Hashing, Two Pointers & Networking Basics
**Goal:** Get comfortable with hash maps/sets and two-pointer patterns; solidify networking fundamentals.

**Daily plan**
- **Day 1 – Coding (Hash Maps/Sets)**  
  - Topics: frequency maps, de-duplication, lookups.  
  - Practice: 2 easy/low-medium hash map/set problems (e.g., Contains Duplicate, Valid Anagram, Two Sum).  
  - Suggested resources:  
    - Reference list: NeetCode 150 – Arrays & Hashing (same playlist as Week 1, focus on first 3–4 problems).  

- **Day 2 – Coding (Two Pointers / Sliding Window)**  
  - Topics: left/right pointers, shrinking/expanding window, subarray/substring problems.  
  - Practice: 1–2 problems like "Valid Palindrome", "3Sum" (two pointers) or a basic sliding-window substring problem.  
  - Suggested resources:  
    - Video: search "NeetCode – Two Pointers" on YouTube and watch the core explanation.  

- **Day 3 – System/Mobile (Networking Fundamentals)**  
  - Topics: REST design basics, status codes, idempotency, error categories; timeouts and retries.  
  - Mobile focus: how Retrofit/OKHttp or URLSession fits in; where you handle errors and retries.  
  - Suggested resources:  
    - Article: Any concise "REST API design best practices" guide.  
    - Docs: Retrofit or URLSession getting-started page (whichever you use more at work).

- **Day 4 – Mobile Architecture (Networking Layer)**  
  - Output: sketch your ideal networking layer for Android & iOS (API client, interceptors/middleware, repositories, error mapping).  
  - Suggested resources:  
    - Android: "Guide to app architecture" – developer.android.com (for repository pattern ideas).  
    - iOS: search for a short article on "MVVM networking with URLSession" (pick one compatible with your style).

- **Day 5 – AI/Behavioral (Networking + STAR)**  
  - Activity: show your networking-layer sketch to AI and ask for critique and suggestions (error handling, retries, offline).  
  - Behavioral: refine 1 STAR story about a production networking or reliability issue you handled.  
  - Suggested resources:  
    - Example: blog posts about "postmortems" or "incident reviews" to see how to structure such stories.

- **Day 6 – Review (optional)**  
  - Create flashcards for HTTP methods, common status codes, and typical mobile networking pitfalls.  
  - Re-solve 1–2 earlier hash map/two-pointer problems from memory.

## Week 3 – Stacks, Queues, Trees & Concurrency Basics
**Goal:** Learn stack/queue patterns and basic tree traversals; connect to concurrency and async in mobile.

**Daily plan**
- **Day 1 – Coding (Stacks/Queues)**  
  - Topics: stack-based parsing, min-stack, queue via stacks.  
  - Practice: 2 problems (e.g., Valid Parentheses, Min Stack, Implement Queue using Stacks).  
  - Suggested resources:  
    - Video: search "NeetCode – Stack" or any 10–20 min stack/queue patterns video.

- **Day 2 – Coding (Intro Trees)**  
  - Topics: DFS (preorder, inorder, postorder), BFS level order.  
  - Practice: 1–2 simple tree problems (max depth, same tree, level-order traversal).  
  - Suggested resources:  
    - Video: NeetCode "Binary Tree" basics or equivalent YouTube explanation.

- **Day 3 – Concurrency (Android)**  
  - Topics: coroutines, structured concurrency, Dispatchers, main-safety, cancellation.  
  - Practice: write a short note on how you’d structure network + database work with coroutines.  
  - Suggested resources:  
    - Doc: "Kotlin coroutines on Android" – https://developer.android.com/kotlin/coroutines  
    - Follow-up: "Improve app performance with Kotlin coroutines" – developer.android.com.

- **Day 4 – Concurrency (iOS)**  
  - Topics: GCD, OperationQueue, async/await; how Swift concurrency compares to coroutines.  
  - Practice: 5–10 bullet comparison between coroutines and Swift async/await.  
  - Suggested resources:  
    - Video: "Meet async/await in Swift" – WWDC21: https://developer.apple.com/videos/play/wwdc2021/10132/  
    - Optionally: "Embracing Swift concurrency" – newer WWDC session.

- **Day 5 – AI Concepts (LLM Basics)**  
  - Topics: tokens, temperature, context window, hallucination.  
  - Practice: write your own 1-page explanation of LLMs as if teaching a junior engineer.  
  - Suggested resources:  
    - Article: "Large language models, explained with a minimum of math and jargon" – https://www.understandingai.org/p/large-language-models-explained-with

- **Day 6 – Review (optional)**  
  - Summarize concurrency pitfalls on Android/iOS and how you’d answer interview questions about them.  
  - Ask AI to generate 5 concurrency interview questions and practice answering aloud.

## Week 4 – Trees, Linked Lists & Caching / Offline Basics
**Goal:** Strengthen tree and linked-list skills; understand caching and offline patterns for mobile.

**Daily plan**
- **Day 1 – Coding (Trees – Medium)**  
  - Topics: tree recursion patterns, bottom-up vs top-down solutions.  
  - Practice: 1 medium tree problem (e.g., max depth, symmetric tree, path sum) with full verbal explanation.  
  - Suggested resources:  
    - Video: NeetCode "Trees" / "Binary Tree Level Order Traversal" (YouTube).  

- **Day 2 – Coding (Linked Lists)**  
  - Topics: pointer manipulation, fast/slow pointers, in-place reversal.  
  - Practice: 1–2 linked-list problems (reverse list, middle of list, detect cycle).  
  - Suggested resources:  
    - Video: NeetCode "Linked List" basics (YouTube).  

- **Day 3 – System Design (Caching Fundamentals)**  
  - Topics: client vs server cache, HTTP cache headers (ETag, Cache-Control), in-memory cache, Redis (conceptual).  
  - Practice: sketch a small diagram of a service using Redis cache in front of a database.  
  - Suggested resources:  
    - Video: ByteByteGo "System Design Fundamentals" playlist – https://www.youtube.com/playlist?list=PL5KHRSm97CNHPPBr9Dwwlr8bWQhmAVc-M (watch a caching-focused episode).  
    - Article: introductory "What is Redis?" page on redis.io.

- **Day 4 – Mobile Offline (Android & iOS)**  
  - Topics: local persistence (Room/Core Data), sync strategies (last-write-wins, conflict resolution), background sync.  
  - Practice: design a simple offline-first feature for a list screen (local DB + periodic sync) and write key flows.  
  - Suggested resources:  
    - Android: "Save data in a local database" (Room) – developer.android.com.  
    - iOS: Apple docs or a short Core Data intro article (pick one).

- **Day 5 – AI Product Thinking (Feature Spec)**  
  - Activity: draft a 1–2 page spec for a small AI-powered mobile feature (problem, users, flows, success metrics).  
  - Focus: why AI is needed vs rule-based logic; where the model is called (client vs backend).  
  - Suggested resources:  
    - Read 1–2 product case studies of AI features (e.g., blog posts on "AI writing assistant", "AI summarization" apps).

- **Day 6 – Review (optional)**  
  - Refine your offline design and AI feature spec using AI feedback (ask for risks, edge cases, alternatives).  
  - Re-solve 1 tree and 1 linked-list problem you found hardest this week.

## Week 5 – Binary Search, Sorting & Intro System Design
**Goal:** Master binary search patterns; connect sorting/intervals to real system design problems.

**Daily plan**
- **Day 1 – Coding (Binary Search Patterns)**  
  - Topics: standard binary search, first/last occurrence, binary search on answer, rotated sorted array.  
  - Practice: 2 binary search problems from NeetCode or LeetCode.  
  - Suggested resources:  
    - Video: NeetCode "Binary Search" (YouTube).

- **Day 2 – Coding (Sorting & Intervals)**  
  - Topics: sorting by custom keys, merging intervals, sweep line idea.  
  - Practice: 1–2 problems (merge intervals, meeting rooms, non-overlapping intervals).  
  - Suggested resources:  
    - Video: NeetCode "Intervals" (YouTube) or similar explanation.

- **Day 3 – System Design (News/Activity Feed)**  
  - Topics: requirements, API design, data model (posts, users, follows), caching and pagination.  
  - Practice: design a simple "news feed" or "activity feed" end-to-end (high-level backend + persistence).  
  - Suggested resources:  
    - Video: search "System Design: News Feed" on YouTube (ByteByteGo or similar) and watch one full talk.  

- **Day 4 – Mobile Design (Feed Client Architecture)**  
  - Topics: pagination strategies (page vs cursor), caching, loading states, error handling, pull-to-refresh.  
  - Practice: draw the architecture of your mobile feed client (view, view model, repository, cache, network).  
  - Suggested resources:  
    - Android: "Guide to app architecture" (for MVVM/repository patterns).  
    - iOS: any MVVM + networking tutorial that covers pagination.

- **Day 5 – AI/Architecture (AI Feature Architecture)**  
  - Activity: outline architecture for your AI feature: client ↔ backend ↔ AI API, auth, rate limiting, logging.  
  - Topics: where to place prompts, where to enforce safety checks, how to handle latency/failures.  
  - Suggested resources:  
    - Article: a short blog on "building with LLM APIs" (OpenAI/Anthropic/other provider tech blog).  

- **Day 6 – Review (optional)**  
  - Run a 45–60 min mock coding session (mix of binary search + intervals).  
  - Spend 15–20 min reviewing your feed design and AI architecture; note 3 improvements.

## Week 6 – Dynamic Programming Intro & End-to-End Design Practice
**Goal:** Get basic DP comfort; practice complete designs that combine mobile, backend and AI thinking.

**Daily plan**
- **Day 1 – Coding (DP Basics)**  
  - Topics: overlapping subproblems, optimal substructure, bottom-up vs top-down memoization.  
  - Practice: 2 easy DP problems (climbing stairs, house robber) and write down recurrence relations and state definitions.  
  - Suggested resources:  
    - Video: NeetCode "Dynamic Programming for Beginners" or equivalent (YouTube).

- **Day 2 – Coding (Grid DP)**  
  - Topics: 2D DP, transitions, boundaries.  
  - Practice: 1 grid-based DP (unique paths, min path sum) and explain your thought process aloud.  
  - Suggested resources:  
    - Any YouTube video explaining "Unique Paths DP" step-by-step.

- **Day 3 – System Design (Chat/Messaging)**  
  - Topics: requirements, APIs, data model (users, conversations, messages), real-time delivery basics.  
  - Practice: design a chat or messaging system at a high level (diagram + written notes).  
  - Suggested resources:  
    - Video: search "System Design: Chat Application" or "WhatsApp system design" on YouTube and watch one talk.

- **Day 4 – Mobile + AI (Integration)**  
  - Topics: where AI enhances chat/feed (summarization, smart replies, moderation), latency handling on mobile.  
  - Practice: extend your chat or feed design to include your AI feature, explicitly showing request/response flows.  
  - Suggested resources:  
    - Blog posts or talks about "AI features in messaging apps" or "smart reply" systems (choose one and skim).

- **Day 5 – Mock Interview Day**  
  - Activity: 45–60 min timed coding session (pick a medium problem from any earlier week) + 30 min mini system design (feed or chat).  
  - After: write down gaps you noticed (communication, speed, missing edge cases) and 3 concrete actions for next month.

- **Day 6 – Consolidation (optional)**  
  - Review all Week 1–6 notes and update your personal roadmap for Months 3–4 (what to double down on, what to add).  
  - Ask AI to help you cluster your weaknesses into themes (coding patterns, system design topics, mobile gaps).

## Week 7 – Medium Arrays/Strings & Mobile Architecture (Start of Months 3–4)
**Goal:** Get comfortable with medium-level array/string problems and solidify app architecture thinking.

**Daily plan**
- **Day 1 – Coding (Medium Arrays/Hashing)**  
  - Topics: applying hash maps/sets in medium problems (grouping, indexing).  
  - Practice: 1 medium array/hashmap problem (e.g., Group Anagrams, Top K Frequent Elements).  
  - Suggested resources:  
    - Video: NeetCode on "Group Anagrams" / "Top K Frequent Elements" (YouTube).

- **Day 2 – Coding (Medium Strings/Sliding Window)**  
  - Topics: substring windows, variable-sized sliding window, frequency maps.  
  - Practice: 1 medium sliding-window problem (e.g., Longest Substring Without Repeating Characters, Minimum Window Substring if you feel ready).  
  - Suggested resources:  
    - Video: NeetCode "Sliding Window" overview.

- **Day 3 – Mobile Architecture (MVVM + Clean Review)**  
  - Topics: presentation/domain/data layers, use cases, repository boundaries.  
  - Practice: draw your ideal MVVM + Clean architecture for a multi-screen app, for both Android and iOS.  
  - Suggested resources:  
    - Android: "Guide to app architecture" – developer.android.com.  
    - iOS: a short article on "MVVM in iOS" (choose one modern Swift-based resource).

- **Day 4 – Modularization (Android & iOS)**  
  - Topics: feature modules, core modules, shared UI, build times, isolation.  
  - Practice: outline how you’d split a medium-sized app into modules and why (e.g., auth, feed, profile, core).  
  - Suggested resources:  
    - Search: "Android app modularization" and skim a reputable blog post.  
    - For iOS: search for "Modular iOS architecture" or "iOS frameworks and Swift packages".

- **Day 5 – AI Feature: Data & APIs**  
  - Topics: what data your AI feature needs (user input, context), request/response schema.  
  - Practice: define the JSON request/response for your AI backend endpoint and how the mobile app will call it.  
  - Suggested resources:  
    - Blog: any "building an app with LLM APIs" article (OpenAI/Anthropic/other provider).

- **Day 6 – Review (optional)**  
  - Re-solve 1 medium array/string problem you struggled with.  
  - Refine your MVVM + Clean + modularization diagrams; ask AI to critique tradeoffs.

## Week 8 – Graphs Basics, DI & Reliability
**Goal:** Learn graph basics, dependency injection patterns, and think about reliability.

**Daily plan**
- **Day 1 – Coding (Graph Basics – BFS/DFS)**  
  - Topics: adjacency list, BFS vs DFS, visited sets.  
  - Practice: 1 graph traversal problem (e.g., Number of Islands, Clone Graph – start with the easier of the two).  
  - Suggested resources:  
    - Video: NeetCode "Graphs" intro (YouTube).

- **Day 2 – Coding (More Graphs)**  
  - Topics: connected components, simple path finding.  
  - Practice: 1 more graph problem of a different flavor (grid-based vs general graph).  
  - Suggested resources:  
    - Any follow-up NeetCode graph video (e.g., "Number of Islands").

- **Day 3 – Dependency Injection (Android)**  
  - Topics: DI concepts, Hilt/Koin/Dagger basics, testability.  
  - Practice: sketch how you’d wire up DI in a new Android project for networking + repositories.  
  - Suggested resources:  
    - Android doc: "Dependency injection" (Hilt) – developer.android.com.

- **Day 4 – Dependency Management (iOS)**  
  - Topics: lightweight DI in Swift (protocols, initializers), frameworks/SPM, testability.  
  - Practice: outline how you’d avoid singletons and keep view models easily testable.  
  - Suggested resources:  
    - Search: "Dependency Injection in Swift" and read a concise tutorial.

- **Day 5 – System Design (Reliability & Timeouts)**  
  - Topics: retries, timeouts, idempotency, circuit breakers.  
  - Practice: extend any earlier API design with retry & timeout strategy and describe client-side behavior.  
  - Suggested resources:  
    - ByteByteGo or similar system design video on "retries and timeouts" or "resilience patterns".

- **Day 6 – Review (optional)**  
  - Summarize how you’d explain DI and reliability strategies in an interview (5–10 bullets each).  
  - Ask AI to generate 3 graph problems and pick 1 to discuss at high level.

## Week 9 – Trees/BSTs, Notifications & Performance
**Goal:** Deepen tree/BST skills; design notification systems; think about mobile performance.

**Daily plan**
- **Day 1 – Coding (Trees/BSTs)**  
  - Topics: BST properties, in-order traversal, search/insert logic.  
  - Practice: 1 BST-focused problem (e.g., Validate BST, Kth Smallest Element in a BST).  
  - Suggested resources:  
    - Video: NeetCode on BST problems.

- **Day 2 – Coding (Tree Recursion Patterns)**  
  - Topics: passing state down/up recursion, global vs local state.  
  - Practice: 1 medium tree problem that requires careful recursion (e.g., Diameter of Binary Tree).  
  - Suggested resources:  
    - Any YouTube explanation of "Diameter of Binary Tree".

- **Day 3 – System Design (Notification Service)**  
  - Topics: push vs in-app notifications, fan-out, scheduling, user preferences.  
  - Practice: design a basic notification delivery system (high-level services, queues, storage).  
  - Suggested resources:  
    - Video: search "System design: notification service" or "push notification system design" on YouTube.

- **Day 4 – Mobile Performance (Android & iOS)**  
  - Topics: app startup, main-thread rules, jank/ANR, Instruments/performance tools.  
  - Practice: write a short case study of a performance problem you’ve solved (or could imagine solving).  
  - Suggested resources:  
    - Android: "Improve app performance" docs (developer.android.com).  
    - iOS: search "WWDC app performance" and watch one focused session.

- **Day 5 – AI Feature: Latency & Error Handling**  
  - Topics: dealing with slow AI responses, retries, fallbacks, timeouts.  
  - Practice: write the error-handling and UX states for your AI feature (loading, retry, degraded mode).  
  - Suggested resources:  
    - Any blog post discussing "LLM latency" or "AI UX best practices".

- **Day 6 – Review (optional)**  
  - Re-solve 1 challenging tree/BST problem.  
  - Review your notification + performance case study; ask AI to challenge your assumptions.

## Week 10 – DP & Backtracking, Storage & Testing
**Goal:** Become more comfortable with DP/backtracking; refine storage design and testing strategies.

**Daily plan**
- **Day 1 – Coding (Medium DP)**  
  - Topics: 1D/2D DP where state design is a bit tricky.  
  - Practice: 1 medium DP problem you haven’t tried yet (e.g., Coin Change, Longest Increasing Subsequence).  
  - Suggested resources:  
    - Video: NeetCode video on the chosen DP problem.

- **Day 2 – Coding (Backtracking)**  
  - Topics: decision trees, subsets/permutations, pruning.  
  - Practice: 1 classic backtracking problem (e.g., Subsets, Permutations, Combination Sum).  
  - Suggested resources:  
    - Video: NeetCode "Backtracking" overview.

- **Day 3 – System Design (Storage & Indexing)**  
  - Topics: SQL vs NoSQL, indexing, basic query patterns.  
  - Practice: pick one earlier system (feed, chat, notifications) and flesh out its data model and indexing strategy.  
  - Suggested resources:  
    - Any "SQL vs NoSQL" high-level article; ByteByteGo video on databases if available.

- **Day 4 – Mobile Testing & CI**  
  - Topics: unit tests, UI tests, snapshot tests, CI pipelines, flaky tests.  
  - Practice: outline a testing strategy for a mobile app with several critical flows; sketch a simple CI pipeline.  
  - Suggested resources:  
    - Android: "Testing apps" overview (developer.android.com).  
    - iOS: Xcode testing documentation or a short XCTest tutorial.

- **Day 5 – AI Feature: Implementation Plan**  
  - Topics: breaking the AI feature into tasks (backend route, model integration, client UI, logging).  
  - Practice: write a small implementation plan (task list) and order it by priority.  
  - Suggested resources:  
    - Any engineering blog post about shipping an AI feature end-to-end.

- **Day 6 – Review (optional)**  
  - Re-solve either a DP or backtracking problem without peeking.  
  - Review your testing & CI plan; ask AI to suggest improvements.

## Week 11 – Heaps, Greedy, Ride-Sharing Design & AI Evaluation
**Goal:** Cover heaps/priority queues and greedy patterns; design a ride-sharing-like system; think about AI evaluation.

**Daily plan**
- **Day 1 – Coding (Heaps/Priority Queues)**  
  - Topics: min-heap, max-heap, top-k problems, scheduling.  
  - Practice: 1–2 heap-based problems (e.g., Kth Largest Element, Task Scheduler).  
  - Suggested resources:  
    - Video: NeetCode "Heap / Priority Queue".

- **Day 2 – Coding (Greedy)**  
  - Topics: sorting + greedy choices, intervals, local vs global optimum.  
  - Practice: 1 greedy/interval problem (e.g., Non-overlapping Intervals, Jump Game if you feel ready).  
  - Suggested resources:  
    - Any NeetCode or similar video on greedy patterns.

- **Day 3 – System Design (Ride-Sharing)**  
  - Topics: matching drivers and riders, pricing, geospatial indexing (conceptual), scalability.  
  - Practice: design a simplified ride-sharing system focusing on core flows and data model.  
  - Suggested resources:  
    - Video: "System Design: Uber / Ride Sharing" (search on YouTube and pick one in-depth talk).

- **Day 4 – AI Evaluation & Metrics**  
  - Topics: offline vs online evaluation, user metrics vs accuracy metrics, guardrails.  
  - Practice: define how you’d evaluate your AI feature’s success and quality (metrics + simple experiment ideas).  
  - Suggested resources:  
    - Blog: any article on "evaluating LLM applications" or "LLM evaluation".

- **Day 5 – Mobile Observability (Logs, Crashes, Analytics)**  
  - Topics: logging strategy, crash collection, analytics events, privacy considerations.  
  - Practice: design the observability plan for your AI feature inside the app.  
  - Suggested resources:  
    - Docs/blogs from your preferred crash/analytics provider (Firebase Crashlytics, Sentry, etc.).

- **Day 6 – Review (optional)**  
  - Re-solve a heap or greedy problem.  
  - Review ride-sharing design and AI evaluation plan; refine based on AI feedback.

## Week 12 – Mixed Practice & Mini Loops (End of Months 3–4)
**Goal:** Run several mini interview loops combining coding, design, and explanation.

**Daily plan**
- **Day 1 – Coding Mixed (Timed)**  
  - Activity: 1 timed medium problem (pick from your weakest topic: trees, graphs, DP, or heaps).  
  - After: write down what slowed you down and how you’d improve.

- **Day 2 – System Design Mini-Round**  
  - Activity: 30–45 min design of any past system (feed, chat, notifications) from scratch without notes.  
  - After: compare with your older notes and see what improved.

- **Day 3 – Mobile Deep Dive**  
  - Activity: pick a topic (offline, performance, concurrency, modularization) and write a 1-page "deep dive" note you could almost present as a tech talk.  
  - Resource: revisit official docs or talks for that topic as needed.

- **Day 4 – AI Feature Walkthrough**  
  - Activity: write a narrative explaining your AI feature: problem, solution, architecture, tradeoffs, metrics.  
  - Resource: use your previous specs and evaluation notes; ask AI to help make the narrative crisp.

- **Day 5 – Mock Interview Day (Full)**  
  - Activity: 45–60 min coding + 30–45 min system/mobile design, all timed.  
  - After: create a short retro (what went well, what to fix) and prioritize 3 focus areas for the next phase.

- **Day 6 – Rest/Light Review (optional)**  
  - Light flashcards, no heavy new topics.  
  - Skim your notes to see overall progress since Week 1.

## Week 13 – Targeted Weakness Work (~Start of Months 5–6)
**Goal:** Focus on your personal weak spots identified so far.

**Daily plan (flexible)**
- **Day 1–2 – Coding Gaps**  
  - Pick 2 topics where you feel weakest (e.g., graphs, DP, backtracking) and solve 1 medium problem each day.  
  - Use AI to review your solutions and suggest alternatives.

- **Day 3 – System Design Gap**  
  - Revisit one design you felt least confident about and redesign it from scratch.  
  - Compare with a high-quality YouTube talk on the same system.

- **Day 4 – Mobile Gap**  
  - Choose a weaker mobile topic (e.g., testing, DI, performance) and create an "interview sheet" for it (definitions, examples, pitfalls).  
  - Use docs and 1 short talk/blog as reference.

- **Day 5 – AI Gap**  
  - Identify your weakest AI area (concepts, architecture, evaluation) and spend the full session reading + writing your own summary.  
  - Ask AI to quiz you on it.

- **Day 6 – Review (optional)**  
  - Summarize your top 3 weaknesses now and how you plan to address them.

## Week 14 – Advanced System Design & Scaling
**Goal:** Go deeper on scaling considerations and more complex designs.

**Daily plan**
- **Day 1 – Coding (Choice)**  
  - Pick any non-trivial medium from your weaker area (graphs, DP, or trees) and solve under time pressure.

- **Day 2 – System Design (Scaling Basics)**  
  - Topics: horizontal vs vertical scaling, sharding, replication, CAP tradeoffs at a high level.  
  - Resource: 1 ByteByteGo or equivalent video on system design fundamentals.

- **Day 3 – System Design (Analytics/Logging Pipeline)**  
  - Activity: design a simple analytics/logging pipeline (clients → collectors → storage → dashboards).  
  - Focus: batching, reliability, privacy.

- **Day 4 – System Design (API Gateway & Microservices)**  
  - Topics: API gateway role, service discovery, versioning, backward compatibility.  
  - Practice: update one of your previous designs to use an API gateway and multiple services.

- **Day 5 – Mobile & Scaling**  
  - Topics: feature flags, remote config, gradual rollouts, A/B tests.  
  - Practice: outline how you would roll out your AI feature safely using feature flags and metrics.

- **Day 6 – Review (optional)**  
  - Write 5–10 bullet points summarizing how you’d talk about scalability in a system design interview.

## Week 15 – AI & Product Focus
**Goal:** Turn your AI feature into a strong interview story and deepen your product thinking.

**Daily plan**
- **Day 1 – Coding (Light)**  
  - Solve 1 easier/medium problem just to stay sharp (any pattern).

- **Day 2 – AI Architecture Deep Dive**  
  - Expand your AI architecture doc with more details: error flows, logging, metrics, cost considerations.

- **Day 3 – Product & UX for AI**  
  - Topics: making AI output understandable, user control, avoiding surprises.  
  - Practice: sketch your AI feature’s UI flows with loading, error, and feedback states.

- **Day 4 – AI Risks & Guardrails**  
  - Topics: hallucinations, safety filters, privacy, rate limiting.  
  - Practice: write how you’d mitigate these risks in your feature.

- **Day 5 – Storytelling**  
  - Activity: draft a 5-minute narrative of your AI feature: problem → solution → architecture → impact.  
  - Ask AI to help tighten the story without changing facts.

- **Day 6 – Review (optional)**  
  - Light review of AI notes; rest otherwise.

## Week 16 – Company-Specific Prep
**Goal:** Align your prep with specific target companies and roles.

**Daily plan**
- **Day 1 – Research**  
  - For 1–2 target companies, read about their interview process (coding vs design vs behavioral balance).

- **Day 2 – Coding Focused on Their Style**  
  - Pick problems matching their typical patterns (e.g., more graphs, more arrays) and solve 1–2.

- **Day 3 – System Design Focused on Their Products**  
  - Design a system inspired by one of their public products (e.g., messaging, content feed, marketplace).

- **Day 4 – Behavioral Alignment**  
  - Map your STAR stories to their leadership principles/values; adjust wording and emphasis.

- **Day 5 – AI & Company Fit**  
  - Think how your AI feature skills apply to that company’s products; write a short paragraph you could say in an interview.

- **Day 6 – Review (optional)**  
  - Summarize what each company seems to value most and how you’ll show that.

## Week 17 – Full Mock Loops
**Goal:** Practice full interview days.

**Daily plan (adapt to energy)**
- **Day 1 – Coding Mock**  
  - 1 full 45–60 min coding problem; simulate live interview conditions.

- **Day 2 – System Design Mock**  
  - 45–60 min design session; record yourself if possible and review.

- **Day 3 – Behavioral Mock**  
  - 30–45 min behavioral session answering 5–8 questions aloud.

- **Day 4 – Mixed Round**  
  - 30 min coding + 30 min mini design.

- **Day 5 – Retro**  
  - Review the week’s mocks and write a concrete improvement list for coding, design, behavioral, and AI story.

- **Day 6 – Light (optional)**  
  - Light review or rest.

## Week 18 – Taper & Final Polish
**Goal:** Consolidate, reduce stress, and keep skills sharp.

**Daily plan**
- **Day 1–2 – Light Coding & Design**  
  - 1 shorter/easier problem each day + 15–20 min recollection of a previous system design.

- **Day 3 – Behavioral & AI Story Review**  
  - Rehearse your key STAR stories and AI feature story; focus on clarity and confidence.

- **Day 4 – Notes Cleanup**  
  - Organize your notes into quick-reference pages (coding patterns, design templates, mobile topics, AI points).

- **Day 5 – Rest / Confidence Building**  
  - Only very light review; avoid heavy new learning.

- **Day 6 – Optional Dry Run**  
  - If you have upcoming interviews, do one final short mock (coding or design) and then rest.
