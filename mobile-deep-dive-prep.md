# Mobile-Focused Deep Dive Companion (use alongside interview-prep-roadmap.md)

Purpose: some topics in the main roadmap were compressed into a single day but
realistically need 2–4 sessions for a senior mobile candidate. This file
expands those into multi-day tracks with curated GitHub/Medium sources so you
don't spend study time searching. Follow at your own pace — swap into the
main roadmap wherever a "single day" topic below appears.

---

## Track A: Android Deep Dive (spread over ~2 weeks, 20–25 min/day)

Primary source (work through sequentially, ~1 sub-topic/day):
- Repo: https://github.com/mohsenoid/android-interview-questions
  - Day 1–2: `KOTLIN.md` (language internals: coroutines, sealed classes, inline/reified)
  - Day 3–4: `ANDROID_FOUNDATIONS.md` (lifecycle, process death, Context types)
  - Day 5–6: `ANDROID_UI.md` (Compose recomposition, view binding)
  - Day 7–8: `ANDROID_LIBRARIES.md` (Hilt/Dagger, Retrofit, Room, WorkManager)
  - Day 9–10: `ARCHITECTURE_DESIGN.md` (MVVM/Clean layering, modularization)
  - Day 11: `TESTS.md` + `COMPLEXITY.md` (testing pyramid, Big-O refresh)
- Secondary/cross-check repo (108 Q&A with "Pro Tips for Mastery" deep dives):
  https://github.com/skydoves/manifest-android-interview (site: https://android.skydoves.me/)
- High-volume Q&A bank if you want more reps: https://github.com/JackyAndroid/AndroidInterview-Q-A

Daily method: read one section, write your own 3–4 sentence answer from memory
first, then compare against the repo's answer and note gaps.

---

## Track B: iOS Deep Dive (spread over ~2 weeks, 20–25 min/day)

Primary source:
- Repo: https://github.com/seidju/iOS-Pomidor
  - Day 1–2: Swift language section (value vs reference types, generics, protocol
    extensions, type erasure — linked Bignerdranch article inside repo)
  - Day 3–4: Method dispatch (`static/dynamic/@objc/final`) — repo links a
    "Swift method dispatch" article; read it alongside.
  - Day 5–6: Memory management (ARC, retain cycles, `weak`/`unowned`)
  - Day 7: Testing section (repo links https://github.com/seidju/unit-testing-swift)
- Senior/lead-level scenario questions: https://github.com/shobhakartiwari/iOS_Lead_Interview
- Broad, actively maintained Q&A (Swift/SwiftUI/UIKit/concurrency/Core Data):
  https://github.com/raitechlabs/ios-interview-questions
- Company-tagged coding + system design rounds:
  https://github.com/shobhakartiwari/iOS_Coding_Interview
- SwiftUI-specific gotchas (state/binding, `.task` vs `.onAppear`, struct vs class views):
  https://github.com/manusalinas-mx/iOS-Developer-Interview-Questions-and-Answers

Since you're only 6 months into iOS, budget extra days here vs. Android.

---

## Track C: Mobile System Design Framework (do this BEFORE attempting any
mobile system design day in the main roadmap — 2 sessions)

Read in this order:
1. 7-Step Framework for mobile (requirements → scale-from-mobile-angle →
   architecture → data flow/API → app architecture → trade-offs):
   https://medium.com/@anandgaur2207/how-to-answer-a-system-design-interview-problem-as-a-mobile-developer-cbfb49a5ddce
2. Android-specific structured framework (clarify → HLD → data flow →
   offline-first → performance/battery → trade-offs):
   https://medium.com/@jain.ayusch10/complete-android-system-design-interview-framework-8e2697886bc6
3. Level-stratified 8-phase playbook (know which depth is expected at your level):
   https://medium.com/@kartikeykumarsrivastava/the-android-system-design-delivery-framework-a-45-minute-playbook-for-mobile-engineers-11da9cf34a18
4. Worked examples (timeline pagination, caching, offline sync, low-bandwidth
   degradation — 5 real prompts solved end-to-end):
   https://medium.com/@ramadan123sayed/mobile-system-design-interviews-five-real-questions-walked-through-end-to-end-4125f4a71241
5. Lightweight prep strategy / question bank pointers (mockingly.ai, Weebox):
   https://medium.com/@jain.ayusch10/no-bullsh-t-android-system-design-interview-preparation-strategy-b7b89bdd010c

Then apply framework #1 to every mobile design prompt in the main roadmap
instead of improvising each time.

---

## Track D: Cross-Platform Knowledge (1 day — talking point, not deep skill)

You have Android + iOS; interviewers may probe cross-platform trade-offs.
Read one comparison (pick any, they agree on substance):
- https://medium.com/@bayazetyan/flutter-vs-react-native-vs-kotlin-multiplatform-vs-native-in-2025-8e95334bc1f6
- https://medium.com/@akaks09/kotlin-multiplatform-vs-6fe52d49bb88

Key talking points to extract: KMP shares logic + keeps native UI (fits your
background best), Flutter/RN trade native fidelity for single codebase speed,
native still wins for performance-critical/AR-VR work.

---

## Track E: General DSA/System Design Backbone (reference, not daily reading)

Use as a checklist/reference to fill any DSA or general system-design gaps
the main roadmap doesn't cover:
- https://github.com/donnemartin/coding-interview-university
- https://github.com/yangshun/tech-interview-handbook (techinterviewhandbook.org)

---

## How to slot this into interview-prep-roadmap.md

Wherever the main roadmap has a single "Mobile" day that says Android+iOS
lifecycle/architecture/concurrency, replace it with the relevant Track A/B
sub-day above (don't try to do both platforms in one 60–90 min session).
Wherever it has a "System design" day tagged mobile/offline/feed, do Track C
once up front, then reuse the framework each time.
