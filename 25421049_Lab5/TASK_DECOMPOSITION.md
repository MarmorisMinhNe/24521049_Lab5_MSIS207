# TASK_DECOMPOSITION.md – Lab 5 sprint tracking

Tick each box when it is done and verified.

## Sprint 1 – Evidence dashboard shell (Ex 0.1 + 0.2)
- [ ] Pure `appReducer` + split `AppProvider`
- [ ] `EvidenceGrid` with derived pagination (no extra `useEffect`)
- [ ] Responsive grid with `@container`, `100dvh` and 44px targets
- [ ] Profiler shows ThemeToggle does not render when the page changes
- [ ] At least 2 atomic commits

## Sprint 2 – Reels + atomic counter (Ex 1.1 + 1.2)
- [ ] `ReelCard` auto-play / auto-pause with IntersectionObserver (0.75)
- [ ] CSS scroll-snap feed, `object-fit: cover`, CSS marquee
- [ ] `EvidenceReel` schema with numeric `endorsements`
- [ ] `PATCH /api/v2/reels/:id/endorse` with `$inc`
- [ ] Rapid-click test: count stays correct

## Sprint 3 – Real-time agentic chat (Ex 2.1 + 2.2 + 3.1 + 3.2)
- [ ] `useRealtimeRoom` with full cleanup
- [ ] Firebase v10+ Google login
- [ ] Change Stream → Pusher broadcast
- [ ] `sendSupportMessage` tool with approval dialog
- [ ] Network → WS: exactly 1 socket across 10 messages
- [ ] `aria-live="polite"` on the message list

## Homework 1 – Telemetry reels (20%)
- [ ] Recoil Telemetry HUD (fps, verticalRecoilDeg, syncOffsetMs, badge)
- [ ] Filter by player and stage (derived, with AbortController on fetch)
- [ ] `AppealSignature` unique index `{ reelId, voterHash }`
- [ ] Repeat endorsement returns 409
- [ ] Replace sample seed data with your verified case data

## Homework 2 – WebMCP copilot (20%)
- [ ] `queryEvidenceTelemetry` (read-only)
- [ ] `compareBanTimeline` (read-only)
- [ ] `draftCommunityAppeal` (writes, zod validation, approval)
- [ ] Tools unregister on unmount
- [ ] `llms.txt` + `robots.txt`

## Homework 3 – Multi-room chat + deploy (20%)
- [ ] 2 rooms, 1 socket each, 20+ messages test
- [ ] Bearer token guard (401 on invalid)
- [ ] `@container` drawer at 600px with `aria-expanded`
- [ ] Lighthouse Accessibility ≥ 95
- [ ] Deployed client URL + server URL
- [ ] `AI_FAILURE_AUDIT.md` filled in
