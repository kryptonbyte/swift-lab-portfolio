<p align="center">
  <img src="assets/branding/swift-lab-hero.png" width="100%" alt="Swift Lab classroom banner featuring Professor Swift Bird, two learners, a Swift code example and the actual iOS landing screen.">
</p>

# Swift Lab

**Learn Swift. Build real features.**

Swift Lab is a native iOS education app that helps new learners build practical Swift programming skills through guided explanations, interactive coding challenges and structured progression.

**Developer:** Lee Seddik · Kryptonbyte  
**Technology:** Swift · SwiftUI · Xcode · Swift Testing · XCTest  
**Status:** In active development · App Store release planned

This public portfolio documents the product, engineering decisions, testing and development roadmap. The application source code is maintained in a separate private repository.

## Development at a glance

| Verified milestone | Evidence |
| --- | --- |
| Development history | 295 application commits across both app repository branches, recorded on 30 December 2026 |
| Recorded development period | 25 May – 29 December 2026 |
| Unit regression | 858 of 858 test methods passed; 1,035 individual cases; zero failures (29 December 2026) |
| Current focus | Guest exit integration, followed by provider-specific sign-out and account management |

Figures are dated development checkpoints. Final release verification is still outstanding.

## The learning experience

Swift Lab is designed to teach learners how and why Swift code works, rather than asking them simply to memorise syntax. Courses cover fundamentals such as variables and constants, strings, conditionals and optionals.

- **Learn:** understand each concept through clear, focused explanations.
- **Solve:** answer questions, complete missing Swift code and receive contextual hints and feedback.
- **Build:** apply knowledge through progressively more challenging exercises.
- **Progress:** unlock lessons sequentially, revisit completed content and resume learning. The planned Premium model expands access beyond the free lessons without removing sequential prerequisites.

> **Development preview:** The four screenshots below show real functionality from the December 2026 development build. Final styling and further learning features are still planned.

<p align="center">
  <img src="assets/screenshots/courses-dark.png" width="220" alt="Course catalogue showing Swift topics and individual course completion progress.">
  <img src="assets/screenshots/lessons-dark.png" width="220" alt="Variables and Constants lesson list with sequential prerequisites and Premium access indicators.">
</p>
<p align="center"><em>Course discovery and structured lesson progression.</em></p>

<p align="center">
  <img src="assets/screenshots/challenge-completed-dark.png" width="220" alt="Completed Swift variables challenge with successful answer feedback, a revealed hint and an enabled Next Lesson button.">
  <img src="assets/screenshots/coding-challenge-dark.png" width="220" alt="Create your first variable challenge with a missing Swift keyword and a typed-answer field.">
</p>
<p align="center"><em>Immediate feedback, contextual hints and interactive Swift coding.</em></p>

## Design and accessibility

The visual identity combines a distinctive purple palette, the Professor Swift Bird mascot and native SwiftUI components. A shared design system supports adaptive appearance, reusable interface components and native Liquid Glass controls where appropriate.

<p align="center">
  <img src="assets/screenshots/landing-light.png" width="220" alt="Swift Lab landing screen in Light Mode.">
  <img src="assets/screenshots/landing-dark.png" width="220" alt="Swift Lab landing screen in Dark Mode.">
</p>
<p align="center"><em>The same landing experience in Light and Dark Mode.</em></p>

<details>

<summary><strong>Expand gallery: 4 screenshots of Authentication and Explore (Light &amp; Dark)</strong></summary>

<p align="center">
  <img src="assets/screenshots/authentication-light.png" width="220" alt="Light Mode authentication screen with Sign in with Apple, Google Sign-In and Guest entry.">
  <img src="assets/screenshots/authentication-dark.png" width="220" alt="Dark Mode authentication screen with Sign in with Apple, Google Sign-In and Guest entry.">
</p>
<p align="center"><em>Flexible entry options and access to legal information.</em></p>

<p align="center">
  <img src="assets/screenshots/explore-light.png" width="220" alt="Light Mode Explore screen introducing the Swift Lab learning journey.">
  <img src="assets/screenshots/explore-dark.png" width="220" alt="Dark Mode Explore screen introducing the Swift Lab learning journey.">
</p>
<p align="center"><em>An introduction to the learning experience before entering the app.</em></p>

</details>

Accessibility is considered during development through Dynamic Type, VoiceOver, adaptive contrast and accessible native controls. Manual accessibility checks are performed at relevant milestones, with a final app-wide review planned before release.

## Engineering and architecture

Swift Lab separates interface presentation from the underlying authentication, session and learning-data responsibilities.

| Area | Implementation approach |
| --- | --- |
| Interface | SwiftUI views, reusable components, NavigationStack and a shared menu presentation host. |
| Authentication | Sign in with Apple, Google Sign-In and Guest entry; coordinated startup and provider-session restoration. |
| Session lifecycle | Explicit session states, revision validation and coordinated authentication operations. |
| Learning progress | Local-first persistence using JSON-backed storage, learner-specific ownership and sequential lesson eligibility. |
| Appearance | Shared System, Light and Dark settings with persistent preferences. |
| Account and privacy | Account and access summaries, a shared in-app legal reader and protected session-exit operations in development. |
| Testing | Unit, integration and UI verification using Swift Testing and XCTest, alongside Simulator and physical-iPhone checks. |

### Engineering case study: preserving the learner's work

**Challenge:** A learner may open the shared menu halfway through a challenge. Changes to learning access must not discard their active work, and obsolete screens must not continue writing progress after ownership changes.

**Approach:** The presentation and session layers distinguish same-learner access changes from changes in learning ownership. Session revision checks and progress ownership validation reject outdated operations, while a successful session transition retires the previous progress writer.

**Verified behaviour:** Focused automated scenarios demonstrated that a development-only Free-to-Premium transition preserves an unfinished typed answer, incorrect-answer feedback and a revealed hint. Ownership-loss scenarios verified that the obsolete menu and legal presentation close automatically. These scenarios use a development entitlement, not a completed StoreKit purchase flow.

This work illustrates the importance of protecting state and data throughout a real application lifecycle, beyond simply implementing individual screens.

## Development milestones

| Feature | Status as of 30 December 2026 |
| --- | --- |
| Landing and Explore | Completed for the current product milestone |
| Apple, Google and Guest entry | Implemented and tested |
| Shared menu and System / Light / Dark appearance | Foundation implemented and verified |
| Account & Privacy and in-app legal reader | Read-only foundation implemented |
| Guest exit and provider sign-out | Protected Guest exit logic implemented and unit-tested; UI integration and provider-specific sign-out in progress |
| Courses, lessons and challenges | Functional development build; final refinement planned |
| Premium purchase and Restore Purchases | Planned StoreKit implementation |
| App Store release | Planned; app not yet released |

## Quality assurance

At the 29 December 2026 authentication lifecycle checkpoint, the complete unit-test regression passed:

- **858 test methods** across Swift Testing and XCTest.
- **1,035 individual test cases**, including parameterised cases.
- **Zero failures** across the recorded regression.

Coverage includes session revision protection, authentication restoration, learner-data ownership, persistence failure handling and learning progress. Separate UI and integration tests cover menu presentation, appearance, legal navigation and continuity of in-progress challenges.

I use focused code reviews, purposeful builds and regression checks at verified checkpoints. Git history is maintained through Xcode Source Control, with feature work kept separate until ready to integrate.

## Roadmap to the App Store

1. **Session management:** complete Guest exit integration and provider-specific Apple and Google sign-out.
2. **Account and privacy:** implement connected-account management, data export, learner progress reset, Guest data deletion and account deletion; define a safe, separate full-app reset.
3. **Shared menu:** complete remaining learning-progress, support and About destinations.
4. **Premium:** complete a one-time purchase and Restore Purchases through StoreKit, preserving sequential lesson progression.
5. **Learning experience:** refine course, lesson and challenge screens, content and visual consistency.
6. **Release:** complete final regression, physical-device, accessibility, privacy, performance and App Store readiness checks.

## About the developer

I'm Lee Seddik, an independent iOS developer focused on Swift, SwiftUI and Xcode. As a former university lecturer, I am particularly interested in breaking down complex ideas and helping people develop practical skills through clear guidance and practice.

Swift Lab brings those interests together. My aim is to deliver a thoughtful learning experience while applying maintainable architecture, careful testing and professional development practices.

[Visit Kryptonbyte](https://kryptonbyte.com) · [GitHub profile](https://github.com/kryptonbyte)

---

<p align="center"><strong>Swift Lab</strong> · Discover · Develop · Deploy</p>
