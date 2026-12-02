# PRD: AI Video Grader — Real-Time Queue Visibility & Self-Service Re-Grade
**Author:** Sumit Verma | **Status:** Draft | **Target Release:** Q1 2027

## 1. Problem Statement
Dealership technicians and service managers rely on AI Video Grader scores during active repair orders and internal performance competitions. When backend processing exceeds 5 minutes (often reaching 20+ minutes) or the AI mis-grades a video, users have zero visibility into video status and no self-service way to flag disputes. A 30-day audit of **46 support tickets** revealed ~43% stemmed from product latency/accuracy issues and ~43% from workflow/training gaps, driving repeated Tier 1 and Tier 2 escalations.

## 2. Goals & Success Metrics
* **Primary KPI:** Reduce video-grading support tickets ("score missing" and "score dispute") by **40%** within 30 days of launch.
* **Secondary KPI:** Cut Tier 2 escalations on processing delays by **60%**.
* **AI Quality Loop:** Capture **100%** of dealership score disputes as structured ground-truth labels for AI model retraining.

## 3. Prioritization & Phasing
| Phase | Feature | Impact | Effort | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1 (MVP)** | **In-App Processing Queue Banner** | High | Low | Immediate ticket deflection without modifying the AI grading engine. |
| **Phase 2** | **Self-Service "Request Re-Grade" Flow** | High | Medium | Eliminates manual T1/T2 re-grade tickets and builds a training dataset. |

## 4. Functional Requirements

### Feature A: Dynamic Queue Status Banner (Phase 1)
* **User Story:** *As a Service Advisor or Technician, I want to see when video grading is delayed so I know my video is queued and don't call support.*
* **Acceptance Criteria:**
  1. When average backend grading latency exceeds **5 minutes**, display a non-blocking banner on the dashboard: *"High Video Volume: Videos are queued and will grade automatically within ~[X] mins."*
  2. Display individual video states clearly in the UI: `Uploading` -> `In Grading Queue` -> `Graded` -> `Failed (Retry)`.
  3. Automatically hide the banner once queue latency drops below 3 minutes for 10 consecutive minutes.

### Feature B: Manager "Request Re-Grade" & Override (Phase 2)
* **User Story:** *As a Service Manager, I want to flag an inaccurate AI score directly in the dashboard so my technician's competition score is fair and the AI improves.*
* **Acceptance Criteria:**
  1. Add a **"Flag / Request Re-Grade"** action next to any graded video (restricted to Service Manager / Admin roles).
  2. Require selecting a structured reason code (`Missed Inspection Gauge`, `Audio Not Detected`, `Wrong Video Graded`, `Other`) before submission.
  3. Route flagged videos to an internal QA/AI training queue and allow Service Managers to mark the score as *"Excluded from Leaderboard"* pending review.

## 5. Edge Cases & Out of Scope
* **Edge Case — Silent Queue Failure:** If a video remains in `In Grading Queue` for **>60 minutes**, automatically trigger one backend retry; if it still fails, surface a `"Retry Grading"` button to the user.
* **Out of Scope (v1):** Real-time GPU auto-scaling infrastructure changes and automated AI score recalculation without human QA verification.
