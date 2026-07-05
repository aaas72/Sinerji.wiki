# Sinerji - End-to-End Task Journey Analysis Report

## 1. Overview
This report details the findings from an end-to-end journey simulation of a "Non-Financial Task" (Reward Type: Certificate). The journey was tested using two approaches:
1. **Frontend Browser Simulation**: An attempt to navigate the Next.js frontend as a real user.
2. **Backend Programmatic Simulation**: A direct execution of the core service logic (`task.service.ts` and `submission.service.ts`) using the `simulate_journey.ts` script in the `tests` directory.

## 2. Journey Flow Stages
The logical journey consists of the following states:
1. **Company Task Creation** -> `Task Status: open`
2. **Student Application** -> `Submission Status: applied / pending`
3. **Company Offer** -> `Submission Status: offered`
4. **Student Acceptance** -> `Submission Status: accepted`
5. **Student Delivery** -> `Submission Status: submitted`
6. **Company Approval** -> `Submission Status: approved`, `Completion Status: completed`

## 3. Identified Logical Flaws & Shortcomings

### 3.1. Frontend Crash on Document Verification
During the frontend browser simulation, when attempting to bypass the YÖK student certificate validation, the Next.js API server encountered a fatal crash (`500 Internal Server Error`). The document verification module (`pdf-lib` parser) lacks sufficient error boundaries when handling invalid or dynamically generated PDFs, leading to a complete server shutdown.

### 3.2. Single Point of Failure (Matching Microservice)
A critical architectural flaw was identified in `submission.service.ts`:
When a student applies for a task, the backend synchronously calls the Python matching microservice (Port `8001`) to calculate the AI Match Score. If this microservice is offline or times out, the entire `createSubmission` transaction fails.
**Resolution Implemented:** I added a `try-catch` fallback mechanism in `submission.service.ts` that gracefully assigns a match score of `0` and a default reason if the microservice is unavailable. This ensures the student journey is never blocked by an AI feature downtime.

### 3.3. Strict Profile Validation Rules
The system enforces rigorous profile completeness checks before a student can apply to **any** task:
- `is_verified` must be `true` (e-Devlet integration).
- `github_url` or `website_url` must exist (Portfolio requirement).
- `skills`, `major`, and `graduation_year` must be populated.
While these are great for quality control, they prevent users from testing the platform quickly. (The `seed_diverse_community.ts` script was updated dynamically during the test to inject these required fields for the test student).

### 3.4. Non-Financial Guarantee Tokens
Upon the company approving the submitted work, the system automatically generated a **Guarantee Token** (`guarantee_token`) despite the reward being a "Certificate" rather than "Money". In the context of Sinerji, this acts as a blockchain-backed proof of completion (like an NFT certificate), which is logically sound but worth noting as a successful execution of the non-financial reward flow.

## 4. Conclusion
The core state machine (Task -> Application -> Offer -> Acceptance -> Submission -> Approval) is robust and correctly transitions the `completion_status` to `completed`. However, external dependencies (Document Parsers and AI Microservices) presented severe stability risks that caused application crashes. The fallback implementations and strict typing enforcement are necessary to maintain a smooth user experience.
