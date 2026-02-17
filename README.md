# SOUC — Social Uploader Client

SOUC is an Android app idea for creators and social media managers who want to prepare content once and publish it to multiple platforms on a chosen schedule.

This document turns your idea into a buildable product blueprint (MVP-first), including:

- Features by screen
- Suggested Android architecture
- Backend + scheduler responsibilities
- Data model
- Delivery plan

---

## 1) Product Vision

**Goal:** Let a user upload a video/post once, add platform-specific metadata (caption/title/tags), choose **publish now** or **publish later**, and have SOUC auto-publish at the selected time.

**Key principle:** Android app = UI + upload initiation + schedule setup. Reliable auto-publishing should be handled by a backend worker system (not only on-device), so uploads still happen even if the app is closed.

---

## 2) Core User Flow (matching your requirements)

1. **Login screen**
   - Sign in with Google
   - Sign in with Facebook
   - Sign in with Instagram (via Meta account flow)

2. **Dashboard screen**
   - Show connected social accounts as cards/chips
   - “Add account” option
   - Bottom section: upcoming scheduled posts/reels list

3. **Create upload flow**
   - User picks media (post/reel/video)
   - File uploaded to your own Google Drive storage area
   - User fills metadata:
     - Facebook/Instagram: caption + optional hashtags
     - YouTube: title, description, tags, category, privacy

4. **Schedule step**
   - Publish now
   - Or publish later with date + time pickers (calendar + clock)

5. **Success screen**
   - Animation + confirmation text:
     - “All done”
     - “Your post/reel will be uploaded on your desired date and time.”

6. **Auto publish at schedule time**
   - Background backend job fetches asset from your Drive
   - Publishes to selected social networks with chosen metadata

---

## 3) Recommended Architecture

## Android (Kotlin)

- **UI:** Jetpack Compose
- **Pattern:** MVVM + Clean layers
- **Dependency injection:** Hilt
- **Navigation:** Navigation Compose
- **State:** ViewModel + StateFlow
- **Local persistence:** Room (drafts, scheduled items cache)
- **Background tasks:** WorkManager (sync/status refresh only)

## Backend (required for reliable publishing)

- API service (Node.js / Python / Java — any stack)
- Database (PostgreSQL recommended)
- Queue + scheduler (e.g., Redis queue, Cloud Tasks, or cron-based worker)
- OAuth token vault (encrypted)
- Social connector workers:
  - Facebook Graph API
  - Instagram Graph API
  - YouTube Data API
- Google Drive integration for media retrieval

> Why backend is needed: Mobile-only scheduling is unreliable if the phone is offline, app is killed, battery optimization blocks jobs, or token refresh is needed at publish time.

---

## 4) Suggested App Screens

## A. Authentication Screen

- Buttons:
  - Continue with Google
  - Continue with Facebook
  - Continue with Instagram
- On success: exchange provider token with SOUC backend and create session.

## B. Dashboard Screen

- Connected accounts section
- Add account button
- Quick actions:
  - New upload
  - Drafts
- Upcoming schedule list (bottom panel)
  - Thumbnail
  - Platforms
  - Scheduled date/time
  - Status (Pending / Failed / Published)

## C. Create Post/Reel Screen

- Pick media from device
- Show upload progress to Drive
- Platform selector (multi-select)
- Dynamic metadata form:
  - IG/FB fields
  - YouTube fields

## D. Schedule Screen

- Toggle: Publish now / Publish later
- Date picker
- Time picker
- Timezone display and edit

## E. Success Screen

- Lottie animation (checkmark/confetti)
- Text:
  - “All done”
  - “Your post/reel will be uploaded on your desired date and time.”
- CTA: Back to dashboard

---

## 5) Data Model (MVP)

## Entities

- **User**
  - id
  - email
  - name

- **ConnectedAccount**
  - id
  - userId
  - platform (GOOGLE, FACEBOOK, INSTAGRAM, YOUTUBE)
  - accountHandle
  - accessToken (encrypted in backend)
  - refreshToken (encrypted)
  - tokenExpiry

- **MediaAsset**
  - id
  - userId
  - driveFileId
  - mimeType
  - duration
  - thumbnailUrl

- **PostJob**
  - id
  - userId
  - mediaAssetId
  - publishMode (NOW, LATER)
  - scheduledAt
  - timezone
  - status (PENDING, QUEUED, PROCESSING, PUBLISHED, FAILED)
  - createdAt

- **PostDestination**
  - id
  - postJobId
  - platform
  - caption
  - title
  - description
  - tags[]
  - publishResultId

---

## 6) API Contract (MVP shape)

- `POST /auth/social/login`
- `POST /accounts/connect`
- `GET /accounts`
- `POST /media/upload/init`
- `POST /media/upload/complete`
- `POST /posts`
- `GET /posts/scheduled`
- `GET /posts/:id`
- `POST /posts/:id/cancel`

Worker-only endpoints/internal jobs:
- `enqueuePublish(postJobId)`
- `executePublish(postJobId)`

---

## 7) Scheduling + Auto Publish Logic

1. User submits post job from app.
2. Backend validates metadata per platform.
3. Job saved with scheduled timestamp (UTC + timezone reference).
4. Scheduler enqueues job at exact trigger time.
5. Worker fetches Drive asset + refreshes social tokens if needed.
6. Worker publishes to each selected platform.
7. Status callbacks update dashboard (Published/Failed + reason).

Failure handling:
- Retry with exponential backoff for transient API errors.
- Mark permanently failed after max retries.
- Notify user in app and optionally by email/push.

---

## 8) Security & Compliance Notes

- Store social tokens only in backend (never plain in app DB).
- Encrypt sensitive fields at rest.
- Use HTTPS everywhere.
- Respect each platform’s API terms (especially Instagram/Facebook publishing permissions).
- Keep audit logs for publish actions.
- Provide disconnect/delete account options.

---

## 9) Build Plan (Practical Milestones)

## Milestone 1 — Foundation
- Android project setup (Compose, Hilt, nav)
- Auth screen UI + mock login
- Dashboard UI + static sample schedule list

## Milestone 2 — Real Auth + Accounts
- Google login integration
- Facebook/Instagram connect flow
- Backend session/token exchange
- Connected accounts list from API

## Milestone 3 — Upload + Metadata
- Media picker
- Upload-to-Drive flow
- Dynamic metadata form by platform

## Milestone 4 — Scheduling
- Date/time picker and timezone handling
- Create post job endpoint integration
- Dashboard schedule list live data

## Milestone 5 — Publish Worker
- Backend scheduler + queue
- Platform publishing connectors
- Retry + failure reporting

## Milestone 6 — Polish
- Success animation screen
- Push notifications
- Error states + analytics

---

## 10) MVP Scope Recommendation

For fastest launch, start with:
- Google login
- YouTube + Facebook only
- Single video upload type
- Publish now + schedule later
- Basic dashboard with status list

Then expand to Instagram and richer multi-format posts.

---

If you want, next I can generate:
1. a **full Android folder structure**,
2. **Compose screen templates**, and
3. a **backend starter API spec** ready for implementation.
