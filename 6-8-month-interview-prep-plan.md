# 6–8 Month Interview Prep Plan for Senior Mobile Engineer
**Focus: Android + KMP/CMP + iOS**

---

## Table of Contents
1. [Overview](#overview)
2. [Time Progression Strategy](#time-progression-strategy)
3. [Problem Types to Cover](#problem-types-to-cover)
4. [Weekly Day-wise Pattern](#weekly-day-wise-pattern)
5. [Months 1–2: Weeks 1–8 Detailed Plan](#months-12-weeks-18-detailed-plan)
6. [Months 3–4: Weeks 9–16 Plan](#months-34-weeks-916-plan)
7. [Months 5–6: Weeks 17–24 Plan](#months-56-weeks-1724-plan)
8. [Months 7–8: Optional Extension](#months-78-optional-extension)
9. [Platform-Specific Topics](#platform-specific-topics)
10. [Tips for Success](#tips-for-success)

---

## Overview

This is a **6–8 month interview preparation plan** designed for Senior Mobile Engineers focusing on:
- **Android** (Kotlin, Coroutines, Jetpack, Compose)
- **KMP/CMP** (Kotlin Multiplatform / Compose Multiplatform)
- **iOS** (Swift, async/await, UIKit/SwiftUI, Combine)

### Key Principles
- **Gradual time increase**: Start with 45 min/day, build up to 2 hours/day
- **6 days per week**: Mon–Sat focused work, Sun for light review/rest
- **Day-wise structure**: Consistent daily pattern for habit formation
- **Incremental difficulty**: Easy → Medium → Mock Interviews

### Study Components
- **DS/Algo (Coding)**: LeetCode-style problems
- **Mobile Topics**: Architecture, concurrency, performance, offline, KMP
- **System Design**: Scalability, mobile-specific designs
- **Behavioral**: STAR stories, leadership examples

---

## Time Progression Strategy

### Months 1–2 (Weeks 1–8): Ease In
- **Mon–Thu**: 45–60 min
- **Fri**: 60–75 min
- **Sat**: 1.5–2 hours
- **Sun**: 0–30 min (optional light review)

### Months 3–4 (Weeks 9–16): Solid Push
- **Mon–Thu**: 1–1.5 hours
- **Fri**: 1.5 hours
- **Sat**: 2–3 hours
- **Sun**: 0.5–1 hour

### Months 5–6 (Weeks 17–24): Interview Simulation
- **Mon–Thu**: 1.5–2 hours
- **Fri**: 1.5–2 hours
- **Sat**: 3–4 hours
- **Sun**: 1–1.5 hours

### Months 7–8 (Optional): Refinement
- Similar to Months 5–6
- Focus on weak areas, company-specific prep, more mocks

---

## Problem Types to Cover

### 1. Arrays & Strings (Easy → Medium)
- Two pointers, prefix sums, rearranging, parsing
- **Target**: 60% easy, 40% medium

### 2. Hash Map / Hash Set (Easy → Medium)
- Frequency counting, deduplication, grouping, O(1) lookups
- **Target**: 50% easy, 50% medium

### 3. Two Pointers & Sliding Window (Medium)
- Subarrays/substrings with properties (length, sum, unique chars)
- **Target**: 20% easy, 80% medium

### 4. Sorting & Binary Search (Medium)
- Classic binary search, binary search on answer, custom comparators
- **Target**: 30% easy, 70% medium

### 5. Linked Lists (Easy → Medium)
- Reverse, middle node, cycle detection, merge lists
- **Target**: 40% easy, 60% medium

### 6. Stacks & Queues (Medium)
- Valid parentheses, next greater element, monotonic stack
- **Target**: 30% easy, 70% medium

### 7. Trees & Graphs (Medium)
- DFS/BFS, tree traversals, graph traversal, shortest path
- **Target**: 25% easy, 75% medium

### 8. Dynamic Programming (Medium)
- 1D DP (climbing stairs, house robber), 2D DP (grid paths, knapsack)
- **Target**: 20% easy, 70% medium, 10% hard

### 9. Recursion & Backtracking (Medium, Optional)
- Permutations, combinations, subsets
- **Target**: Only if time permits

### 10. Math / Bit Manipulation (Optional)
- Parity, subsets, power of two, simple number theory
- **Target**: Low priority unless targeting FAANG hard

---

## Weekly Day-wise Pattern

### Standard Week Structure (applies to all months with time adjustments)

#### Mon–Thu (Core Days)
1. **Coding (DS/Algo)**: Warm-up + 1–2 problems
2. **Mobile Topic**: Architecture / concurrency / performance / KMP

#### Friday
1. **System Design**: Read & sketch designs
2. **Mobile Architecture/Design**: App-level system thinking

#### Saturday (Deep Work)
- Longer coding session (2–4 problems)
- Project work (build features, refactor architecture)

- Mock interviews or full problem sets

#### Sunday
- Rest or light review (notes, flashcards, tough problems)

---

## Months 1–2: Weeks 1–8 Detailed Plan

### Focus Areas (Months 1–2)
- **Coding**: Arrays, strings, hash maps, basic stacks/queues, linked lists, trees intro
- **Mobile**: App lifecycle, navigation, networking, DI, persistence, basic concurrency
- **System Design**: Scalability basics, caching, simple designs

---

### Week 1 – Warm-up (Arrays/Strings, Lifecycles)

**Daily Time**: ~45 min (Sat: 1.5 h)

#### Monday (45 min)
- **Coding (25 min)**: 2 easy array problems
  - Types: Find max/min, compute prefix sums
  - Example: "Given array, return running sum"
- **Mobile – Android (20 min)**: Activity/Fragment lifecycle
  - Read: `onCreate`, `onStart`, `onResume`, `onPause`, `onStop`, `onDestroy`

#### Tuesday (45 min)
- **Coding (25 min)**: 2 easy string problems
  - Types: Reverse string, check palindrome
  - Example: "Check if string is palindrome ignoring non-alphanumerics"
- **Mobile – iOS (20 min)**: UIViewController lifecycle
  - Compare with Android lifecycle

#### Wednesday (45 min)
- **Coding (25 min)**: 1–2 easy array/string mix
  - Types: Merge sorted arrays, remove duplicates in-place
  - Example: "Merge two sorted arrays"
- **Mobile – Android (20 min)**: App launch modes & navigation (back stack)

#### Thursday (45 min)
- **Coding (25 min)**: 2 easy problems
  - Types: Character counting, array manipulation
  - Example: "Move zeros to end keeping order"
- **Mobile – iOS (20 min)**: Navigation controllers, segues, routing

#### Friday (45 min)
- **System Design (25 min)**: Client–server basics
  - Mobile app → API → Database flow
- **Mobile Architecture (20 min)**: MVC, MVP, MVVM, Clean overview

#### Saturday (1.5 h)
- **Coding (45 min)**: 3 easy array/string problems (same topics)
- **Mini Android Project (45 min)**:
  - Create simple app with 1 Activity/Fragment or Compose screen
  - Display list of items from static array

#### Sunday (20–30 min, optional)
- Review notes on array/string tricks (two pointers, prefix sum)
- Lifecycle comparison chart (Android vs iOS)

**Key Problem Types This Week**:
- "Given array, return running sum at each index"
- "Find first non-repeating character in string"
- "Check if string is palindrome"

---

### Week 2 – Hash Maps/Sets & Networking Basics

**Daily Time**: ~50–55 min (Sat: ~1.75 h)

#### Monday (50 min)
- **Coding (30 min)**: 2 easy hash map problems
  - Types: Anagram check, find unique element
  - Example: "Check if two strings are anagrams"
- **Mobile – Android Networking (20 min)**: Retrofit/OkHttp or Ktor basics
  - Read: Basic GET request, JSON parsing

#### Tuesday (50 min)
- **Coding (30 min)**: 1 easy + 1 medium hash map
  - Types: Group anagrams (conceptual)
  - Example: "Group array of strings by anagrams"
- **Mobile – iOS Networking (20 min)**: URLSession, Codable parsing

#### Wednesday (55 min)
- **Coding (30 min)**: 2 hash set problems
  - Types: Detect duplicates, two sum
  - Example: "Find two numbers that sum to target"
- **Mobile – KMP/CMP Intro (25 min)**:
  - What is Kotlin Multiplatform / Compose Multiplatform
  - Shared module vs platform-specific modules
  - Cross-platform architecture decisions: when to share code vs keep platform-specific

#### Thursday (50 min)
- **Coding (30 min)**: Hash map timed practice
  - Re-implement Two Sum in <15 min
- **Mobile – Cross-platform Networking (20 min)**: Ktor client in KMP

#### Friday (50 min)
- **System Design (30 min)**: "Design Weather app backend"
  - API endpoints, data flow to mobile
- **Mobile Architecture (20 min)**: Repository pattern, DTOs, domain models

#### Saturday (1.75 h)
- **Coding (55 min)**: 3–4 easy map/set problems (Two Sum variations)
- **Mini KMP Task (45 min)**:
  - Setup KMP sample project
  - Understand shared module exposing API to Android/iOS

#### Sunday (20–30 min, optional)
- Review hash map patterns: counting, lookup, map vs set
- Networking steps on both platforms

**Key Problem Types This Week**:
- "Determine if one string is permutation of another"
- "Check if array has duplicates"
- "Group anagrams together"

---

### Week 3 – Two Pointers & Sliding Window, Concurrency Intro

**Daily Time**: ~55–60 min (Sat: ~2 h)

#### Monday (65 min)
- **Coding (35 min)**: 1–2 medium two-pointer problems
  - Types: Find pair with sum, container with most water
  - Example: "Find pair with sum closest to target"
- **Mobile – Android Concurrency (20 min)**: Coroutines basics
  - `launch`, `async`, `suspend` functions
- **Mobile – Android Security Intro (10 min)**:
  - Secure storage: EncryptedSharedPreferences
  - ProGuard/R8 basics for code obfuscation

#### Tuesday (65 min)
- **Coding (35 min)**: 1 medium sliding window
  - Types: Longest substring without repeating characters
  - Example: "Longest substring with all unique characters"
- **Mobile – iOS Concurrency (20 min)**: GCD/async-await
  - Main vs background queue, UI updates on main
- **Mobile – iOS Security Intro (10 min)**:
  - Keychain for secure storage
  - App Transport Security (ATS)
  - Basic certificate pinning concepts

#### Wednesday (60 min)
- **Coding (35 min)**: 1 medium sliding window
  - Types: Minimum subarray with sum ≥ target
  - Example: "Smallest subarray with sum ≥ S"
- **Mobile – KMP Coroutines (25 min)**: Shared code using coroutines/Flow

#### Thursday (60 min)
- **Coding (35 min)**: 2 problems mixing windows/pointers (timed)
- **Mobile – CMP UI Basics (25 min)**: Compose Multiplatform / SwiftUI
  - Declarative UIs, state, recomposition

#### Friday (60 min)
- **System Design (30 min)**: "Design a Rate Limiter" or "Design a feed"
- **Mobile Architecture (30 min)**: Where to launch coroutines/async
  - Avoiding leaks, cancellation

#### Saturday (2 h)
- **Coding (75 min)**: 2 medium sliding window problems
  - Re-attempt longest substring + one sum-related
- **Project – Android/iOS (45 min)**:
  - Add network call to mini app
  - Fetch list from public API, display in list view/Compose/SwiftUI

#### Sunday (20–30 min, optional)
- Summary: When to use two pointers vs sliding window
- Basic concurrency pitfalls (blocking main thread, race conditions)

**Key Problem Types This Week**:
- "Longest substring with all unique characters"
- "Minimal subarray with sum ≥ target"
- "Two numbers with given difference in sorted array"

---

### Week 4 – Binary Search & App Architecture

**Daily Time**: ~60–75 min (Sat: ~2.25 h)

#### Monday (65 min)
- **Coding (40 min)**: 1 medium classic binary search
  - Types: Search in sorted array (leftmost/rightmost)
  - Example: "Find first occurrence of target in sorted array"
- **Mobile – Android Architecture (25 min)**: MVVM with ViewModel + LiveData/StateFlow

#### Tuesday (65 min)
- **Coding (40 min)**: 1 binary search on answer
  - Types: Minimize/maximize something
  - Example: "Find minimum ship capacity to ship packages in D days"
- **Mobile – iOS Architecture (25 min)**: MVVM on iOS, ViewModel concepts

#### Wednesday (65 min)
- **Coding (40 min)**: 1–2 easier binary search tasks
  - Types: Search insert position, first bad version
  - Example: "Find position where target should be inserted"
- **Mobile – KMP Architecture (25 min)**: Use cases, interactors, repositories

#### Thursday (65 min)
- **Coding (40 min)**: Timed binary search (implement from memory <15 min)
- **Mobile – Module Boundaries (25 min)**: Sketch module diagram
  - `app-android`, `app-ios`, `shared`, `data`, `domain`

#### Friday (65 min)
- **System Design (35 min)**: "Design a search/auto-complete feature"
- **Mobile Architecture (30 min)**: Search result caching in app architecture

#### Saturday (2.25 h)
- **Coding (85 min)**: 2 medium binary search problems
- **Project – KMP (50 min)**:
  - Add Repository layer in KMP
  - Use case function: read from network, cache to local DB

#### Sunday (20–30 min, optional)
- Review binary search patterns (boundary tracking, overflow)
- Architecture diagram (Android/iOS/KMP)

**Key Problem Types This Week**:
- "Find first/last occurrence of target in sorted array"
- "Split N books among M students minimizing max pages"
- "Find square root using binary search"

---

### Week 5 – Linked Lists & Trees, Offline/Sync

**Daily Time**: ~75–85 min (Sat: ~2.5–3 h)

#### Monday (80 min)
- **Coding (50 min)**: 1 medium linked list
  - Types: Reverse linked list
  - Example: "Reverse a singly linked list"
- **Mobile – Offline Intro (30 min)**: Offline-first strategies
  - Local cache, sync, conflict resolution basics

#### Tuesday (80 min)
- **Coding (50 min)**: 1 medium linked list
  - Types: Detect cycle (Floyd's algorithm)
  - Example: "Detect if linked list has cycle"
- **Mobile – Android Persistence (30 min)**: Room / SQLDelight basics
  - Entity/DAO in KMP

#### Wednesday (80 min)
- **Coding (50 min)**: 1 medium tree traversal
  - Types: Inorder/preorder traversal (recursive)
  - Example: "Return inorder traversal of binary tree"
- **Mobile – iOS Persistence (30 min)**: Core Data basics or local storage

#### Thursday (80 min)
- **Coding (50 min)**: 1 medium tree problem
  - Types: Max depth, check balanced
  - Example: "Find maximum depth of binary tree"
- **Mobile – KMP Offline (30 min)**: SQLDelight in shared module
  - Expose flows to UI

#### Friday (80 min)
- **System Design (40 min)**: "Design offline note-taking app with sync"
- **Mobile Architecture (40 min)**: Local-write → sync → conflict resolution

#### Saturday (2.5–3 h)
- **Coding (100 min)**: 2–3 medium list/tree problems
  - Re-attempt one you struggled with
- **Project – Offline Feature (70 min)**:
  - Add local caching (Room/Core Data/SQLDelight)
  - "Retry sync" button or automatic sync on app start

#### Sunday (30–40 min, optional)
- Review linked list + tree basics
- Write doc about app's offline strategy

**Key Problem Types This Week**:
- "Reverse a singly linked list"
- "Detect cycle and find cycle start"
- "Find maximum depth of binary tree"
- "Check if two binary trees are identical"

---

### Week 6 – Graphs & DP, Performance/Profiling

**Daily Time**: ~80–90 min (Sat: 3 h)

#### Monday (85 min)
- **Coding (55 min)**: 1 medium graph BFS
  - Types: Number of islands (grid BFS/DFS)
  - Example: "Count islands in grid of 1s and 0s"
- **Mobile – Android Performance (30 min)**: Overdraw, layout passes, profiling tools

#### Tuesday (85 min)
- **Coding (55 min)**: 1 medium graph
  - Types: Shortest path in unweighted graph
  - Example: "Find shortest path using BFS"
- **Mobile – iOS Performance (30 min)**: Instruments basics, time profiler, memory graph

#### Wednesday (85 min)
- **Coding (55 min)**: 1 easy/medium DP
  - Types: 1D DP (climbing stairs)
  - Example: "Count ways to climb N stairs with 1 or 2 steps"
- **Mobile – KMP Performance (30 min)**: Bridging shared → platform code costs

#### Thursday (85 min)
- **Coding (55 min)**: 1 easy/medium DP
  - Types: House robber, max non-adjacent sum
  - Example: "Max sum with no adjacent elements"
- **Mobile – Rendering/State (30 min)**: Compose/SwiftUI state management
  - Avoid redundant recompositions

#### Friday (85 min)
- **System Design (45 min)**: "Design a news feed service"
  - Read-heavy system considerations
- **Mobile Architecture (40 min)**: Paginated feed display efficiently

#### Saturday (3 h)
- **Coding (110 min)**:
  - 2 medium graph problems (re-attempt islands)
  - 1 DP problem you struggled on
- **Project – Performance (70 min)**:
  - Use profiler (Android/iOS) to find performance issues
  - Fix at least one (layout, allocations)

#### Sunday (30–40 min, optional)
- Review graph traversal (adjacency list, visited set)
- DP mindset: state, transition, base cases

**Key Problem Types This Week**:
- "Count number of islands in grid"
- "Count ways to climb stairs with 1 or 2 steps"
- "Max sum with no adjacent houses"

---

### Weeks 7–8 – Mixed Review & Deeper Topics

**Daily Time**: ~60–75 min (Sat: ~2.25 h)

#### Week 7 Focus
- **Coding**: More trees (height, balanced check, LCA), stacks/queues
- **Mobile**:
  - Android: Testing basics (unit tests on ViewModels)
  - iOS: Testing ViewModels/Controllers
  - KMP: Shared test code
- **System Design**: "Design Timeline/News Feed" (high-level)

#### Week 8 Focus
- **Coding**: Intro to graphs (BFS/DFS on adjacency list)
- **Mobile**:
  - Android: Analytics & logging (events, crash reporting)
  - iOS: Analytics integration
  - KMP: Shared analytics layer
- **System Design**: Queues/message brokers (concepts)

**Problem Types Weeks 7–8**:
- "Find height of binary tree"
- "Check if binary tree is balanced"
- "Valid parentheses using stack"
- "Next greater element using monotonic stack"

---

## DETAILED DAY-BY-DAY BREAKDOWN: WEEKS 7–24

The following sections provide complete day-by-day details for Weeks 7–24, with increased focus on mock interviews, system design, and interview simulation.

---

### **WEEK 7: Trees Deep Dive & Testing**

**Time Commitment**: ~65–70 min/day (Sat: ~2.25 h)

#### **Monday** (70 min)
- **Coding (40 min)**:
  - Problem 1: "Maximum Depth of Binary Tree" (Easy) - 15 min
  - Problem 2: "Symmetric Tree" (Easy) - 25 min
- **Mobile – Android Testing (30 min)**:
  - JUnit basics, test structure (Given-When-Then)
  - Testing ViewModels with `TestCoroutineDispatcher`
  - Read: MainDispatcher replacement for tests

#### **Tuesday** (70 min)
- **Coding (40 min)**:
  - Problem: "Lowest Common Ancestor of Binary Search Tree" (Medium) - 35 min
  - Focus: Understanding BST properties
- **Mobile – iOS Testing (30 min)**:
  - XCTest fundamentals
  - Testing view controllers, async code
  - `XCTestExpectation` for async operations

#### **Wednesday** (70 min)
- **Coding (40 min)**:
  - Problem: "Validate Binary Search Tree" (Medium) - 35 min
  - Practice in-order traversal approach
- **Mobile – KMP Testing (30 min)**:
  - Common test source sets
  - Expect/actual for platform-specific test utilities
  - Testing shared ViewModels

#### **Thursday** (70 min)
- **Coding (40 min)**:
  - Problem: "Binary Tree Level Order Traversal" (Medium) - 35 min
  - BFS with queue approach
- **Mobile – Mock/Stub Frameworks (30 min)**:
  - Mockito (Android), Mockk for Kotlin
  - OCMock or custom mocks (iOS)
  - Dependency injection for testability

#### **Friday** (75 min)
- **System Design (40 min)**:
  - **Design: "Twitter Timeline/News Feed"**
  - Components: User service, tweet service, timeline service, cache
  - Read vs write patterns (90/10 split)
  - Fan-out on write vs fan-out on read
- **Mobile Architecture (35 min)**:
  - How mobile app consumes timeline API
  - Pagination strategies (cursor-based vs offset)
  - Local caching for offline viewing

#### **Saturday** (2.5 h)
- **Coding (90 min)**:
  - Problem 1: "Path Sum" (Easy) - 20 min
  - Problem 2: "Binary Tree Right Side View" (Medium) - 35 min
  - Problem 3: Re-attempt LCA or Validate BST - 35 min
- **Project (60 min)**:
  - Write unit tests for your mini app
  - Test: ViewModel/Presenter logic
  - Test: Repository layer (mock network/DB)
  - Aim for 70%+ code coverage on business logic

#### **Sunday** (30 min)
- Review tree patterns:
  - DFS (pre/in/post-order) vs BFS (level-order)
  - Recursive vs iterative approaches
  - When to use stack vs queue
- Update problem tracking sheet

---

### **WEEK 8: Stacks/Queues & Analytics**

**Time Commitment**: ~70–75 min/day (Sat: ~2.5 h)

#### **Monday** (75 min)
- **Coding (45 min)**:
  - Problem 1: "Valid Parentheses" (Easy) - 20 min
  - Problem 2: "Min Stack" (Medium) - 25 min
- **Mobile – Android Analytics (30 min)**:
  - Firebase Analytics basics
  - Custom events, user properties
  - Crash reporting with Crashlytics

#### **Tuesday** (75 min)
- **Coding (45 min)**:
  - Problem: "Daily Temperatures" (Medium) - 40 min
  - Monotonic stack pattern
- **Mobile – iOS Analytics (30 min)**:
  - Firebase Analytics on iOS
  - Logging events, screen views
  - Crash reporting integration

#### **Wednesday** (75 min)
- **Coding (45 min)**:
  - Problem: "Next Greater Element I" (Easy) - 35 min
  - Monotonic stack + hash map combination
- **Mobile – KMP Analytics (30 min)**:
  - Shared analytics interface
  - Expect/actual for platform analytics SDKs
  - Centralized event tracking

#### **Thursday** (75 min)
- **Coding (45 min)**:
  - Problem: "Implement Queue using Stacks" (Easy) - 25 min
  - Problem: "Evaluate Reverse Polish Notation" (Medium) - 20 min (partial OK)
- **Mobile – Logging Strategy (30 min)**:
  - Timber (Android), OSLog (iOS)
  - Log levels: debug, info, warning, error
  - Remote logging considerations

#### **Friday** (80 min)
- **System Design (45 min)**:
  - **Design: "Message Queue System"**
  - Components: producers, brokers, consumers
  - Partitioning, replication
  - At-least-once vs exactly-once delivery
- **Mobile Architecture (35 min)**:
  - How mobile apps use queues
  - Background job processing
  - Retry mechanisms, exponential backoff

#### **Saturday** (2.5 h)
- **Coding (100 min)**:
  - Problem 1: "Largest Rectangle in Histogram" (Hard) - 50 min (conceptual understanding OK)
  - Problem 2: "Sliding Window Maximum" (Hard) - 50 min (conceptual understanding OK)
  - Focus: Understanding monotonic stack/deque patterns
- **Project (50 min)**:
  - Add analytics to your app
  - Track: screen views, button clicks, network errors
  - Add crash reporting
  - Test: trigger a crash, verify it appears in dashboard

#### **Sunday** (30 min)
- Review stack/queue patterns:
  - LIFO vs FIFO
  - Monotonic stack (increasing/decreasing)
  - When to use deque
- Reflect on Weeks 7–8 progress


---

### **WEEK 9: Sliding Window + Deep Links**

**Time Commitment**: ~70–80 min/day (Sat: ~2.5 h)

#### **Monday** (75 min)
- **Coding (45 min)**:
  - Problem: "Longest Substring with At Most K Distinct Characters" (Medium) - 40 min
  - Sliding window + hash map
- **Mobile – Android Deep Links (30 min)**:
  - Deep links vs App Links
  - Intent filters, URL schemes
  - Handling deep links in specific screens

#### **Tuesday** (75 min)
- **Coding (45 min)**:
  - Problem: "Maximum Sum of Subarray of Size K" (Easy/Medium) - 30 min
  - Fixed-size sliding window
- **Mobile – iOS Deep Linking (30 min)**:
  - Universal Links vs Custom URL schemes
  - Associated domains
  - Handling links in SceneDelegate/AppDelegate

#### **Wednesday** (80 min)
- **Coding (45 min)**:
  - Problem: "Permutation in String" (Medium) - 40 min
  - Sliding window with character frequency
- **Mobile – KMP Navigation (35 min)**:
  - Decompose library overview
  - Shared navigation logic
  - Passing deep link params to shared code

#### **Thursday** (80 min)
- **Coding (45 min)**:
  - Problem: "Fruit Into Baskets" (Medium) - 40 min
  - Sliding window with at most 2 distinct
- **Mobile – App Startup (35 min)**:
  - Android: App Startup library, ContentProvider initialization
  - Cold start vs warm start vs hot start
  - Lazy initialization strategies

#### **Friday** (90 min)
- **System Design (50 min)**:
  - **Design: "URL Shortener Service"**
  - Requirements: generate short URL, redirect, analytics
  - Hash function vs Base62 encoding
  - Database schema: short_url, long_url, user_id, created_at, clicks
  - Caching strategy (Redis for hot URLs)
  - Rate limiting per user
- **Mobile Architecture (40 min)**:
  - Mobile client for URL shortener
  - QR code generation/scanning
  - Share sheet integration
  - Offline: queue shortening requests

#### **Saturday** (2.75 h)
- **Coding (100 min)**:
  - Problem 1: "Minimum Window Substring" (Hard) - 50 min
  - Problem 2: Re-attempt any sliding window problem - 30 min
  - Problem 3: "Max Consecutive Ones III" (Medium) - 20 min
- **Project (65 min)**:
  - Implement deep link handling
  - Create 2–3 deep link routes (e.g., `/profile/:id`, `/article/:slug`)
  - Test: tap link from browser, app opens to correct screen
  - Handle: app not running, app in background, app in foreground

#### **Sunday** (40 min)
- Review sliding window patterns:
  - Fixed size vs variable size
  - When to expand vs when to shrink
  - HashMap to track window state
- Track weak areas

---

### **WEEK 10: Binary Search on Answer + Clean Architecture**

**Time Commitment**: ~75–85 min/day (Sat: ~2.75 h)

#### **Monday** (80 min)
- **Coding (50 min)**:
  - Problem: "Koko Eating Bananas" (Medium) - 45 min
  - Binary search on answer (eating speed)
- **Mobile – Clean Architecture Layers (30 min)**:
  - Domain layer: entities, use cases
  - Data layer: repositories, data sources
  - Presentation layer: ViewModels, Views
  - Dependency rule: inner layers don't know outer layers

#### **Tuesday** (80 min)
- **Coding (50 min)**:
  - Problem: "Capacity To Ship Packages Within D Days" (Medium) - 45 min
  - Binary search on ship capacity
- **Mobile – Use Cases (30 min)**:
  - Single Responsibility Principle for use cases
  - Example: `GetUserProfileUseCase`, `UpdateUserProfileUseCase`
  - Input/Output models
  - Error handling in use cases

#### **Wednesday** (85 min)
- **Coding (50 min)**:
  - Problem: "Find Minimum in Rotated Sorted Array" (Medium) - 40 min
  - Modified binary search
- **Mobile – Repository Pattern (35 min)**:
  - Abstract repository interfaces in domain
  - Concrete implementations in data layer
  - Combining remote + local data sources
  - Cache invalidation strategies

#### **Thursday** (85 min)
- **Coding (50 min)**:
  - Problem: "Split Array Largest Sum" (Hard) - 45 min (conceptual OK)
  - Binary search on maximum sum
- **Mobile – Dependency Injection (35 min)**:
  - Constructor injection for testability
  - DI frameworks: Hilt (Android), manual DI graph
  - Scopes: singleton, activity, fragment
  - KMP: Koin multiplatform setup

#### **Friday** (95 min)
- **System Design (55 min)**:
  - **Design: "Image Upload & Processing Service"**
  - Upload flow: client → upload service → S3/Cloud Storage
  - Processing: resize, compress, generate thumbnails
  - Queue-based processing (worker pattern)
  - CDN for serving processed images
  - Mobile considerations: compression before upload, progress tracking
- **Mobile Architecture (40 min)**:
  - Image picker integration
  - Upload with multipart form data
  - Progress callbacks, cancellation
  - Retry failed uploads (WorkManager/Background Tasks)

#### **Saturday** (2.75 h)
- **Coding (105 min)**:
  - Problem 1: "Search in Rotated Sorted Array" (Medium) - 35 min
  - Problem 2: "Find Peak Element" (Medium) - 30 min
  - Problem 3: Re-attempt "Capacity to Ship Packages" - 40 min
- **Project (60 min)**:
  - Refactor mini app to Clean Architecture
  - Create domain, data, presentation modules
  - Implement 2–3 use cases
  - Add Hilt/Koin DI

#### **Sunday** (45 min)
- Review binary search patterns:
  - Classic binary search
  - Binary search on answer (min/max feasible value)
  - Modified binary search (rotated arrays, peak)
- Sketch Clean Architecture diagram for your app

---

### **WEEK 11: Dynamic Programming 1D + Offline Strategies**

**Time Commitment**: ~80–90 min/day (Sat: ~3 h)

#### **Monday** (85 min)
- **Coding (55 min)**:
  - Problem 1: "Climbing Stairs" (Easy) - 20 min
  - Problem 2: "House Robber" (Medium) - 35 min
  - Focus: State definition, recurrence relation
- **Mobile – Offline-First Introduction (30 min)**:
  - Definition: app works offline, syncs when online
  - Benefits: better UX, reliability, performance
  - Challenges: conflict resolution, consistency

#### **Tuesday** (85 min)
- **Coding (55 min)**:
  - Problem: "Min Cost Climbing Stairs" (Easy) - 25 min
  - Problem: "House Robber II" (Medium) - 30 min (circular array)
- **Mobile – Cache Strategies (30 min)**:
  - Cache-first, network-first, stale-while-revalidate
  - TTL (time-to-live) for cache entries
  - LRU cache for memory management

#### **Wednesday** (90 min)
- **Coding (55 min)**:
  - Problem: "Maximum Subarray" (Medium) - 30 min (Kadane's algorithm)
  - Problem: "Best Time to Buy and Sell Stock" (Easy) - 25 min
- **Mobile – Sync Strategies (35 min)**:
  - Last-write-wins (simple, risk of data loss)
  - Operational Transform (OT) - complex
  - CRDT (Conflict-free Replicated Data Types) - overview
  - Timestamps, vector clocks

#### **Thursday** (90 min)
- **Coding (55 min)**:
  - Problem: "Coin Change" (Medium) - 50 min
  - Unbounded knapsack pattern
- **Mobile – Conflict Resolution (35 min)**:
  - Detect conflicts (version numbers, timestamps)
  - Resolution strategies:
    - Auto-merge (if non-overlapping fields)
    - User prompt (let user choose)
    - Server-wins / client-wins policies
  - Android: Sync framework overview
  - iOS: CloudKit conflict handling

#### **Friday** (100 min)
- **System Design (60 min)**:
  - **Design: "WhatsApp / Slack Messaging System"**
  - Requirements: 1-on-1 chat, group chat, online status, message delivery
  - Components:
    - WebSocket server for real-time
    - Message service, user service
    - Message queue for offline delivery
    - Database: messages table (sender, receiver, timestamp, status)
  - Read receipts, typing indicators
  - Encryption (end-to-end)
- **Mobile Architecture (40 min)**:
  - WebSocket connection management
  - Local message queue (outbox pattern)
  - Database schema: conversations, messages, users
  - Sync: fetch missed messages on reconnect

#### **Saturday** (3 h)
- **Coding (120 min)**:
  - Problem 1: "Decode Ways" (Medium) - 40 min
  - Problem 2: "Unique Paths" (Medium) - 30 min (2D grid intro)
  - Problem 3: "Jump Game" (Medium) - 30 min
  - Problem 4: Re-attempt "Coin Change" - 20 min
- **Project (60 min)**:
  - Add offline capability to mini app
  - Implement: local DB caching (Room/Core Data/SQLDelight)
  - Implement: write to local DB first, queue for sync
  - Test: airplane mode, create/edit data, go online, verify sync

#### **Sunday** (50 min)
- Review DP 1D patterns:
  - Define state (usually dp[i] = answer for subproblem i)
  - Recurrence relation (how dp[i] relates to previous states)
  - Base cases
  - Bottom-up vs top-down (memoization)
- Write 1-page doc on offline strategy for your app

---

### **WEEK 12: Dynamic Programming 2D + Push Notifications**

**Time Commitment**: ~85–95 min/day (Sat: ~3 h)

#### **Monday** (90 min)
- **Coding (60 min)**:
  - Problem: "Unique Paths II" (Medium) - 35 min (grid with obstacles)
  - Problem: "Minimum Path Sum" (Medium) - 25 min
- **Mobile – Android Push Notifications (30 min)**:
  - FCM (Firebase Cloud Messaging) setup
  - Notification channels (Android 8+)
  - Foreground vs background message handling
  - Deep link from notification

#### **Tuesday** (90 min)
- **Coding (60 min)**:
  - Problem: "Longest Common Subsequence" (Medium) - 55 min
  - Classic 2D DP
- **Mobile – iOS Push Notifications (30 min)**:
  - APNs (Apple Push Notification service) setup
  - Request permissions (UNUserNotificationCenter)
  - Handling notifications in foreground/background
  - Rich notifications, actions

#### **Wednesday** (95 min)
- **Coding (60 min)**:
  - Problem: "Edit Distance" (Hard) - 55 min
  - Levenshtein distance, 2D DP
- **Mobile – KMP Push (35 min)**:
  - Shared notification model
  - Expect/actual for platform push registration
  - Centralized notification handling logic

#### **Thursday** (95 min)
- **Coding (60 min)**:
  - Problem: "0/1 Knapsack" (Medium/Hard) - 55 min
  - Classic DP problem (may need to look up)
- **Mobile – Background Work (35 min)**:
  - Android: WorkManager (one-time, periodic, constraints)
  - iOS: Background Tasks (BGTaskScheduler)
  - Background limits: data refresh, processing
  - Battery optimization considerations

#### **Friday** (105 min)
- **System Design (65 min)**:
  - **Design: "Scalable Push Notification System"**
  - Requirements: send notifications to millions, personalization
  - Components:
    - API to trigger notifications
    - Notification service (fan-out to users)
    - Queue for high throughput
    - Device token registry (user → device tokens)
    - APNs/FCM integration
  - Rate limiting per user/app
  - Analytics: delivery, open rates
- **Mobile Architecture (40 min)**:
  - Token registration flow
  - Handling token refresh
  - Local notification scheduling
  - Notification grouping, summary

#### **Saturday** (3 h)
- **Coding (120 min)**:
  - Problem 1: "Longest Palindromic Substring" (Medium) - 40 min (DP or expand from center)
  - Problem 2: "Longest Increasing Subsequence" (Medium) - 40 min
  - Problem 3: "Partition Equal Subset Sum" (Medium) - 40 min
- **Project (60 min)**:
  - Add push notifications to mini app
  - Implement: device token registration
  - Test: send notification from Firebase/APNs console
  - Test: tap notification, navigate to specific screen
  - Test: foreground notification display

#### **Sunday** (50 min)
- Review DP 2D patterns:
  - 2D state (usually dp[i][j])
  - Grid problems, string comparison problems
  - Space optimization (rolling array)
- Track DP problems solved, identify weaknesses

---

### **WEEK 13: Graph BFS/DFS + Performance Profiling**

**Time Commitment**: ~90–100 min/day (Sat: ~3 h)

#### **Monday** (95 min)
- **Coding (60 min)**:
  - Problem: "Number of Islands" (Medium) - 50 min
  - Grid DFS/BFS
- **Mobile – Android Profiling Intro (35 min)**:
  - Android Studio Profiler overview
  - CPU profiler: method tracing, flame chart
  - Identify hot methods, blocking calls

#### **Tuesday** (95 min)
- **Coding (60 min)**:
  - Problem: "Clone Graph" (Medium) - 50 min
  - DFS/BFS with hash map for visited nodes
- **Mobile – Android Layout Performance (35 min)**:
  - Layout Inspector: view hierarchy depth
  - Overdraw: debug GPU overdraw tool
  - ConstraintLayout vs nested layouts
  - Flatten hierarchies, merge/include tags

#### **Wednesday** (100 min)
- **Coding (60 min)**:
  - Problem: "Course Schedule" (Medium) - 55 min
  - Detect cycle in directed graph (topological sort intro)
- **Mobile – iOS Profiling Intro (40 min)**:
  - Instruments overview
  - Time Profiler: find slow methods, call trees
  - Identify main thread blocking

#### **Thursday** (100 min)
- **Coding (60 min)**:
  - Problem: "Pacific Atlantic Water Flow" (Medium) - 55 min
  - Multi-source BFS/DFS
- **Mobile – iOS Rendering Performance (40 min)**:
  - View hierarchy debugger
  - Instruments: Core Animation instrument
  - Offscreen rendering, layer optimization
  - SwiftUI: avoid expensive recomputations

#### **Friday** (110 min)
- **System Design (65 min)**:
  - **Design: "Uber/Lyft Ride Matching System"**
  - Requirements: match rider with nearby driver, real-time location
  - Components:
    - Location service (receive GPS updates)
    - Matching service (geospatial indexing: QuadTree, Geohash)
    - Notification service (notify driver of ride request)
    - Trip service (manage trip lifecycle)
  - WebSocket for real-time updates
  - Database: riders, drivers, trips, locations
- **Mobile Architecture (45 min)**:
  - Location tracking (foreground/background)
  - Battery-efficient location updates
  - Map rendering (Google Maps SDK, MapKit)
  - Real-time driver location updates (WebSocket/polling)

#### **Saturday** (3 h)
- **Coding (120 min)**:
  - Problem 1: "Surrounded Regions" (Medium) - 40 min
  - Problem 2: "Word Ladder" (Hard) - 50 min (BFS, level-order)
  - Problem 3: Re-attempt "Number of Islands" - 30 min
- **Project (60 min)**:
  - Profile your mini app
  - Android: use CPU profiler, identify 2–3 slow methods
  - iOS: use Time Profiler, identify 2–3 slow methods
  - Fix at least one performance issue:
    - Move heavy work off main thread
    - Reduce layout passes
    - Optimize image loading

#### **Sunday** (50 min)
- Review graph patterns:
  - Adjacency list representation
  - DFS (stack/recursion) vs BFS (queue)
  - Visited set to avoid cycles
  - Multi-source BFS
- Document performance findings

---

### **WEEK 14: Graph Shortest Path + Memory Management**

**Time Commitment**: ~95–105 min/day (Sat: ~3.25 h)

#### **Monday** (100 min)
- **Coding (65 min)**:
  - Problem: "Network Delay Time" (Medium) - 60 min
  - Dijkstra's algorithm (weighted graph shortest path)
- **Mobile – Android Memory Basics (35 min)**:
  - Garbage collection basics
  - Heap vs stack
  - Memory leaks: common causes (static references, inner classes)

#### **Tuesday** (100 min)
- **Coding (65 min)**:
  - Problem: "Cheapest Flights Within K Stops" (Medium) - 60 min
  - BFS with constraints or Bellman-Ford
- **Mobile – Android Memory Profiling (35 min)**:
  - Memory Profiler in Android Studio
  - Heap dump analysis
  - LeakCanary integration
  - Identify leaking activities, fragments

#### **Wednesday** (105 min)
- **Coding (65 min)**:
  - Problem: "Number of Connected Components" (Medium) - 35 min (Union-Find intro)
  - Problem: "Graph Valid Tree" (Medium) - 30 min
- **Mobile – iOS Memory Basics (40 min)**:
  - ARC (Automatic Reference Counting)
  - Strong vs weak vs unowned references
  - Retain cycles: closures capturing self

#### **Thursday** (105 min)
- **Coding (65 min)**:
  - Problem: "Redundant Connection" (Medium) - 60 min (Union-Find)
- **Mobile – iOS Memory Profiling (40 min)**:
  - Instruments: Allocations, Leaks
  - Memory graph debugger (Xcode)
  - Identify retain cycles
  - Fix: [weak self] in closures

#### **Friday** (115 min)
- **System Design (70 min)**:
  - **Design: "Distributed Cache System (Redis-like)"**
  - Requirements: get/set key-value, expiration, high throughput
  - Components:
    - Cache servers (consistent hashing for distribution)
    - LRU eviction policy
    - Replication for availability
    - Write-through vs write-back
  - Sharding strategies
  - Read replicas
- **Mobile Architecture (45 min)**:
  - In-memory caching on mobile (LRU cache)
  - Disk caching (images, API responses)
  - Cache invalidation strategies
  - TTL, versioning

#### **Saturday** (3.25 h)
- **Coding (130 min)**:
  - Problem 1: "Shortest Path in Binary Matrix" (Medium) - 35 min
  - Problem 2: "Word Search" (Medium) - 40 min (backtracking + graph)
  - Problem 3: Re-attempt "Network Delay Time" - 55 min
- **Project (65 min)**:
  - Find and fix memory leaks in mini app
  - Android: add LeakCanary, identify leak, fix
  - iOS: use memory graph, find retain cycle, fix with [weak self]
  - Verify: no leaks after fix

#### **Sunday** (55 min)
- Review advanced graph patterns:
  - Dijkstra's algorithm (priority queue)
  - Union-Find (disjoint sets)
  - When to use BFS vs Dijkstra vs Bellman-Ford
- Memory management checklist (platform-specific)

---

### **WEEK 15: Mixed Problems + State Management**

**Time Commitment**: ~100–110 min/day (Sat: ~3.25 h)

#### **Monday** (105 min)
- **Coding (70 min)**:
  - Problem 1: Revisit hardest DP problem from Week 11–12 - 35 min
  - Problem 2: "Combination Sum" (Medium) - 35 min (backtracking)
- **Mobile – State Management Philosophy (35 min)**:
  - Unidirectional data flow (UDF)
  - State hoisting (lift state up)
  - Single source of truth
  - Read: MVI (Model-View-Intent) pattern overview

#### **Tuesday** (105 min)
- **Coding (70 min)**:
  - Problem 1: Revisit hardest graph problem from Week 13–14 - 35 min
  - Problem 2: "Subsets" (Medium) - 35 min (backtracking)
- **Mobile – Android State (35 min)**:
  - ViewModel + StateFlow for UI state
  - Compose: remember, rememberSaveable
  - State vs events (one-time actions)
  - Avoiding redundant recompositions

#### **Wednesday** (110 min)
- **Coding (70 min)**:
  - Problem: "Generate Parentheses" (Medium) - 40 min (backtracking)
  - Problem: "Letter Combinations of Phone Number" (Medium) - 30 min
- **Mobile – iOS State (40 min)**:
  - SwiftUI: @State, @Binding, @ObservedObject, @EnvironmentObject
  - View updates: avoiding over-subscription
  - Combine: publishers for state changes
  - Coordinator pattern for navigation state

#### **Thursday** (110 min)
- **Coding (70 min)**:
  - Timed practice: 2 medium problems in 70 min (any topics)
  - Focus: explaining approach before coding
- **Mobile – KMP State (40 min)**:
  - Shared ViewModel pattern
  - StateFlow in common code
  - Platform-specific UI bindings (Compose, SwiftUI)
  - Decompose: component-based architecture

#### **Friday** (120 min)
- **System Design (70 min)**:
  - **Design: "Real-time Notification System"**
  - Requirements: push notifications, in-app notifications, email
  - Components:
    - Notification API (create notification)
    - Fan-out service (find target users)
    - Channel services (push, email, SMS, in-app)
    - Notification history/preferences
  - Rate limiting, priority queues
  - User preferences (opt-in/out per channel)
- **Mobile Architecture (50 min)**:
  - In-app notification center
  - Badge counts, notification grouping
  - User notification preferences screen
  - Real-time updates (WebSocket for in-app notifications)

#### **Saturday** (3.25 h)
- **Coding (130 min)**:
  - Mixed problem set: 3–4 medium problems (various topics)
  - Pick from weak areas identified in Sunday reviews
  - Timed: average 30–35 min per problem
- **Project (65 min)**:
  - Refactor app state management
  - Android: centralize state in ViewModel with StateFlow
  - iOS: use @ObservedObject or Combine publishers
  - Ensure: UI reacts to state changes, no redundant updates

#### **Sunday** (60 min)
- Review all problem categories:
  - Which types are you fastest at?
  - Which types still confuse you?
  - Make a list: top 5 weak problem types
- Plan next week's focus based on weaknesses

---

### **WEEK 16: Timed Practice + Modularization**

**Time Commitment**: ~105–115 min/day (Sat: ~3.5 h)

#### **Monday** (110 min)
- **Coding (75 min)**:
  - **Timed Mock Interview**: 2 medium problems in 75 min
  - Simulate: speak out loud, explain approach, code, test
  - Example: 1 array/string problem + 1 tree/graph problem
- **Mobile – Modularization Intro (35 min)**:
  - Why modularize: build speed, team scalability, code ownership
  - Module types: feature, core, shared
  - Dependency graph (acyclic)

#### **Tuesday** (110 min)
- **Coding (75 min)**:
  - **Timed Mock Interview**: 1 easy + 1 medium in 75 min
  - Focus: completing easy quickly, more time for medium
- **Mobile – Android Modularization (35 min)**:
  - Gradle modules (feature modules)
  - Dynamic Feature Delivery (on-demand, conditional)
  - Navigation between feature modules

#### **Wednesday** (115 min)
- **Coding (75 min)**:
  - **Timed Mock Interview**: 1 medium + 1 harder medium in 75 min
  - Push your limits
- **Mobile – iOS Modularization (40 min)**:
  - Swift Package Manager (SPM)
  - Local packages vs remote
  - Framework targets, dynamic vs static libraries
  - Module boundaries, public APIs

#### **Thursday** (115 min)
- **Coding (75 min)**:
  - **Timed Practice**: Revisit 2 problems you struggled with
  - Implement from scratch, under 35 min each
- **Mobile – KMP Modularization (40 min)**:
  - Multi-module KMP setup
  - Shared modules: domain, data, presentation
  - Platform modules: androidApp, iosApp
  - Build configuration (gradle, cocoapods/SPM)

#### **Friday** (125 min)
- **System Design (75 min)**:
  - **Design: "API Gateway for Mobile Apps"**
  - Requirements: single entry point, authentication, rate limiting, versioning
  - Components:
    - Gateway (routing, auth verification, rate limit)
    - Upstream services (user, product, order, etc.)
    - Cache layer (reduce upstream calls)
    - Load balancer
  - API versioning (v1, v2 in path or header)
  - Pagination, filtering standards
  - Error response format (RFC 7807)
- **Mobile Architecture (50 min)**:
  - Retrofit/URLSession configuration for versioned APIs
  - Handling API deprecation
  - Feature flags for gradual rollout
  - Backward compatibility strategies

#### **Saturday** (3.5 h)
- **Coding (140 min)**:
  - **Full Mock Interview Simulation**:
    - 2 problems (1 medium, 1 medium-hard) in 60 min
    - 10 min break
    - 2 more problems (1 easy, 1 medium) in 50 min
    - 20 min: review, write down mistakes
- **Project (70 min)**:
  - Create multi-module structure for mini app
  - Android: separate feature modules (e.g., login, home, profile)
  - iOS: separate SPM modules
  - KMP: separate shared modules (domain, data)
  - Test: build succeeds, navigation works

#### **Sunday** (60 min)
- **Week 9–16 Reflection**:
  - Problems solved: count by difficulty and topic
  - System designs practiced: list all
  - Mobile topics covered: Android, iOS, KMP
  - Identify: top 3 weak areas for Months 5–6
  - Update study plan: allocate more time to weak areas

---

## Months 3–4: Weeks 9–16 Plan

### Focus Areas (Months 3–4)
- **Coding**: Mostly medium problems, introduce DP deeply, more graphs
- **Mobile**: Advanced architecture, testing, multi-module, CI/CD, KMP production
- **System Design**: Real-world designs (URL shortener, chat, ride-sharing)

### Time per Day (Months 3–4)
- **Mon–Thu**: 1–1.25 h
- **Fri**: ~1.5 h
- **Sat**: 2–3 h
- **Sun**: 0.5–1 h review

### Weekly Pattern
- **Mon–Thu**: 40–45 min coding (1–2 medium) + 20–30 min mobile deep dive
- **Fri**: 40–50 min system design + 30–40 min mobile trade-offs
- **Sat**: 1–1.5 h coding (2–3 problems) + 1–1.5 h project work
- **Sun**: Review notebook, update patterns list

---

### Weeks 9–10 Emphasis

#### Coding Topics
- Week 9: Sliding window & two pointers (medium)
- Week 10: Binary search on answer, prefix sums

#### Mobile Topics
- Week 9:
  - Android: Advanced navigation, deep links, app startup optimization
  - iOS: Deep linking, app launch time
  - KMP: Navigation in shared code (Voyager/Decompose)
- Week 10:
  - Clean architecture in detail: layer separation, boundaries
  - Dependency rules, use cases vs repositories

#### System Design
- Week 9: "Design URL shortener" or "Design Rate Limiter"
- Week 10: "Design image upload & processing service"

**Problem Examples**:
- "Longest substring with K distinct characters"
- "Maximum sum subarray of size K"
- "Find minimum in rotated sorted array"

---

### Weeks 11–12 Emphasis

#### Coding Topics
- Week 11: DP basics (1D: Fibonacci, climbing stairs, house robber)
- Week 12: 2D DP (grid paths, unique paths, knapsack concept)

#### Mobile Topics
- Week 11:
  - Offline-first patterns in depth
  - Sync strategies, conflict resolution (last-write-wins, CRDT concepts)
- Week 12:
  - Push notifications (FCM/APNs)
  - Background work limits on each platform
  - WorkManager (Android), Background Tasks (iOS)

#### System Design
- Week 11: "Design chat messaging service" (WhatsApp/Slack style)
- Week 12: Reliability patterns (retries, idempotency, exponential backoff)

**Problem Examples**:
- "Maximum profit from stock prices (one transaction)"
- "Unique paths in M×N grid"
- "0/1 Knapsack problem (conceptual)"

---

### Weeks 13–14 Emphasis

#### Coding Topics
- Week 13: Graphs – BFS/DFS medium problems
- Week 14: Shortest path (Dijkstra idea), union-find concept

#### Mobile Topics
- Week 13:
  - Performance profiling deep dive
  - Tools: Android Profiler, systrace, Instruments, time profiler
  - Finding janky frames, slow methods
- Week 14:
  - Memory management (ARC/GC)
  - Memory leaks, retain cycles
  - Leak detection tools (LeakCanary, Xcode memory graph)

#### System Design
- Week 13: "Design ride-sharing match system" (high-level)
- Week 14: Sharding, partitioning, consistency models (eventual vs strong)

**Problem Examples**:
- "Clone a graph"
- "Course schedule (detect cycle in directed graph)"
- "Network delay time (shortest path)"

---

### Weeks 15–16 Emphasis

#### Coding Topics
- Week 15: Mixed set revisiting weak areas (lists, trees, DP)
- Week 16: Timed sets (1–2 problems in 35–40 min each)

#### Mobile Topics
- Week 15:
  - Complex UI state management
  - State hoisting, unidirectional data flow
  - MVI pattern, Redux-like architectures
- Week 16:
  - Modularization at scale
  - Feature modules, dynamic delivery (Android)
  - Framework targets (iOS), SPM modules

#### System Design
- Week 15: "Design scalable notification system"
- Week 16: API design best practices (versioning, pagination, rate limits)

**Problem Examples**:
- Re-attempt hardest problems from earlier weeks
- Practice explaining solutions out loud (as if in interview)

---

## MONTHS 5–6: WEEKS 17–24 (INTERVIEW SIMULATION MODE)

### **WEEK 17: Mock Coding Interviews + Instagram Feed Design**

**Time Commitment**: ~110–120 min/day (Sat: ~3.5 h)

#### **Monday** (115 min)
- **Mock Coding Interview (75 min)**:
  - Use Pramp, interviewing.io, or friend
  - 1 easy + 1 medium problem
  - Speak out loud entire time
  - Get feedback on: communication, approach, code quality
- **Mobile Story Prep (40 min)**:
  - **STAR Story 1: Performance Issue**
  - Write down:
    - Situation: app had slow startup (5+ seconds)
    - Task: investigate and fix
    - Action: profiled, found blocking DB query on main thread, moved to background
    - Result: startup time reduced to <2 seconds, crash rate dropped
  - Practice delivering in 2–3 minutes

#### **Tuesday** (115 min)
- **Coding Practice (75 min)**:
  - 2 medium problems (topics you're weak at)
  - Focus on: clear variable names, edge cases, testing
- **System Design Reading (40 min)**:
  - Read about **News Feed / Timeline systems**
  - Key concepts: fan-out on write vs read, caching, pagination

#### **Wednesday** (120 min)
- **Mock Coding Interview (75 min)**:
  - Another platform or friend
  - 2 medium problems
  - Ask clarifying questions, discuss trade-offs
- **Mobile Story Prep (45 min)**:
  - **STAR Story 2: Complex Feature Architecture**
  - Write: multi-currency payment system you designed
  - Situation, Task, Action (architecture decisions, trade-offs), Result
  - Practice delivering

#### **Thursday** (120 min)
- **Coding Practice (75 min)**:
  - 1 harder medium or 1 easy hard problem
  - Conceptual understanding OK, focus on patterns
- **Behavioral Prep (45 min)**:
  - Prepare answers for:
    - "Tell me about yourself" (2 min pitch)
    - "Why do you want to work here?" (research target companies)
    - "What's your greatest strength/weakness?"

#### **Friday** (130 min)
- **System Design Mock (75 min)**:
  - **Design: "Instagram Feed"**
  - Do this out loud (record yourself or with friend):
    - Requirements: post photos, follow users, see feed, like/comment
    - Components: user service, post service, feed service, media storage
    - Feed generation: fan-out on write (for most users), fan-out on read (for celebrities)
    - Database: users, posts, follows, likes, comments
    - CDN for images
    - Caching: Redis for hot feeds
    - Pagination: cursor-based
- **Mobile Design (55 min)**:
  - **Design: "Instagram Mobile Architecture"**
  - Modules: authentication, feed, profile, camera, messaging
  - Offline: cache recent feed posts
  - Image upload: compress, background upload with WorkManager
  - Real-time: WebSocket for likes/comments
  - State management: shared ViewModel for feed state

#### **Saturday** (3.5 h)
- **Full Interview Day Simulation (210 min)**:
  - **Round 1 - Coding (60 min)**: 2 problems with friend/platform
  - **Break (15 min)**
  - **Round 2 - System Design (60 min)**: Design Twitter timeline
  - **Break (15 min)**
  - **Round 3 - Mobile Design (45 min)**: Design e-commerce app architecture
  - **Round 4 - Behavioral (15 min)**: Answer 5 behavioral questions
- **Review & Reflection (30 min)**:
  - What went well?
  - What struggled?
  - Action items for next week

#### **Sunday** (75 min)
- Review week:
  - Watch recording of system design mock (if recorded)
  - List mistakes, gaps in knowledge
  - Plan: topics to review next week
- Light coding: 1 easy problem for confidence

---

### **WEEK 18: Mock Interviews + Uber Matching Design**

**Time Commitment**: ~115–125 min/day (Sat: ~3.5 h)

#### **Monday** (120 min)
- **Mock Coding Interview (80 min)**:
  - Platform: interviewing.io or similar
  - 1 medium + 1 harder medium
  - Ask for detailed feedback
- **Mobile Story Prep (40 min)**:
  - **STAR Story 3: Migration**
  - Write: migrated app from Java to Kotlin, or from UIKit to SwiftUI
  - Challenges: team buy-in, incremental migration, testing
  - Result: improved code quality, faster development

#### **Tuesday** (120 min)
- **Coding Practice (80 min)**:
  - Focus on **DP problems** if weak
  - 2–3 medium DP problems
- **System Design Reading (40 min)**:
  - Read about **geospatial indexing**: QuadTree, Geohash
  - Read about **WebSocket** vs **long polling**

#### **Wednesday** (125 min)
- **Mock Coding Interview (80 min)**:
  - Try to get a harder problem
  - Practice: "I don't know" → ask hints → work through
- **Mobile Story Prep (45 min)**:
  - **STAR Story 4: Production Incident**
  - Write: crash affecting 10% of users, debugged via crash logs, fixed race condition
  - Impact: crash-free rate improved from 95% to 99.5%

#### **Thursday** (125 min)
- **Coding Practice (80 min)**:
  - Focus on **graph problems** if weak
  - 2 medium graph problems
- **Behavioral Prep (45 min)**:
  - "Tell me about a time you disagreed with a teammate"
  - "Tell me about a time you failed"
  - "Tell me about a time you had to learn something quickly"

#### **Friday** (135 min)
- **System Design Mock (80 min)**:
  - **Design: "Uber/Lyft Ride Matching"**
  - Out loud or with friend:
    - Requirements: real-time location, match rider with driver, pricing
    - Components: location service, matching service, pricing service, trip service
    - Geospatial indexing (QuadTree for nearby drivers)
    - WebSocket for real-time updates
    - Database: riders, drivers, trips, locations
    - Surge pricing algorithm
- **Mobile Design (55 min)**:
  - **Design: "Ride-Booking Mobile App"**
  - Features: request ride, track driver, in-app messaging, payment
  - Real-time driver location (WebSocket or polling)
  - Map integration: Google Maps SDK, MapKit
  - Background location tracking (with user permission)
  - Offline: queue ride requests, retry when online

#### **Saturday** (3.5 h)
- **Full Interview Day Simulation (210 min)**:
  - **Round 1 - Coding (60 min)**: Different problems
  - **Round 2 - System Design (60 min)**: Design YouTube
  - **Round 3 - Mobile Design (45 min)**: Design video streaming app
  - **Round 4 - Behavioral (30 min)**: 8–10 questions
  - **Reflection (15 min)**

#### **Sunday** (75 min)
- Review:
  - Behavioral answers: were they concise? impactful?
  - System design: any gaps in knowledge?
- Light coding: 2 easy problems

---

### **WEEK 19: Mock Interviews + Notification System Design**

**Time Commitment**: ~120–130 min/day (Sat: ~4 h)

#### **Monday** (125 min)
- **Mock Coding Interview (85 min)**:
  - Platform or friend
  - 2 medium problems (different categories)
- **Mobile Story Prep (40 min)**:
  - **STAR Story 5: Cross-team Collaboration**
  - Write: worked with backend team to design new API contract
  - Challenges: aligning timelines, API versioning
  - Result: smooth rollout, no breaking changes

#### **Tuesday** (125 min)
- **Coding Practice (85 min)**:
  - Mixed set: 1 array, 1 DP, 1 graph problem
- **Company Research (40 min)**:
  - Pick 2 target companies
  - Read their engineering blogs
  - Understand their tech stack, culture

#### **Wednesday** (130 min)
- **Mock Coding Interview (85 min)**:
  - Try for 1 easy + 1 medium + 1 harder medium (if interviewer allows)
- **Mobile Story Prep (45 min)**:
  - **STAR Story 6: Mentoring**
  - Write: mentored junior engineer, helped them ramp up on Compose/SwiftUI
  - Result: they shipped feature independently within 2 months

#### **Thursday** (130 min)
- **Coding Practice (85 min)**:
  - Revisit hardest problems from Weeks 17–18
  - Solve from scratch, timed
- **Behavioral Prep (45 min)**:
  - "Why are you leaving your current job?"
  - "Where do you see yourself in 5 years?"
  - "What motivates you?"

#### **Friday** (140 min)
- **System Design Mock (85 min)**:
  - **Design: "Push Notification System"**
  - Out loud:
    - Requirements: send millions of notifications, personalization, scheduling
    - Components: notification API, fan-out service, queue, APNs/FCM gateway, device registry
    - Database: notifications, devices, user preferences
    - Rate limiting, priority (high priority for OTP, low for marketing)
    - Analytics: sent, delivered, opened
- **Mobile Design (55 min)**:
  - **Design: "Mobile Notification Center"**
  - In-app notification list, badge counts
  - Real-time updates (WebSocket for instant notifications)
  - Notification preferences (per category: transactional, promotional)
  - Rich notifications: images, actions

#### **Saturday** (4 h)
- **Full Interview Day + Company-Specific Prep (240 min)**:
  - **Morning Session (120 min)**:
    - Coding round (60 min)
    - System design round (60 min)
  - **Afternoon Session (120 min)**:
    - Mobile design round (45 min)
    - Behavioral round (30 min)
    - Research specific company (45 min):
      - Read Glassdoor interview experiences
      - Prepare "Why [Company]?" answer
      - Prepare questions to ask interviewer

#### **Sunday** (80 min)
- Review:
  - Count: total mocks completed (coding, system, mobile, behavioral)
  - Feedback themes: common areas for improvement
  - Plan Weeks 20–24: focus areas
- Light review: notes, patterns, no new problems

---

### **WEEK 20: Mock Interviews + Note-Taking Sync Design**

**Time Commitment**: ~125–135 min/day (Sat: ~4 h)

#### **Monday** (130 min)
- **Mock Coding Interview (90 min)**:
  - Longer session, 3 problems if possible
- **Mobile Story Refinement (40 min)**:
  - Review all 6 stories
  - Practice each out loud
  - Time yourself: each should be 2–3 minutes

#### **Tuesday** (130 min)
- **Coding Practice (90 min)**:
  - Focus on **problem-solving speed**
  - 3 medium problems in 90 min (30 min each)
- **Behavioral Prep (40 min)**:
  - Record yourself answering 5 behavioral questions
  - Watch back: filler words? too long? vague?

#### **Wednesday** (135 min)
- **Mock Coding Interview (90 min)**:
  - Another platform/friend
  - Ask for honest feedback on communication
- **Company Research (45 min)**:
  - Research 2 more target companies
  - Understand their products, scale, challenges

#### **Thursday** (135 min)
- **Coding Practice (90 min)**:
  - 2 harder medium or 1 easy hard problem
  - Focus: explaining approach clearly before coding
- **Questions for Interviewer (45 min)**:
  - Prepare 10+ thoughtful questions:
    - About team structure, tech stack, challenges
    - About company culture, growth opportunities
    - Avoid questions with answers on company website

#### **Friday** (145 min)
- **System Design Mock (90 min)**:
  - **Design: "Offline-Capable Note-Taking App with Sync"**
  - Requirements: create/edit notes offline, sync when online, conflict resolution
  - Components:
    - Mobile app (local DB)
    - Sync service (receive changes, merge, send back)
    - Storage (S3/Cloud Storage for attachments)
  - Conflict resolution: operational transform or last-write-wins with version vectors
  - Database: notes, versions, sync_status
  - Efficient sync: delta sync (only changed notes)
- **Mobile Design (55 min)**:
  - **Design: "Note-Taking App Architecture"**
  - Local-first: all edits go to local DB immediately
  - Background sync: detect changes, upload, download, merge
  - Conflict UI: show user if conflict detected
  - Rich text editor: formatting, images, checklists

#### **Saturday** (4 h)
- **Full Interview Day (240 min)**:
  - Simulate full day at company:
    - **9 AM - Coding (60 min)**
    - **10:15 AM - System Design (60 min)**
    - **11:30 AM - Mobile Architecture (45 min)**
    - **12:30 PM - Behavioral (30 min)**
    - **1:15 PM - Reverse Interview (30 min)**: practice asking your questions
    - **2 PM - Reflection (15 min)**

#### **Sunday** (80 min)
- **Weeks 17–20 Reflection**:
  - Total mock interviews: count
  - Feedback summary: what's improved? what still needs work?
  - Confidence level: 1–10 for coding, system design, mobile, behavioral
  - Adjust Weeks 21–24 plan based on confidence gaps

---

### **WEEK 21: Advanced Mocks + Video Streaming Design**

**Time Commitment**: ~130–140 min/day (Sat: ~4 h)

#### **Monday** (135 min)
- **Mock Coding Interview (90 min)**:
  - Request harder problems
  - Practice: partial solution → optimize → handle edge cases
- **Mobile Deep Dive (45 min)**:
  - Review: Android Compose internals (recomposition, side effects)
  - Or: SwiftUI property wrappers deep dive

#### **Tuesday** (135 min)
- **Coding Practice (90 min)**:
  - 3 problems: 1 you've never seen, 2 revisits
- **System Design Reading (45 min)**:
  - Read about **CDN**, **video encoding**, **adaptive bitrate streaming**

#### **Wednesday** (140 min)
- **Mock Coding Interview (90 min)**:
  - Different problem types
- **Mobile Deep Dive (50 min)**:
  - Review: Kotlin Coroutines advanced (channels, select, actors)
  - Or: Swift Concurrency (actors, task groups)

#### **Thursday** (140 min)
- **Coding Practice (90 min)**:
  - Hard problem attempt (conceptual understanding OK)
  - Then 1 medium for confidence
- **Mobile Deep Dive (50 min)**:
  - Review: KMP expect/actual, platform-specific APIs
  - Or: Advanced navigation (nested graphs, deep links)

#### **Friday** (150 min)
- **System Design Mock (95 min)**:
  - **Design: "YouTube / Video Streaming Platform"**
  - Requirements: upload videos, encode, stream, recommendations
  - Components:
    - Upload service → S3/Cloud Storage
    - Encoding service (queue-based, multiple resolutions/formats)
    - CDN for global distribution
    - Streaming service (adaptive bitrate)
    - Metadata service (video info, comments, likes)
    - Recommendation service (ML-based)
  - Database: videos, users, watch_history, comments
- **Mobile Design (55 min)**:
  - **Design: "Video Streaming Mobile App"**
  - Video player: ExoPlayer (Android), AVPlayer (iOS)
  - Adaptive bitrate based on network
  - Offline downloads: background downloads, storage management
  - Picture-in-picture, background playback
  - Prefetching next video in playlist

#### **Saturday** (4 h)
- **Interview Marathon (240 min)**:
  - 4 rounds back-to-back (no long breaks)
  - Coding → System → Mobile → Behavioral
  - Goal: build stamina for real interview days

#### **Sunday** (90 min)
- Review week
- Light coding: 1–2 easy problems
- Self-care: exercise, good meal, rest

---

### **WEEK 22: Company-Specific Prep + E-commerce Design**

**Time Commitment**: ~135–145 min/day (Sat: ~4 h)

#### **Monday** (140 min)
- **Mock Coding Interview - Google Style (90 min)**:
  - Focus on: clean code, optimal solution, complexity analysis
- **Company Prep (50 min)**:
  - Research Google's mobile eng practices
  - Read about their interview process

#### **Tuesday** (140 min)
- **Coding Practice (90 min)**:
  - Google-style problems (algorithms, data structures)
- **Company Prep (50 min)**:
  - Research Meta's mobile eng (React Native, cross-platform)

#### **Wednesday** (145 min)
- **Mock Coding Interview - Meta Style (90 min)**:
  - System design component in coding round
- **Company Prep (55 min)**:
  - Research Apple's interview (design patterns, iOS depth)

#### **Thursday** (145 min)
- **Coding Practice (90 min)**:
  - Apple-style: focus on code quality, design patterns
- **Company Prep (55 min)**:
  - Research Amazon (leadership principles)
  - Prepare behavioral answers aligned with LP

#### **Friday** (155 min)
- **System Design Mock (100 min)**:
  - **Design: "E-commerce Platform (Amazon-like)"**
  - Requirements: browse products, search, cart, checkout, order tracking
  - Components:
    - Product catalog service
    - Search service (Elasticsearch)
    - Cart service (session-based or user-based)
    - Order service
    - Payment service (integration with Stripe/PayPal)
    - Inventory service
  - Database: products, users, orders, inventory
  - Consistency: inventory updates (avoid overselling)
  - Scalability: read-heavy (product catalog), write-heavy (orders during sale)
- **Mobile Design (55 min)**:
  - **Design: "E-commerce Mobile App"**
  - Offline: browse cached products, add to cart locally
  - Checkout flow: multi-step, form validation
  - Payment integration: native SDKs
  - Order tracking: real-time updates (WebSocket/push)
  - Image optimization: lazy loading, caching

#### **Saturday** (4 h)
- **Company-Specific Mock Day (240 min)**:
  - Choose 1 target company
  - Simulate their full interview loop:
    - Research their typical rounds
    - Practice accordingly
  - Example for Google:
    - 2 coding rounds (60 min each)
    - 1 system design (45 min)
    - 1 "Googleyness & Leadership" (45 min)

#### **Sunday** (90 min)
- Reflect on company-specific prep
- Which company feels like best fit?
- Which interview style suits your strengths?

---

### **WEEK 23: Final Weak Areas + Social Network Design**

**Time Commitment**: ~140–150 min/day (Sat: ~4 h)

#### **Monday** (145 min)
- **Mock Coding Interview (95 min)**:
  - Request problems in your weak topic (DP/graph/etc.)
- **Topic Deep Dive (50 min)**:
  - If weak on DP: study DP patterns (Knapsack, LCS, etc.)
  - Or weak topic review

#### **Tuesday** (145 min)
- **Coding Practice (95 min)**:
  - 3–4 problems in weak topic
- **Topic Deep Dive (50 min)**:
  - Continue weak topic study
  - Write summary notes

#### **Wednesday** (150 min)
- **Mock Coding Interview (95 min)**:
  - Mixed topics
- **Mobile Weak Area (55 min)**:
  - If weak on concurrency: deep dive Coroutines/async-await
  - If weak on architecture: re-read Clean Architecture

#### **Thursday** (150 min)
- **Coding Practice (95 min)**:
  - Revisit all hardest problems from past weeks
- **Mobile Weak Area (55 min)**:
  - Continue mobile deep dive
  - Code examples, not just reading

#### **Friday** (160 min)
- **System Design Mock (105 min)**:
  - **Design: "Social Network (Facebook-like)"**
  - Requirements: friend connections, news feed, posts, likes, comments, messaging
  - Components:
    - User service (profile, friends graph)
    - Post service
    - Feed service (fan-out on write/read hybrid)
    - Messaging service
    - Notification service
  - Database: users, friendships (graph DB or adjacency list), posts, likes, comments
  - Scalability: billions of users, high read/write
  - Privacy: friend-only posts, public posts
- **Mobile Design (55 min)**:
  - **Design: "Social Network Mobile App"**
  - News feed: infinite scroll, pagination, real-time updates
  - Posting: photo/video upload, location tagging
  - Messaging: real-time chat (WebSocket)
  - Notifications: push for likes, comments, messages
  - Offline: cache feed, queue posts

#### **Saturday** (4 h)
- **Final Mock Interview Day (240 min)**:
  - Full simulation with all learnings applied
  - Record yourself (video)
  - Get peer feedback if possible
  - Reflection: rate yourself 1–10 on each round

#### **Sunday** (90 min)
- Watch your recorded mock interview
- List: 5 things you did well, 3 things to improve
- Final prep checklist review

---

### **WEEK 24: Polish & Final Prep**

**Time Commitment**: ~120–130 min/day (lighter than previous weeks)

#### **Monday** (125 min)
- **Light Mock Coding (75 min)**:
  - 1 easy + 1 medium (confidence boost)
- **Story Final Polish (50 min)**:
  - Practice all 8–10 behavioral stories
  - Record: should be smooth, concise, impactful

#### **Tuesday** (125 min)
- **Coding Review (75 min)**:
  - Review your pattern notes
  - No new problems, just solidify known patterns
- **System Design Review (50 min)**:
  - Review all designs from Weeks 17–23
  - Make 1-page summaries for each

#### **Wednesday** (130 min)
- **Light Mock Interview (80 min)**:
  - 2 medium problems (familiar patterns)
- **Mobile Review (50 min)**:
  - Review platform-specific topics list
  - Self-quiz: can you explain each topic?

#### **Thursday** (130 min)
- **Final Coding Practice (80 min)**:
  - 2–3 easy problems (build confidence)
- **Questions Review (50 min)**:
  - Review your questions for interviewer
  - Tailor to each target company

#### **Friday** (135 min)
- **Final System Design Review (85 min)**:
  - Pick 3 most common designs
  - Practice each out loud, 20 min each
  - Record yourself
- **Final Mobile Design Review (50 min)**:
  - Pick 2 mobile designs
  - Practice out loud

#### **Saturday** (3 h)
- **Rest & Light Review (180 min)**:
  - Morning: 1–2 easy coding problems (warm-up only)
  - Afternoon: review behavioral stories
  - Evening: relax, no intense studying
  - Prepare logistics:
    - Interview setup (quiet space, good internet, backup device)
    - Professional background for video
    - Water, notepad, pen

#### **Sunday** (Rest Day)
- **No studying**
- Light exercise
- Good sleep
- Mental prep: visualize success, positive mindset
- Review calendar: upcoming interviews, times, companies

---

## Summary of Detailed Weeks 7–24

### Weeks 7–8 (Month 2 End)
- **Coding Topics**: Trees (DFS/BFS), stacks/queues, monotonic stack
- **Mobile Topics**: Testing (JUnit, XCTest), analytics, logging
- **System Design**: Timeline/News Feed, Message Queue
- **Time**: 65–80 min/day

### Weeks 9–12 (Month 3)
- **Coding Topics**: Sliding window, binary search on answer, DP (1D, 2D)
- **Mobile Topics**: Deep links, Clean Architecture, offline strategies, push notifications
- **System Design**: URL shortener, Image service, WhatsApp/Slack, Push system
- **Time**: 70–105 min/day

### Weeks 13–16 (Month 4)
- **Coding Topics**: Graphs (BFS/DFS, shortest path, Union-Find), backtracking
- **Mobile Topics**: Performance profiling, memory management, state management, modularization
- **System Design**: Uber matching, Cache system, API Gateway
- **Time**: 90–125 min/day
- **Milestone**: First timed mock interviews

### Weeks 17–20 (Month 5)
- **Mock Interview Focus**: 15–20 full mock coding interviews
- **System Design**: Instagram, Uber, Push notifications, Note sync
- **Behavioral**: 6+ STAR stories prepared
- **Time**: 110–145 min/day
- **Milestone**: Company research begins

### Weeks 21–24 (Month 6)
- **Advanced Mocks**: Company-specific interview styles
- **System Design**: Video streaming, E-commerce, Social network
- **Final Polish**: Weak areas addressed, all stories polished
- **Time**: 120–160 min/day (Week 24 lighter)
- **Milestone**: Ready to interview!

---

## Key Metrics by End of Week 24

- **Coding Problems Solved**: 200–250 total
- **Mock Coding Interviews**: 20–25
- **System Designs Practiced**: 15–20
- **Mobile Designs Practiced**: 10–12
- **Behavioral Stories**: 8–10 polished
- **Companies Researched**: 5–8

---

## Months 5–6: Weeks 17–24 Plan

### Focus Areas (Months 5–6)
- **Interview simulation mode**
- **Full mock interviews** (coding + system design + behavioral)
- **Company-specific prep**
- **Polishing weak areas**

### Time per Day (Months 5–6)
- **Mon–Thu**: 1.5–2 h
- **Fri**: 1.5–2 h
- **Sat**: 3–4 h
- **Sun**: 1–1.5 h

### Weekly Pattern
- **Mon–Thu**: 60–75 min timed coding + 30–45 min mobile/system/behavioral
- **Fri**: 45–60 min full system design + 30–45 min mobile design question
- **Sat**: 1–1.5 h mock interview + 1–1.5 h project/bug fixes + behavioral prep
- **Sun**: Review week, list mistakes, read company blogs

---

### Weeks 17–20: Mixed Practice + Gaps

#### Coding Strategy
- Focus on mixed sets of medium problems
- Occasional hard problem in strong topics
- **At least 2 days/week**: solve under strict time (30–35 min)
- Track: problems solved, time taken, mistakes made

#### Mobile Deep-Dive Stories (STAR Format)
Prepare and refine these stories:
1. **Performance issue** you debugged end-to-end
   - Situation, Task, Action, Result
2. **Complex feature architecture** you owned
   - Design decisions, trade-offs, outcome
3. **Migration** you led (architecture/library/tooling)
   - Why, how, challenges, impact
4. **Production incident** you resolved
   - Detection, debugging, fix, prevention

Each week pick 1 story, refine it to 2–3 minutes.

#### System Design Practice
Alternate between:
- "Design Instagram feed"
- "Design Uber driver/passenger matching"
- "Design mobile push notification system"
- "Design offline-capable note-taking app sync"
- "Design real-time collaborative document editing"

#### Mobile Design Questions
- "Design architecture of a ride-booking app (Uber-like)"
- "Design architecture of a photo-sharing app (Instagram-like)"
- "Design offline-first e-commerce app"
- "Design video streaming app architecture"

---

### Weeks 21–24: Full Simulations & Target Companies

#### Coding (Mon–Thu)
- **2 days**: Full 45–60 min mock coding interview each
  - Use Pramp, interviewing.io, or friend
  - Alternate: easy-medium vs medium-hard pairs
- **2 days**: Curated practice on weakest topics
  - If weak on DP: 2–3 DP problems
  - If weak on graphs: 2–3 graph problems

#### Mobile & System Design
- **Each week**:
  - 1 mobile system design mock (speak out loud, time-bound 45 min)
  - 1 general system design mock (45–60 min)
- Record yourself or get feedback

#### Behavioral (Fri/Sun)
- Create & polish **8–10 key stories**:
  - Leadership example
  - Conflict resolution
  - Failure/learning
  - Success/impact
  - Technical challenge
  - Cross-team collaboration
  - Mentoring/teaching
  - Ambiguous problem

Practice answering:
- "Tell me about a time when..."
- "Describe a situation where..."
- "How did you handle..."

#### Company Research
- Read engineering blogs of target companies
- Study their tech stack (Android/iOS/KMP usage)
- Understand their product, scale, challenges
- Prepare "Why this company?" answer

---

## Months 7–8: Optional Extension

### When to Use This Phase
- If you started early and have extra time
- If you want to target specific hard companies (FAANG, etc.)
- If you identified significant weak areas in Months 5–6

### Focus
- **Same daily time as Months 5–6**
- Rotate weeks:
  - **Week A**: Mostly coding + mobile deep-dive
  - **Week B**: Mostly system design + mock interviews

### Company-Specific Prep
- **Google**: More focus on algorithmic complexity, cleaner code
- **Meta**: System design at scale, cross-platform considerations
- **Apple**: iOS depth, design patterns, performance
- **Amazon**: Behavioral (leadership principles), practical system design
- **Uber/Lyft**: Real-time systems, location-based services
- **Airbnb**: Cross-platform (they use React Native), design systems

### Domain-Specific Designs
- Ads systems
- Video streaming (buffering, quality adaptation)
- Payment systems (idempotency, reconciliation)
- Maps/location services
- Social graphs
- Recommendation engines

---

## Platform-Specific Topics

### Android Topics (Distributed Across Months)
- **Fundamentals**: Activity/Fragment lifecycle, Intent, Bundle, Context
- **UI**: View system, custom Views, Compose (state, recomposition, modifiers)
- **Architecture**: MVVM, MVI, Clean Architecture, ViewModel, LiveData, StateFlow
- **Concurrency**: Coroutines (launch, async, withContext), Flow, channels
- **Networking**: Retrofit, OkHttp, Ktor client
- **Persistence**: Room, DataStore, SharedPreferences, SQLDelight
- **DI**: Hilt, Koin, manual DI
- **Testing**: JUnit, Mockito, Turbine (Flow testing), Compose testing
- **Performance**: Overdraw, layout inspector, systrace, memory profiler
- **Modularization**: Feature modules, dynamic feature delivery
- **Background Work**: WorkManager, foreground services, JobScheduler
- **Security**: ProGuard/R8, encrypted SharedPreferences, certificate pinning

### iOS Topics (Distributed Across Months)
- **Fundamentals**: UIViewController lifecycle, UIView, Auto Layout, Size Classes
- **UI**: UIKit, SwiftUI (State, Binding, ObservableObject, @Published)
- **Architecture**: MVVM, VIPER, Clean Architecture, Coordinator pattern
- **Concurrency**: GCD, OperationQueue, async/await, actors
- **Networking**: URLSession, Alamofire, Combine publishers
- **Persistence**: Core Data, UserDefaults, Keychain, file system
- **DI**: Dependency injection patterns, Swinject, manual DI
- **Testing**: XCTest, Quick/Nimble, UI testing, snapshot testing
- **Performance**: Instruments (time profiler, allocations), view hierarchy debugger
- **Modularization**: Swift Package Manager, frameworks, dynamic libraries
- **Background Work**: Background fetch, background tasks, push notifications
- **Security**: Keychain, App Transport Security, certificate pinning

### KMP/CMP Topics (Distributed Across Months)
- **Fundamentals**: expect/actual mechanism, shared vs platform code
- **Architecture**: Shared ViewModels, shared repositories, dependency injection
- **Concurrency**: Coroutines in shared code, Flow, StateFlow
- **Networking**: Ktor client configuration for both platforms
- **Persistence**: SQLDelight (cross-platform SQLite), Multiplatform Settings
- **Serialization**: kotlinx.serialization
- **DI**: Koin Multiplatform, manual DI in shared code
- **Testing**: Common tests, platform-specific tests
- **Performance**: Bridging costs (Kotlin/Native on iOS), optimization strategies
- **UI**: Compose Multiplatform for shared UI (experimental/stable status)
- **Build System**: Gradle configuration, iOS framework generation
- **Interop**: Calling platform-specific APIs from shared code

---

## Tips for Success

### 1. Consistency Over Intensity
- Better to do 1 hour daily than 7 hours once a week
- Build the habit first, increase intensity later

### 2. Track Everything
- Maintain a spreadsheet/notion:
  - Problems solved (link, difficulty, time, solved? revisit?)
  - Mobile topics covered
  - System design practiced
  - Mock interviews completed
- Identify patterns in mistakes

### 3. Active Learning
- Don't just read solutions
- Code them yourself
- Explain out loud (rubber duck debugging)
- Write notes in your own words

### 4. Simulate Real Interviews
- Use timer strictly
- Speak out loud even when alone
- Use whiteboard/paper for system design
- Practice on video calls (not just text)

### 5. Mobile-Specific Prep
- Build a real app/feature each month
- Contribute to open source (KMP libraries, Android/iOS tools)
- Write a blog post about something you learned
- Present to peers (communication practice)

### 6. Behavioral Stories
- Write them down (STAR format)
- Practice delivering in 2–3 minutes
- Get feedback from friends/mentors
- Record yourself, watch back

### 7. Take Care of Health
- Sleep 7–8 hours
- Exercise 3–4 times/week (even 20 min walk counts)
- Take full rest on Sunday if needed
- Don't burn out before interviews start

### 8. Adjust Based on Progress
- If finding medium problems too easy: add more hard problems
- If struggling with DP: spend extra week on it
- If system design is weak: do 2 designs per week instead of 1
- Be flexible, this is a template not a rigid rule

### 9. Resources to Use
- **Coding Practice**:
  - LeetCode (main platform)
  - NeetCode roadmap (curated problems)
  - AlgoExpert (explanations)
  - HackerRank (for timed contests)
- **System Design**:
  - "System Design Interview" by Alex Xu (books vol 1 & 2)
  - "Designing Data-Intensive Applications" by Martin Kleppmann
  - ByteByteGo (YouTube/newsletter)
  - Gaurav Sen (YouTube)
- **Mobile**:
  - Android Developers official docs
  - Apple Developer Documentation
  - Kotlin Multiplatform docs
  - Jetpack Compose pathway
  - SwiftUI tutorials (Hacking with Swift)
  - Mobile System Design interviews (search GitHub/Medium)
- **Mock Interviews**:
  - Pramp (free peer interviews)
  - interviewing.io (paid, real engineers)
  - LeetCode mock assessments

### 10. Week Before Interview
- **Stop learning new topics**
- Review your notes, common patterns
- Do 1–2 easy problems daily (confidence boost)
- Practice behavioral stories
- Get good sleep
- Prepare questions to ask interviewer

---

## Summary Timeline

| Phase | Weeks | Daily Time | Focus |
|-------|-------|------------|-------|
| Months 1–2 | 1–8 | 45–75 min | Foundations: arrays, strings, hash maps, basic trees; lifecycle, networking, persistence |
| Months 3–4 | 9–16 | 60–90 min | Medium problems, DP, graphs; architecture depth, performance, testing, KMP production |
| Months 5–6 | 17–24 | 90–120 min | Interview simulation, mocks, behavioral prep, company research |
| Months 7–8 | 25–32 | 90–120 min | Optional: company-specific, domain designs, weak area refinement |

---

## Final Checklist (Before Starting Interviews)

### Coding
- [ ] Can solve 70%+ of medium array/string/hash problems in <30 min
- [ ] Comfortable with two pointers, sliding window
- [ ] Can implement binary search variants correctly
- [ ] Understand BFS/DFS on trees and graphs
- [ ] Can solve basic DP problems (1D, simple 2D)
- [ ] Completed at least 150–200 problems total

### Mobile (Android)
- [ ] Deep understanding of Activity/Fragment/Compose lifecycle
- [ ] Can explain MVVM, Clean Architecture with diagrams
- [ ] Proficient in Coroutines, Flow
- [ ] Experience with Room/SQLDelight, offline-first patterns
- [ ] Can debug performance issues (overdraw, memory leaks)
- [ ] Understanding of modularization, DI (Hilt/Koin)

### Mobile (iOS)
- [ ] Deep understanding of UIViewController/SwiftUI lifecycle
- [ ] Can explain MVVM, Coordinator pattern with diagrams
- [ ] Proficient in async/await, Combine
- [ ] Experience with Core Data, persistence strategies
- [ ] Can debug using Instruments (time profiler, allocations)
- [ ] Understanding of frameworks, SPM, modularization

### Mobile (KMP/CMP)
- [ ] Understand expect/actual mechanism
- [ ] Can architect shared module (data, domain, presentation layers)
- [ ] Experience with Ktor client, SQLDelight in shared code
- [ ] Know performance implications of Kotlin/Native on iOS
- [ ] Can explain when to share code vs when to keep platform-specific

### System Design
- [ ] Can design 5+ common systems (feed, chat, URL shortener, etc.)
- [ ] Understand scalability vs reliability trade-offs
- [ ] Know caching strategies, database choices
- [ ] Can discuss mobile-specific considerations (offline, sync, push)
- [ ] Practiced speaking through designs for 30–45 min

### Behavioral
- [ ] Have 8–10 polished STAR stories
- [ ] Can deliver each in 2–3 minutes
- [ ] Cover: leadership, conflict, failure, success, technical challenge
- [ ] Prepared "Why this company?" for each target
- [ ] Have thoughtful questions to ask interviewers

---

---

## Advanced Topics Integration Guide

The following advanced topics have been integrated throughout the 6-8 month plan. Here's where each topic appears and additional details for self-study:

### Security & Privacy (Integrated: Weeks 3, 9, 15, 21)

#### Week 3 - Security Basics
- **Android**: EncryptedSharedPreferences, ProGuard/R8
- **iOS**: Keychain, App Transport Security
- **Study Focus**: Secure storage fundamentals

#### Week 9 - Authentication & Authorization
- **Topics to Add**:
  - OAuth 2.0 flow, JWT token handling
  - Biometric authentication (Face ID, Touch ID, Fingerprint)
  - Session management, token refresh
- **Practice**: Implement biometric auth in mini app

#### Week 15 - Advanced Security
- **Topics to Add**:
  - Certificate pinning implementation
  - SSL/TLS concepts
  - Code signing, app signing
  - Root/jailbreak detection
- **Practice**: Add certificate pinning to network layer

#### Week 21 - Privacy & Compliance
- **Topics to Add**:
  - GDPR compliance basics
  - Data encryption at rest and in transit
  - User consent management
  - Privacy-preserving analytics
- **Practice**: Add consent management screen

---

### CI/CD & DevOps (Integrated: Weeks 4, 10, 16, 22)

#### Week 4 - CI Basics
- **Topics to Add (10-15 min/day)**:
  - GitHub Actions basics
  - Running tests in CI
  - Lint checks automation
- **Practice**: Set up basic GitHub Actions workflow

#### Week 10 - Advanced CI
- **Topics to Add**:
  - Code coverage enforcement
  - Static analysis (Android Lint, SwiftLint)
  - Dependency vulnerability scanning
  - Build caching strategies
- **Practice**: Add code coverage reporting to CI

#### Week 16 - CD & Release Automation
- **Topics to Add**:
  - Fastlane basics (Android & iOS)
  - Beta distribution (TestFlight, Firebase App Distribution)
  - Automated version bumping
  - Release notes generation
- **Practice**: Automate beta distribution with Fastlane

#### Week 22 - Advanced DevOps
- **Topics to Add**:
  - Blue-green deployments
  - Canary releases, staged rollouts
  - Feature flags integration
  - Rollback strategies
- **Practice**: Implement feature flag system

---

### Advanced Networking (Integrated: Weeks 2, 7, 13, 19)

#### Week 2 - Networking Fundamentals
- Already covered: Basic HTTP, JSON parsing

#### Week 7 - Network Optimization
- **Topics to Add (15-20 min/day)**:
  - Request batching and deduplication
  - Prefetching strategies
  - Network quality detection (2G, 3G, 4G, 5G, WiFi)
  - Offline queue with priority
- **Practice**: Implement request batching

#### Week 13 - Advanced Protocols
- **Topics to Add**:
  - HTTP/2, HTTP/3 basics
  - gRPC for mobile (overview)
  - GraphQL with Apollo/Relay
  - WebSocket vs Server-Sent Events
- **Practice**: Compare REST vs GraphQL for a feature

#### Week 19 - WebSocket Deep Dive
- **Topics to Add**:
  - Connection lifecycle management
  - Reconnection strategies with exponential backoff
  - Heartbeat/ping-pong mechanisms
  - Binary protocols (protobuf over WebSocket)
- **Practice**: Robust WebSocket implementation

---

### Design Patterns (Integrated: Throughout all weeks)

#### Creational Patterns
- **Factory** (Week 5): Creating platform-specific implementations
- **Builder** (Week 6): Complex object construction (e.g., network requests)
- **Singleton** (Week 7): Use with caution, discuss alternatives (DI)

#### Structural Patterns
- **Adapter** (Week 10): Adapting third-party APIs
- **Facade** (Week 11): Simplifying complex subsystems
- **Decorator** (Week 12): Adding behavior dynamically
- **Repository** (Week 10): Already covered in Clean Architecture

#### Behavioral Patterns
- **Observer** (Week 8): Already covered (LiveData, Flow, Combine)
- **Strategy** (Week 14): Interchangeable algorithms
- **Command** (Week 15): Encapsulating actions (undo/redo)
- **Coordinator** (iOS, Week 15): Navigation management

#### Mobile-Specific Patterns
- **Delegate** (iOS, Week 3): Protocol-based delegation
- **MVVM** (Week 4): Already covered
- **MVI** (Week 15): Already covered

---

### Accessibility (a11y) (Integrated: Weeks 5, 11, 17)

#### Week 5 - Accessibility Basics
- **Topics to Add (15 min/day)**:
  - Screen readers: TalkBack (Android), VoiceOver (iOS)
  - Content descriptions, accessibility labels
  - Minimum touch target sizes (48dp/44pt)
  - Semantic UI structure
- **Practice**: Make one screen fully accessible

#### Week 11 - Advanced Accessibility
- **Topics to Add**:
  - Color contrast ratios (WCAG AA/AAA)
  - Dynamic font scaling support
  - Keyboard navigation (Android TV, external keyboards)
  - Focus management
- **Practice**: Test app with TalkBack/VoiceOver enabled

#### Week 17 - Accessibility Testing
- **Topics to Add**:
  - Accessibility scanner tools
  - Automated accessibility testing
  - WCAG 2.1 guidelines
  - Common accessibility issues and fixes
- **Practice**: Run accessibility audit, fix top 5 issues

---

### Internationalization (i18n) & Localization (l10n) (Integrated: Weeks 6, 12, 18)

#### Week 6 - i18n Basics
- **Topics to Add (15 min/day)**:
  - String resources, externalization
  - Plurals handling (different language rules)
  - String formatting with arguments
  - Translation management workflow
- **Practice**: Extract all hardcoded strings

#### Week 12 - RTL & Formatting
- **Topics to Add**:
  - RTL (Right-to-Left) language support
  - Bidirectional text handling
  - Date/time/number formatting (locale-aware)
  - Currency handling across regions
- **Practice**: Add RTL support, test with Arabic

#### Week 18 - Advanced Localization
- **Topics to Add**:
  - Regional app variants (different countries)
  - Image localization
  - Voice/audio localization
  - Pseudolocalization for testing
- **Practice**: Add second language (Spanish/French)

---

### Media & Rich Content (Integrated: Weeks 8, 14, 20)

#### Week 8 - Image Handling
- **Topics to Add (15-20 min/day)**:
  - Image formats: WebP, AVIF, HEIC
  - Image caching libraries: Glide (Android), Coil, SDWebImage (iOS)
  - Lazy loading, progressive loading
  - Image compression before upload
- **Practice**: Implement efficient image loading with caching

#### Week 14 - Video Playback
- **Topics to Add**:
  - ExoPlayer (Android), AVPlayer (iOS) basics
  - Adaptive streaming: HLS, DASH
  - Picture-in-picture mode
  - Background playback
  - Video caching/preloading
- **Practice**: Add video player to app

#### Week 20 - Audio & Advanced Media
- **Topics to Add**:
  - Audio playback, recording
  - Audio focus management (Android)
  - Media session management
  - Thumbnail extraction from video
  - Media metadata handling
- **Practice**: Implement audio player with controls

---

### App Size Optimization (Integrated: Weeks 9, 15, 21)

#### Week 9 - Android App Size
- **Topics to Add (10-15 min/day)**:
  - APK splits, Android App Bundles
  - Dynamic feature modules (on-demand)
  - Resource shrinking, code shrinking
  - ProGuard/R8 optimization rules
- **Practice**: Analyze APK, identify size wins

#### Week 15 - iOS App Size
- **Topics to Add**:
  - App thinning, bitcode
  - On-demand resources
  - Asset catalog optimization
  - Unused code elimination
- **Practice**: Analyze IPA, reduce app size by 10%+

#### Week 21 - Cross-platform Size
- **Topics to Add**:
  - Shared code size impact in KMP
  - Native library optimization
  - Image/asset optimization tools
  - Dead code elimination in shared modules
- **Practice**: Compare size: native vs KMP implementation

---

### Analytics & Monitoring (Integrated: Week 8, extended in Weeks 14, 20)

#### Week 8 - Basic Analytics
- Already covered: Firebase Analytics, crash reporting

#### Week 14 - Performance Monitoring
- **Topics to Add (15 min/day)**:
  - Firebase Performance Monitoring
  - Custom performance traces
  - Network request monitoring
  - Slow/frozen frame detection
- **Practice**: Add custom traces for key flows

#### Week 20 - Advanced Monitoring
- **Topics to Add**:
  - A/B testing frameworks (Firebase, Optimizely)
  - Session replay tools (LogRocket, UXCam)
  - Funnel analysis setup
  - Custom event taxonomy design
- **Practice**: Set up A/B test for a feature

---

### Database & Storage Advanced (Integrated: Weeks 5, 11, 17)

#### Week 5 - Database Basics
- Already covered: Room, Core Data, SQLDelight

#### Week 11 - Database Optimization
- **Topics to Add (15-20 min/day)**:
  - Indexing strategies, query optimization
  - Database migrations best practices
  - Database versioning
  - VACUUM, ANALYZE commands
- **Practice**: Add indexes, measure query performance

#### Week 17 - Advanced Storage
- **Topics to Add**:
  - Multi-database architecture
  - Database encryption (SQLCipher)
  - Full-text search (FTS)
  - Content providers (Android)
  - Shared app groups (iOS)
- **Practice**: Encrypt database, implement search

---

### Advanced UI & Animation (Integrated: Weeks 7, 13, 19)

#### Week 7 - Animation Basics
- **Topics to Add (15 min/day)**:
  - Android: ValueAnimator, ObjectAnimator
  - iOS: UIView animations, spring animations
  - Compose: animateContentSize, animateDpAsState
  - SwiftUI: withAnimation, transitions
- **Practice**: Add smooth transitions between screens

#### Week 13 - Advanced Animations
- **Topics to Add**:
  - Android: MotionLayout, Transitions API
  - iOS: Core Animation, CALayer
  - Shared element transitions
  - Physics-based animations
- **Practice**: Implement shared element transition

#### Week 19 - Custom Drawing
- **Topics to Add**:
  - Android: Canvas API, custom views
  - iOS: Core Graphics, drawRect
  - Compose: Canvas composable
  - SwiftUI: Canvas, GeometryReader
  - 60 FPS target, GPU vs CPU rendering
- **Practice**: Create custom chart/graph view

---

### Bluetooth & IoT (Optional: Week 23-24 or Month 7-8)

#### Topics to Cover
- BLE (Bluetooth Low Energy) basics
- Device scanning, filtering
- GATT services, characteristics
- Read/write operations
- Pairing, bonding
- Nearby/proximity features (NFC, BLE beacons)

#### Practice Project
- Build BLE device scanner
- Connect to device, read data
- Handle connection lifecycle

---

### Version Control Advanced (Integrated: Throughout)

#### Git Best Practices (Ongoing)
- **Week 4**: Git workflows (GitFlow, trunk-based)
- **Week 8**: Merge vs rebase strategies
- **Week 12**: Cherry-picking, interactive rebase
- **Week 16**: Resolving complex merge conflicts
- **Week 20**: Commit message conventions (Conventional Commits)

---

### Code Quality & Best Practices (Integrated: Throughout)

#### Code Review (Weeks 7, 14, 21)
- **Week 7**: What to look for in PRs
- **Week 14**: Giving constructive feedback
- **Week 21**: Architectural review considerations

#### Technical Debt (Weeks 10, 17, 23)
- **Week 10**: Identifying tech debt
- **Week 17**: Refactoring strategies (strangler pattern)
- **Week 23**: Legacy code handling techniques

#### Documentation (Weeks 5, 12, 19)
- **Week 5**: Code comments, KDoc/JavaDoc
- **Week 12**: Architecture Decision Records (ADRs)
- **Week 19**: README best practices, onboarding docs

---

### Team Collaboration & Soft Skills (Integrated: Weeks 17-24)

#### Agile/Scrum (Week 17)
- Sprint planning, retrospectives
- Story estimation (story points, t-shirt sizes)
- Backlog grooming, prioritization

#### Communication (Week 18)
- Technical writing for different audiences
- Presenting to stakeholders
- Cross-functional collaboration (design, backend, QA)

#### Mentorship (Week 19)
- Code review as teaching tool
- Onboarding new team members
- Knowledge sharing (tech talks, documentation, pair programming)

---

### Third-Party SDK Integration (Weeks 11, 18)

#### Week 11 - SDK Evaluation
- **Topics to Add (10 min)**:
  - Evaluation criteria: size, permissions, maintenance
  - SDK version management
  - License compatibility
  - Privacy implications

#### Week 18 - SDK Integration
- **Topics to Add**:
  - Graceful fallback if SDK fails
  - SDK performance impact measurement
  - Updating SDKs (breaking changes)
  - Alternative SDK comparison

---

### App Store Optimization (ASO) (Week 22)

#### Topics to Add (20 min)
- App store listings optimization
- Screenshot best practices
- App preview videos
- Keyword optimization
- Review management, responding to reviews
- Feature graphics, promotional materials

---

### Compliance & Legal (Week 23)

#### Topics to Add (20 min)
- App Store / Play Store policies
- Age ratings, content ratings
- Children's privacy (COPPA, GDPR-K)
- Health data handling (HealthKit, Google Fit)
- Payment processing rules (IAP, subscriptions)
- Data retention policies

---

### Edge Cases & Error Handling (Integrated: Throughout)

#### Common Edge Cases (Add 5-10 min daily)
- **Week 3**: Network timeouts, retry strategies
- **Week 5**: Permission denial handling
- **Week 7**: Low storage scenarios
- **Week 9**: Low battery mode restrictions
- **Week 11**: Airplane mode, no connectivity
- **Week 13**: Background restrictions (Doze, App Standby)
- **Week 15**: App killed by system (low memory)
- **Week 17**: Partial data scenarios, corrupted data
- **Week 19**: Concurrent modification issues
- **Week 21**: Locale/timezone edge cases

---

## Revised Time Allocations with Advanced Topics

To accommodate all these additional topics without removing existing content, here are the adjusted time commitments:

### Months 1-2 (Weeks 1-8)
- **Mon-Thu**: 50-75 min (was 45-60 min) - added 5-15 min for advanced topics
- **Fri**: 70-85 min (was 60-75 min) - added 10 min
- **Sat**: 2-2.5 h (was 1.5-2 h) - added 30 min for extra practice
- **Sun**: 30-45 min (was 0-30 min) - light review + advanced topic reading

### Months 3-4 (Weeks 9-16)
- **Mon-Thu**: 1.25-1.5 h (was 1-1.25 h) - added 15-25 min
- **Fri**: 1.75 h (was 1.5 h) - added 15 min
- **Sat**: 2.5-3.25 h (was 2-3 h) - added 15-25 min
- **Sun**: 1-1.25 h (was 0.5-1 h) - added 15-25 min for advanced topics

### Months 5-6 (Weeks 17-24)
- **Mon-Thu**: 1.75-2.25 h (was 1.5-2 h) - added 15-25 min
- **Fri**: 2-2.25 h (was 1.5-2 h) - added 30 min
- **Sat**: 3.5-4.5 h (was 3-4 h) - added 30 min
- **Sun**: 1.25-1.75 h (was 1-1.5 h) - added 15-25 min

**Total increase**: ~15-30 min per day to accommodate advanced topics

---

## Daily Integration Strategy

Here's how to integrate advanced topics into each day without feeling overwhelmed:

### Example Day Structure (Month 3, Wednesday)

**Total Time: 90 min (was 75 min)**

1. **Coding Practice (45 min)**: Dynamic Programming problem
2. **Mobile Core Topic (30 min)**: Push Notifications (FCM setup)
3. **Advanced Topic 1 (10 min)**: Accessibility - add content descriptions to notification
4. **Advanced Topic 2 (5 min)**: Error handling - handle notification permission denial

### Study Approach for Advanced Topics

1. **Integration over Isolation**: Add advanced topics to your main work
   - Example: When implementing networking (Week 2), add certificate pinning (security)
   - Example: When adding analytics (Week 8), consider privacy implications

2. **5-15 Minute Chunks**: Most advanced topics get 5-15 min
   - Read documentation
   - Watch a short tutorial
   - Write summary notes

3. **Saturday Deep Dive**: Use extra Saturday time for hands-on practice
   - Implement one advanced topic fully
   - Integrate into your mini app

4. **Sunday Review**: Use Sunday to consolidate
   - Review all advanced topics from the week
   - Create flashcards or cheat sheets
   - Prepare questions for further study

---

## Advanced Topics Checklist

Use this to track your coverage of advanced topics:

### Security & Privacy
- [ ] EncryptedSharedPreferences / Keychain
- [ ] OAuth 2.0, JWT
- [ ] Biometric authentication
- [ ] Certificate pinning
- [ ] ProGuard/R8 obfuscation
- [ ] GDPR compliance basics
- [ ] Data encryption (at rest, in transit)

### CI/CD & DevOps
- [ ] GitHub Actions / CI setup
- [ ] Automated testing in CI
- [ ] Code coverage enforcement
- [ ] Fastlane automation
- [ ] Beta distribution (TestFlight, Firebase)
- [ ] Feature flags
- [ ] Staged rollouts

### Advanced Networking
- [ ] Request batching
- [ ] Network quality detection
- [ ] HTTP/2 concepts
- [ ] GraphQL basics
- [ ] WebSocket lifecycle management
- [ ] Reconnection strategies

### Design Patterns
- [ ] Factory, Builder, Singleton
- [ ] Adapter, Facade, Decorator
- [ ] Observer, Strategy, Command
- [ ] Repository, Coordinator, Delegate

### Accessibility
- [ ] Screen readers (TalkBack, VoiceOver)
- [ ] Content descriptions / labels
- [ ] Color contrast (WCAG)
- [ ] Dynamic font scaling
- [ ] Accessibility testing

### i18n & l10n
- [ ] String resources, plurals
- [ ] RTL support
- [ ] Date/time/number formatting
- [ ] Currency handling
- [ ] Regional variants

### Media & Rich Content
- [ ] Image formats (WebP, AVIF)
- [ ] Image caching (Glide, Coil, SDWebImage)
- [ ] Video playback (ExoPlayer, AVPlayer)
- [ ] Adaptive streaming (HLS)
- [ ] Picture-in-picture

### App Size Optimization
- [ ] APK splits, App Bundles
- [ ] Dynamic feature modules
- [ ] Resource/code shrinking
- [ ] App thinning (iOS)

### Analytics & Monitoring
- [ ] Performance monitoring
- [ ] Custom traces
- [ ] A/B testing
- [ ] Session replay
- [ ] Crash symbolication

### Database Advanced
- [ ] Indexing strategies
- [ ] Database migrations
- [ ] Database encryption
- [ ] Full-text search

### Advanced UI & Animation
- [ ] ValueAnimator / Core Animation
- [ ] MotionLayout / Transitions
- [ ] Shared element transitions
- [ ] Custom Canvas drawing
- [ ] 60 FPS optimization

### Code Quality
- [ ] Code review best practices
- [ ] Technical debt identification
- [ ] Refactoring strategies
- [ ] ADRs (Architecture Decision Records)

### Collaboration & Soft Skills
- [ ] Agile/Scrum practices
- [ ] Technical writing
- [ ] Presenting to stakeholders
- [ ] Mentorship techniques

### Compliance & Edge Cases
- [ ] App Store policies
- [ ] Privacy regulations (GDPR, COPPA)
- [ ] Edge case handling (low storage, airplane mode, etc.)
- [ ] Permission denial flows

---

## Good Luck!

Remember:
- **Progress over perfection**
- **Consistency beats cramming**
- **Learn from every mistake**
- **Stay curious and humble**
- **You've got this!** 🚀

With all these advanced topics integrated, you're preparing for a **comprehensive Senior Mobile Engineer interview** covering:
- ✅ 200-250 DS/Algo problems
- ✅ 20-25 mock interviews
- ✅ 15-20 system designs
- ✅ 10-12 mobile architecture designs
- ✅ **30+ advanced mobile topics**
- ✅ 8-10 behavioral stories
- ✅ Complete end-to-end mobile engineering knowledge


