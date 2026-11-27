# AWS Rekognition Face Liveness + Amplify UI FaceLivenessDetector

Primary-source notes for understanding session flow, freshness/color challenge, oval fit, and pass/fail signals — with implications for a virtual camera that must mirror screen flash colors onto a face video while keeping the face visible.

**Scope:** AWS Rekognition docs / API reference, Amplify UI docs, and Amplify `react-liveness` / published package source. No secondary blogs.

**Not a pass/fail oracle:** Rekognition returns a probabilistic confidence score (0–100). The application owner chooses the threshold. The service does not emit a built-in PASS/FAIL boolean. ([GetFaceLivenessSessionResults](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_GetFaceLivenessSessionResults.html); [AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html))

---

## 1. End-to-end session flow

### Actors

| Piece | Role |
| --- | --- |
| Customer backend | `CreateFaceLivenessSession`, later `GetFaceLivenessSessionResults` |
| Browser Amplify `FaceLivenessDetector` | UI, oval, color overlay, camera capture, `StartFaceLivenessSession` streaming |
| Rekognition streaming service | Real-time video analysis; returns disconnect when streaming ends |
| Customer app | Compares confidence to threshold; shows pass/fail to UI |

Sources: [Detecting face liveness](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html), [Architecture and Sequence Diagrams](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-diagrams.html), [Programming the Face Liveness APIs](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-programming-api.html).

### Step-by-step

1. **User starts check** in the client app.  
   ([Sequence diagrams](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-diagrams.html))

2. **Client → customer backend → `CreateFaceLivenessSession`.**  
   Returns a unique `SessionId` (128-bit UUID).  
   - Optional `Settings.OutputConfig` (S3 for reference/audit images).  
   - Optional `Settings.AuditImagesLimit` (0–4; default 0).  
   - Optional `Settings.ChallengePreferences` — `FaceMovementAndLightChallenge` (default) or `FaceMovementChallenge`.  
   - Optional `ClientRequestToken` for idempotency.  
   Sources: [CreateFaceLivenessSession](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_CreateFaceLivenessSession.html), [Programming API](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-programming-api.html).

3. **Session TTL = 3 minutes** from when the SessionId is returned. Steps through streaming + results must finish inside that window. Reusing a SessionId for another check fails. After expiry, session artifacts (score, images) become unavailable.  
   ([CreateFaceLivenessSession](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_CreateFaceLivenessSession.html), [Sequence diagrams](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-diagrams.html))

4. **Client mounts `FaceLivenessDetector`** with `sessionId`, `region` (must match create-session region), and `onAnalysisComplete`.  
   ([Amplify React Liveness](https://ui.docs.amplify.aws/react/connected-components/liveness), [Sequence diagrams](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-diagrams.html))

5. **Amplify calls `StartFaceLivenessSession`** (WebSocket / JS streaming SDK). Inputs include SessionId, ChallengeVersions, VideoWidth, VideoHeight, and a bidirectional event stream (`VideoEvent` chunks + `ClientSessionInformationEvent`). Max video size 10 MB.  
   ([StartFaceLivenessSession](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_StartFaceLivenessSession.html), [Programming API](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-programming-api.html))

6. **Server → client `ServerSessionInformationEvent`** with challenge payload: for light challenge, `FaceMovementAndLightServerChallenge` containing `ChallengeConfig`, `ColorSequences`, `LightChallengeType` (`SEQUENTIAL`), `OvalParameters`.  
   ([FaceMovementAndLightServerChallenge](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FaceMovementAndLightServerChallenge.html))

7. **UI: oval + (if light challenge) colored lights; camera video is recorded and streamed in real time.**  
   ([Sequence diagrams](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-diagrams.html), [Detecting face liveness](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html))

8. **Client reports challenge progress** via `ClientSessionInformationEvent` / `FaceMovementAndLightClientChallenge`: `InitialFace`, `TargetFace`, per-color `ColorDisplayed` (RGB + timestamps + sequence number), video start/end timestamps.  
   ([FaceMovementAndLightClientChallenge](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FaceMovementAndLightClientChallenge.html), [ColorDisplayed](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ColorDisplayed.html))

9. **Streaming service finishes → `DisconnectionEvent`.** Amplify fires `onAnalysisComplete`.  
   ([Sequence diagrams](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-diagrams.html), [StartFaceLivenessSession response](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_StartFaceLivenessSession.html))

10. **Client → backend → `GetFaceLivenessSessionResults(SessionId)`.** Returns Status, Confidence, Challenge type/version, ReferenceImage, AuditImages, optional Feedback, Metadata.SDKType. Backend decides live vs not; client shows success/failure UI.  
    ([GetFaceLivenessSessionResults](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_GetFaceLivenessSessionResults.html), [Programming API](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-programming-api.html))

### Challenge types

| Type | User action | Colored lights |
| --- | --- | --- |
| `FaceMovementAndLightChallenge` (default) | Move face into oval, hold still | Yes — sequence of colored lights |
| `FaceMovementChallenge` | Move face into oval | No lights; faster, lower accuracy emphasis |

AWS recommends light challenge for max accuracy; movement-only for speed. Decision should follow testing of confidence thresholds and expected attack types.  
Sources: [Detecting face liveness](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html), [Shared responsibility](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-shared-responsibility-model.html), [Amplify React Liveness](https://ui.docs.amplify.aws/react/connected-components/liveness).

### Amplify requirement

Face Liveness **requires** the Amplify SDK / FaceLivenessDetector; you cannot use the streaming path as a bare custom UI without it (per FAQ).  
([Face Liveness FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html))

### Latency (documented)

End-to-end (user starts required action → pass/fail shown): best ~5s, average ~7s, worst ~11s — depends on oval fit time, network, app latency.  
([FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html))

---

## 2. Freshness / color challenge (what it is and how it is drawn)

### Product intent

For `FaceMovementAndLightChallenge`, after the face is in the oval the device displays a **series of different color lights**. The selfie video of the face under those lights is what the models score. Screen brightness should be high so reflected color is visible on skin.  
Sources: [Detecting face liveness](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html), [AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html), [Recommendations](https://docs.aws.amazon.com/rekognition/latest/dg/recommendations-liveness.html).

### Server-provided color sequences (exact schema)

Each `ColorSequence` from the streaming session:

| Field | Meaning | Constraints |
| --- | --- | --- |
| `FreshnessColor.RGB` | Color to flash — 3 ints 0–255 | Required |
| `DownscrollDuration` | ms for that color to **down-scroll** before taking over full screen | 0–1000, required |
| `FlatDisplayDuration` | ms for that color as a **full-screen flat** fill | 0–1000, required |

`LightChallengeType` is only documented as `SEQUENTIAL`.  
Sources: [ColorSequence](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ColorSequence.html), [FreshnessColor](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FreshnessColor.html), [FaceMovementAndLightServerChallenge](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FaceMovementAndLightServerChallenge.html).

Colors are **not client-configurable**. Amplify maintainers state they are **randomized by the service** for accuracy. Oval location and colored lights cannot be customized (FAQ).  
Sources: [Amplify issue #5278 comment](https://github.com/aws-amplify/amplify-ui/issues/5278), [FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html).

### Client overlay: `.amplify-liveness-freshness-canvas`

Amplify renders a full-viewport `<canvas class="amplify-liveness-freshness-canvas" hidden>` over the camera. During flashing it is shown (`display: block`); when done, hidden again. CSS frameworks that force `[hidden] { display: none !important }` (Bootstrap, Tailwind preflight) suppress the sweeps and lower confidence (reported ~25–30 points in one Amplify issue).  
Sources: [Issue #4413](https://github.com/aws-amplify/amplify-ui/issues/4413), [Issue #4597](https://github.com/aws-amplify/amplify-ui/issues/4597), published `@aws-amplify/ui-react-liveness` bundle (`LivenessClassNames.FreshnessCanvas`).

### Wipe / downscroll implementation (Amplify source)

`ColorSequenceDisplay` walks the server list on a **10 ms tick** (`TICK_RATE = 10`). Stages:

1. **Flat** — hold current color for `flatDisplayDuration`.  
2. **Scrolling** — advance a vertical wipe for `downscrollDuration`.

On each tick it emits `heightFraction` ∈ [0, 1] = elapsed / stage duration.  
Source: [ColorSequenceDisplay.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/018cc5ebf9d650c9ef6021c6ccdb2965c6df2903/packages/react-liveness/src/components/FaceLivenessDetector/service/utils/ColorSequenceDisplay/ColorSequenceDisplay.ts) (commit `018cc5eb`).

Canvas painter `fillFractionalContext` / `fillOverlayCanvasFractional`:

- Top band: `nextColor` filled from `y=0` to `height * heightFraction`.  
- Bottom band: `prevColor` from `height * heightFraction` to bottom.  
- Full-screen pass, then oval-clipped passes at alpha **0.9** then **0.75** so color is strong outside the oval and slightly softer inside the face cutout — face video remains visible through the oval while the surrounding screen flashes.  
- Oval stroke: white, lineWidth 8.

Source: [liveness.ts `fillOverlayCanvasFractional`](https://raw.githubusercontent.com/aws-amplify/amplify-ui/018cc5ebf9d650c9ef6021c6ccdb2965c6df2903/packages/react-liveness/src/components/FaceLivenessDetector/service/utils/liveness.ts).

### What the **video** must show vs what the **screen** shows

- The **overlay canvas** paints colors on the display so a real face in front of the screen reflects them.  
- The **streamed camera frames** must capture that reflection on skin (and scene). Models check the face is not a static print / replay / injection.  
- Outdoor bright sun can wash out reflected colors → more false rejects of genuine users.  
  ([AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html))

### Telemetry of each color

On sequence change Amplify sends `ColorDisplayed`: `CurrentColor`, `PreviousColor`, `SequenceNumber` (0–50), `CurrentColorStartTimestamp`. Backend correlates displayed colors with video.  
([ColorDisplayed](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ColorDisplayed.html); Amplify ColorSequenceDisplay unit test wiring)

### Timing around flash start

State machine (published package):

1. Face reaches oval `MATCHED`.  
2. **`delayBeforeFlash` = 1000 ms** — shows “Hold still”; flash not started yet.  
3. `flashFreshnessColors` runs ColorSequenceDisplay until sequences complete.  

Historical CHANGELOG: one-second **oval-still** hold before flash was **removed**; flash starts after match (+ the 1s “Hold still” delay), without requiring a further 1s stable match.  
Sources: published machine (`delayBeforeFlash` after 1000 → `flashFreshnessColors`); [CHANGELOG / PR #5102 / #5093 notes](https://github.com/aws-amplify/amplify-ui/blob/main/packages/react-liveness/CHANGELOG.md).

### Accessibility / rate

FAQ: UX shows ~**two colors per second**, within WCAG 2.1 guidance of ≤3 flashes/sec. Photosensitivity warning is shown for light challenge.  
([FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html), [displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts))

### Example sequence shape (from Amplify unit test fixture labeled “sequence values from service”)

Not a guaranteed production palette — an Amplify test fixture illustrating typical structure:

| # | RGB | Downscroll (ms) | Flat (ms) |
| --- | --- | --- | --- |
| 0 | (0,0,0) black | 0 | 75 |
| 1 | (0,255,0) green | 475 | 0 |
| 2 | (255,0,255) magenta | 475 | 0 |
| 3 | (255,0,0) red | 475 | 0 |
| 4 | (0,0,255) blue | 475 | 0 |
| 5 | (255,0,0) red | 475 | 0 |
| 6 | (0,255,0) green | 475 | 0 |
| 7 | (255,0,0) red | 475 | 0 |

Pattern: short black flat, then a series of pure primary/secondary colors with ~475 ms downward wipes and 0 flat. Production colors remain server-chosen per session.  
Source: [ColorSequenceDisplay.test.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/018cc5ebf9d650c9ef6021c6ccdb2965c6df2903/packages/react-liveness/src/components/FaceLivenessDetector/service/utils/ColorSequenceDisplay/__tests__/ColorSequenceDisplay.test.ts).

---

## 3. Oval / fit checks (closer, farther, still)

### Oval geometry

Server sends `OvalParameters`: `CenterX`, `CenterY`, `Width`, `Height` (floats, documented range 0–9999). Amplify draws a mirrored oval for the preview (`flippedCenterX = videoWidth - CenterX`) because the preview is mirrored; the **streamed** video is not flipped.  
Sources: [OvalParameters](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_OvalParameters.html), [liveness.ts `getOvalDetailsFromSessionInformation`](https://raw.githubusercontent.com/aws-amplify/amplify-ui/018cc5ebf9d650c9ef6021c6ccdb2965c6df2903/packages/react-liveness/src/components/FaceLivenessDetector/service/utils/liveness.ts).

Oval size/shape/location are **not customizable** (FAQ). Amplify docs: do not change countdown, face-fit timeout, or oval size — they affect security/accuracy.  
([FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html), [Customization best practices](https://ui.docs.amplify.aws/react/connected-components/liveness/customization))

During the check (non–start-screen), oval mask fill behind the cutout is hardcoded **`#fff`** — Amplify staff: white background is required so the ML model gets enough light on the face.  
([Issue #5103 comment](https://github.com/aws-amplify/amplify-ui/issues/5103))

### Client-side fit thresholds (`ChallengeConfig`)

Server-provided knobs (all optional in API schema; Amplify requires several IoU fields at runtime):

| Field | Role |
| --- | --- |
| `OvalFitTimeout` | ms to fit face in oval (API max 10000); Amplify default fallback **7000** if absent |
| `OvalIouThreshold` | IoU face-vs-oval for MATCHED |
| `OvalIouHeightThreshold` / `OvalIouWidthThreshold` | height/width IoU components |
| `FaceIouHeightThreshold` / `FaceIouWidthThreshold` | “matched closely” margins vs oval |
| `OvalHeightWidthRatio` | oval aspect used when building face bbox from landmarks |
| `FaceDistanceThreshold` / Min / Max | distance gates before oval match / recording |
| `BlazeFaceDetectionThreshold` | BlazeFace detect threshold |

([ChallengeConfig](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ChallengeConfig.html); published package `DEFAULT_FACE_FIT_TIMEOUT = 7000`)

### Face-match states (client UX)

Amplify BlazeFace + IoU logic (published bundle / `liveness.ts`):

| State | Meaning / UX string |
| --- | --- |
| `TOO_FAR` | “Move closer” — IoU below threshold and not “closely” matched |
| `MATCHED` | IoU > `OvalIouThreshold` (or “matched closely” height/width overflow heuristics) → “Hold still” |
| `OFF_CENTER` | Face shifted left/right of oval |
| `CANT_IDENTIFY` / `TOO_MANY` | 0 or >1 faces |

**TOO_CLOSE during recording was removed** (CHANGELOG): “Move back” only applies **before** recording; once recording, user is not prompted to move back.  
Sources: [displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts), [CHANGELOG](https://github.com/aws-amplify/amplify-ui/blob/main/packages/react-liveness/CHANGELOG.md), published `getFaceMatchState` IoU block.

Progress hint while approaching: `"50% completed. Keep moving closer."` (`hintMatchIndicatorText`).  
([displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts))

Timeout copy if oval not filled in time: *“Face didn't fit inside oval in time limit. Try again and completely fill the oval with face in it.”*  
([displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts))

### Pre-recording distance check

Before/at connect, Amplify runs `isFaceDistanceBelowThreshold` using pupil distance + face height vs oval width. Failure → `FACE_DISTANCE_ERROR` / “Forward movement detected” / “Avoid moving closer when connecting.”  
([liveness.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/018cc5ebf9d650c9ef6021c6ccdb2965c6df2903/packages/react-liveness/src/components/FaceLivenessDetector/service/utils/liveness.ts), [displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts))

### Hold still

During freshness: UX instructs hold still (“Hold still” / Swift: “Hold face in oval for colored lights”). Leaving the oval during flash is associated with low scores in Amplify discussions; there is no documented auto-cancel of flashing on move-away (feature request).  
Sources: [displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts), [Swift issue #113](https://github.com/aws-amplify/amplify-ui-swift-liveness/issues/113).

### Client → server face boxes

- `InitialFace`: bbox + timestamp when face first detected.  
- `TargetFace`: bbox at target oval location with start/end timestamps.  

([FaceMovementAndLightClientChallenge](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FaceMovementAndLightClientChallenge.html), [InitialFace](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_InitialFace.html))

### Camera / UI constraints relevant to fit

- Min camera: **320×240**, **15 fps** (Amplify error strings).  
- AI Service Card also: front camera, screen ≥4", refresh ≥60 Hz, bandwidth ≥100 kbps; desktop webcam mounted **on top of the screen** used for the check; supported browsers Chrome/Firefox/Safari/Edge.  
- Amplify sizing: oval/face-match thresholds are in **camera pixels**; UI scale does not change how close you must be.  
Sources: [displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts), [AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html), [Customization sizing](https://ui.docs.amplify.aws/react/connected-components/liveness/customization).

---

## 4. What drives FAIL vs PASS

### Session `Status` (API)

`CREATED | IN_PROGRESS | SUCCEEDED | FAILED | EXPIRED`.  
Important: **`SUCCEEDED` means the session completed analysis**, not that the user is live. Low-confidence completed sessions still return `Status: "SUCCEEDED"` with a low `Confidence` and optional `Feedback`.  
([GetFaceLivenessSessionResults](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_GetFaceLivenessSessionResults.html), [Programming API examples](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-programming-api.html))

### Confidence score

- Float **0–100**: higher ⇒ more confidence the person is live.  
- **0** ≈ spoof (per AI Service Card); **100** ≈ genuine.  
- Application compares score to **its own threshold** and returns pass/fail to the UI. AWS recommends **not** showing the numeric score to end users — only pass/fail.  
Sources: [GetFaceLivenessSessionResults](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_GetFaceLivenessSessionResults.html), [AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html), [Recommendations](https://docs.aws.amazon.com/rekognition/latest/dg/recommendations-liveness.html).

### Suggested threshold bands (AWS, not hard rules)

| Context | Example threshold |
| --- | --- |
| Presentation attacks + some injection; outdoor / hard lighting | ~50–60 |
| Sophisticated digital injection (deepfake / pre-recorded); controlled indoor | ~80–90 |

TAR and TRR trade off as the threshold moves.  
([AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html), [Recommendations](https://docs.aws.amazon.com/rekognition/latest/dg/recommendations-liveness.html))

### Spoof classes the service is designed to reject (low confidence)

Presentation: printed photos, digital photos, digital videos, 3D masks shown to a camera.  
Digital injection: bypass camera — pre-recorded or deepfake videos.  
Designed low scores for: 2D photos, 3D full-face masks, photos/videos on another device screen, pre-recorded videos.  
([AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html), [Detecting face liveness](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html))

Pipeline (Service Card): validate challenge completion → spoof models → reduce confidence if checks fail/low → pick best-quality reference frame → optional audit frames.  
([AI Service Card — Design](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html))

### Feedback codes (low-confidence guidance)

Returned only when `Status === SUCCEEDED` and conditions were detected; empty when none. Codes:

| Code | Meaning |
| --- | --- |
| `FACE_NOT_VISIBLE` | Face not kept visible throughout |
| `FACE_OBSTRUCTION_DETECTED` | Mask, sunglasses, hands, etc. |
| `LOW_VIDEO_QUALITY_DETECTED` | Insufficient video quality |
| `FACE_NOT_ALIGNED` | Not looking at camera |
| `EYES_CLOSED_DETECTED` | Eyes closed |
| `LOW_LIGHTING_DETECTED` | Too dark |
| `HIGH_LIGHTING_DETECTED` | Harsh light / glare |

Multiple codes = set, not ranked. Use for retry UX when score &lt; threshold.  
Sources: [FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html), [FeedbackItem](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_FeedbackItem.html).

### Client-side hard failures (before / without a useful score)

Amplify error states include connection timeout, oval fit timeout, face distance, multiple faces, camera framerate/access, landscape orientation, freshness timeout, client/server errors.  
([displayText.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/main/packages/react-liveness/src/components/FaceLivenessDetector/displayText.ts), FAQ error-states link)

Streaming `ValidationException` reasons include invalid video quality/size/format, no person detected, expired session, bad S3/KMS.  
([StartFaceLivenessSession](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_StartFaceLivenessSession.html))

### Outputs images

Always try to return a high-quality **reference image** (retry if missing). Up to **4 audit images** if requested at create time. Use for human review of spoof vs live.  
([GetFaceLivenessSessionResults](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_GetFaceLivenessSessionResults.html), [Recommendations](https://docs.aws.amazon.com/rekognition/latest/dg/recommendations-liveness.html))

### Rate limiting recommendation (customer side)

≤5 failed checks / 3 minutes / device; then cool down 30–60 minutes; escalate to block after repeated patterns.  
([Recommendations](https://docs.aws.amazon.com/rekognition/latest/dg/recommendations-liveness.html))

---

## 5. Exact / documented color behavior

### Documented as exact

| Fact | Source |
| --- | --- |
| Colors come as RGB triples 0–255 in `FreshnessColor` | [FreshnessColor](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FreshnessColor.html) |
| Each sequence has `DownscrollDuration` + `FlatDisplayDuration` (0–1000 ms) | [ColorSequence](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ColorSequence.html) |
| Light challenge type = `SEQUENTIAL` | [FaceMovementAndLightServerChallenge](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FaceMovementAndLightServerChallenge.html) |
| Client reports each displayed color with timestamps | [ColorDisplayed](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ColorDisplayed.html) |
| Amplify paints top→bottom wipe: next color from top, previous below | [liveness.ts fillFractionalContext](https://raw.githubusercontent.com/aws-amplify/amplify-ui/018cc5ebf9d650c9ef6021c6ccdb2965c6df2903/packages/react-liveness/src/components/FaceLivenessDetector/service/utils/liveness.ts) |
| Overlay alphas 0.9 (full) / 0.75 (inside oval clip) | same |
| Tick rate 10 ms | ColorSequenceDisplay / published constants |
| ~2 colors/sec UX target | [FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html) |
| Colors not customizable; service-randomized | [FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html), [Issue #5278](https://github.com/aws-amplify/amplify-ui/issues/5278) |
| Oval + colored lights not movable/resizable by app | [FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html) |

### Not documented as a fixed public palette

AWS does **not** publish a fixed global RGB list or fixed count of flashes for all sessions. The list is per-session in `ColorSequences`. The Amplify unit-test table above is illustrative only.

### Web brightness

Mobile native SDKs auto-raise brightness; **web cannot** — instruct users to max brightness.  
([Recommendations](https://docs.aws.amazon.com/rekognition/latest/dg/recommendations-liveness.html), [FAQ](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html))

---

## 6. Implications for a virtual camera that mirrors screen flash onto face video

These are engineering constraints implied by the primary sources above — not a how-to for bypassing production identity checks. AWS documents Face Liveness as detecting presentation and **digital injection** attacks (including pre-recorded video) and lists **virtual camera software** as outside minimum genuine-user device requirements.  
([AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html))

### A. Screen colors must become face illumination in the **streamed** frames

The challenge assumes a physical optical path: display emits sequential colors → light reflects from a live face → camera records spectral change over time. Server also receives `ColorDisplayed` timestamps to align expected illumination with video. A virtual camera that only shows a static face (no tint) fails the light challenge’s premise; one that tints must keep **hue/timing aligned** with the downscroll/flat schedule the browser is actually painting.

Practical mirror requirements implied by Amplify’s painter:

1. Detect the active freshness overlay (or equivalent screen region), including **partial wipe** (two colors stacked vertically — next on top, previous below).  
2. Apply corresponding tint to the face region in the virtual frames with low latency (sequences change on ~10 ms ticks; downscrolls ~hundreds of ms).  
3. Prefer matching **RGB** of current/previous colors, not a single averaged flash.

### B. Face must stay visible and oval-valid

Overlay alphas leave the face cutout partially transparent; models and client BlazeFace still need a clear face. Feedback `FACE_NOT_VISIBLE` / `FACE_OBSTRUCTION_DETECTED` / `EYES_CLOSED_DETECTED` exist for completed low-score sessions. Tint must not crush contrast so BlazeFace / cloud models lose the face. Hold still after match; movement during flash correlates with low scores in Amplify support threads.

### C. Timing phases a vcam pipeline must survive

1. Connect / optional face-distance check (don’t surge toward camera).  
2. Oval approach: grow face until IoU MATCHED (“Move closer”).  
3. 1 s “Hold still” delay.  
4. Sequential color wipes (server list).  
5. Stream ends → results fetch within 3‑minute session life.

Movement-only challenge skips (4) but is optional and weaker on accuracy per AWS.

### D. Client may filter devices labeled “virtual”

Amplify `isCameraDeviceVirtual` returns true when `device.label.toLowerCase().includes('virtual')`, and camera enumeration **filters those devices out**. A virtual camera whose OS label contains `"virtual"` may never be offered to FaceLivenessDetector.  
Source: [liveness.ts](https://raw.githubusercontent.com/aws-amplify/amplify-ui/018cc5ebf9d650c9ef6021c6ccdb2965c6df2903/packages/react-liveness/src/components/FaceLivenessDetector/service/utils/liveness.ts); published bundle filter at device select.

**face-vcam implication (Cactus / local):**

| Device label | Contains `"virtual"`? | Amplify FaceLivenessDetector |
| --- | --- | --- |
| **Unity Video Capture** | No | Listed (preferred pump target) |
| OBS Virtual Camera | Yes | **Filtered out** |
| AlterCam Virtual Camera | Yes | **Filtered out** |

Do not rely on OBS/AlterCam for Cactus Face ID — use **Unity Video Capture** only.

### E. White surround + max brightness matter optically

Non–start-screen oval canvas fill is `#fff` by design for illumination. Web users are told to max screen brightness. A tint adapter that samples only a dim region, or ignores the white field around the oval, underestimates the light a real face would receive.

### F. Score semantics for testing

- Session can be `SUCCEEDED` with Confidence 45 and Feedback codes — that is a completed analysis, typically an app-level **fail** if threshold is 80.  
- Missing freshness canvas (CSS `[hidden]` bug) is reported to drop confidence ~25–30 points even with a real camera — shows how strongly the light channel matters.  
- Threshold choice and human audit of reference/audit images are part of the documented shared responsibility model.

### G. What primary sources do **not** specify

- Exact neural features used to compare face reflectance vs `ColorDisplayed`.  
- Guaranteed color count/palette for every session.  
- Whether injection detection also uses WebRTC/device attestation beyond label filters (shared responsibility says customers must secure the device sending video).  
  ([Shared responsibility](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-shared-responsibility-model.html))

---

## Source index

### AWS Rekognition

- https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html  
- https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-diagrams.html  
- https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-programming-api.html  
- https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-faq.html  
- https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness-shared-responsibility-model.html  
- https://docs.aws.amazon.com/rekognition/latest/dg/recommendations-liveness.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_CreateFaceLivenessSession.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_GetFaceLivenessSessionResults.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_FeedbackItem.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_StartFaceLivenessSession.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FaceMovementAndLightServerChallenge.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FaceMovementAndLightClientChallenge.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ColorSequence.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_FreshnessColor.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ColorDisplayed.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_OvalParameters.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_ChallengeConfig.html  
- https://docs.aws.amazon.com/rekognition/latest/APIReference/API_rekognitionstreaming_InitialFace.html  
- https://docs.aws.amazon.com/ai/responsible-ai/rekognition-face-liveness/overview.html  

### Amplify UI

- https://ui.docs.amplify.aws/react/connected-components/liveness  
- https://ui.docs.amplify.aws/react/connected-components/liveness/customization  
- https://github.com/aws-amplify/amplify-ui (react-liveness: `displayText.ts`, `ColorSequenceDisplay`, `liveness.ts`, CHANGELOG, issues #4413 #4597 #5103 #5278)  
- Published package `@aws-amplify/ui-react-liveness` (state machine delays, device filter, canvas class names)

---

---

## 7. Cactus Tizim (cactustizim.com) wiring

Observed in Nuxt bundle `DaUPe2QS.js` + ego/F12 sessions (2026-11-27):

1. `POST .../teams/face-biometrics/verification/init-session` → AWS `sessionId`
2. Amplify `FaceLivenessDetector` (freshness canvas wipe; F12 often pure 0/255 RGB)
3. `POST .../teams/face-biometrics/verification/verify` with `{ face_verification_init_tx, liveness_session_id }`
4. Backend applies confidence threshold + face match vs enrolled biometric

Local tint stack (this toolkit): pure palette snap, HSV keep-V, `alpha≈0.55`, wipe `split`, zoom ~1.18, pump → Unity Capture.

---

*AWS/Amplify sections: primary-source research. Cactus section: live site + F12. Re-check when challenge versions bump.*
