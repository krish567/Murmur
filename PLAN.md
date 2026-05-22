# Murmur — Voice Notes, Local & Instant

> Private voice transcription powered by whisper.cpp, running entirely on-device.
> No cloud. No latency. No privacy concerns.

**Repository:** https://github.com/krish567/Murmur
**Status:** Planning
**Type:** iOS native app (Swift + whisper.cpp)

---

## 1. Problem Statement

Most voice-to-text apps send audio to cloud servers (Google, OpenAI, etc.). This:
- Introduces latency (1–5s round-trip)
- Sends private conversations to third-party servers
- Requires internet connectivity
- May cost money at scale

`whisper.cpp` by ggml-org solves all three: it's a pure C/C++ implementation of OpenAI's Whisper model that runs locally on device with hardware acceleration (Metal on Apple Silicon, AVX2 on x86). Sub-second transcription with full privacy.

**Murmur** brings this to iOS as a first-class voice notes app with widgets, lock screen controls, and — critically — an **auto-paste mode** that lets you invoke transcription from any text field in any app and have the result automatically typed into that field.

---

## 2. Core Features

### 2.1 Primary Recording Modes

| Mode | Trigger | Behavior |
|---|---|---|
| **Quick Record** | Home widget tap / Lock Screen widget | Start recording immediately, show live waveform |
| **Background Listener** | Back tap (iOS 18) / Shortcut / Dynamic Island | Listen in background, transcribe on stop |
| **App Mode** | Open Murmur app | Full UI with transcription history, edit, copy, share |

### 2.2 Auto-Paste Mode (Core Differentiator)

The killer feature: user is in any app (WhatsApp, Notes, Slack, mail composer) → invokes Murmur → records → transcription auto-pastes into the active text field.

**Invocation methods:**
1. **Back Tap** (iOS 18+) — triple-tap back of phone
2. **Shortcuts** — custom Siri Shortcuts with "Start Murmur Recording" intent
3. **Home Screen Widget** — tap and hold, select "Record & Paste"
4. **Lock Screen Widget** — same
5. **Dynamic Island (iPhone 14 Pro+)** — live activity shows recording state

**Flow:**
```
User in text field → Invoke Murmur (back tap / shortcut / widget)
    → Murmur starts listening (foreground audio session, background mode)
    → User speaks
    → User stops (or use stop word detection)
    → Transcription runs via whisper.cpp (on-device, ~300ms for tiny.en)
    → App types result into original text field via UIPasteboard + focus tricks
```

> ⚠️ **iOS limitation note:** Apple does not allow direct text insertion into arbitrary apps. Workaround: copy to pasteboard and show system paste suggestion, OR use Accessibility shortcuts to trigger paste. Full auto-paste requires Shortcuts app integration with "Paste to Active App" automation.

### 2.3 Widgets

| Widget | Size | Content |
|---|---|---|
| **Quick Record** | Small (2×2) | Microphone icon — tap to record |
| **Voice History** | Medium (4×2) | Last 3 transcriptions with timestamp |
| **Stats** | Small | Total recordings, minutes transcribed |

**Lock Screen Widgets (iOS 16+):**
- Quick Record button (Camera Row / Lock Screen)
- Shows recording state (listening / processing / done)

### 2.4 Shortcuts Integration

- "Start Murmur Recording" — starts without opening app
- "Transcribe & Copy" — record, transcribe, copy to clipboard
- "Transcribe & Paste" — record, transcribe, paste to frontmost app
- "Open Murmur History" — opens app to history tab

### 2.5 Transcription History

- All recordings stored locally (Core Data / SQLite)
- Searchable by text content
- Each entry: transcript text, audio waveform preview, timestamp, duration, optional title
- Swipe to delete, long-press to share as text file

### 2.6 Audio Processing Pipeline

```
Microphone → PCM 16-bit / 16kHz → Ring Buffer → whisper.cpp (tiny.en default)
    → Text output → (optional) grammar correction → Copy/Paste/Share
```

**Model choices (user configurable):**
| Model | Size | Speed | Accuracy |
|---|---|---|---|
| `tiny.en` | 75 MB | ~0.3s | Good |
| `base.en` | 142 MB | ~0.6s | Better |
| `small.en` | 466 MB | ~1.2s | Best (English) |
| `medium.en` | 1.5 GB | ~3s | Excellent |

Model bundled in app — downloaded once on first launch. Default: `base.en`.

---

## 3. Technical Architecture

### 3.1 Stack

| Layer | Technology |
|---|---|
| App Framework | SwiftUI + UIKit (for some integrations) |
| Speech Recognition | whisper.cpp (via Swift wrapper) |
| Audio Capture | AVFoundation (AVAudioEngine) |
| Local Storage | SQLite.swift |
| Widgets | WidgetKit |
| Shortcuts | App Intents + Intents Extension |
| Background Audio | UIBackgroundModes: audio |
| Packaging | XcodeGen + CocoaPods |

### 3.2 Module Architecture

```
Murmur/
├── App/
│   ├── MurmurApp.swift           # App entry point
│   └── AppDelegate.swift          # Background handling
├── Core/
│   ├── AudioEngine/               # AVAudioEngine pipeline
│   ├── TranscriptionEngine/      # whisper.cpp Swift wrapper
│   ├── Models/                   # Recording, Transcript, Settings
│   └── Storage/                  # SQLite persistence layer
├── Features/
│   ├── RecordView/               # Main recording UI
│   ├── HistoryView/              # Transcription history
│   ├── SettingsView/             # Model selection, preferences
│   └── Widgets/                  # Widget bundles
├── Intents/                      # App Intents for Shortcuts
├── Extensions/                   # Utilities
└── Resources/
    ├── whisper.cpp/              # C++ core (as submodule or vendored)
    └── Models/                   # GGML model files (.bin)
```

### 3.3 whisper.cpp iOS Integration

Three options, in order of preference:

**Option A: whisper.cpp Swift Package (via SPM)**
```swift
// Not officially available — use Option B or C
```

**Option B: C++ bindings via bridging header**
- Add `whisper.cpp` as a git submodule
- Create Swift wrapper class (`WhisperEngine.swift`) with a bridging header
- Use `AudioToolbox` / `AVAudioSession` for capture
- Compile whisper.cpp as part of the Xcode project (CMakeLists.txt generation)

**Option C: Pre-compiled static library (recommended for speed)**
- Compile whisper.cpp to a static `.a` library for arm64 (iOS Simulator + Device)
- Link against `libwhisper.a`
- Expose via Objective-C++ wrapper (simpler bridging)

**Minimal C++ wrapper:**
```cpp
// WhisperBridge.h
@interface WhisperBridge : NSObject
- (void)loadModel:(NSString *)path completion:(void(^)(BOOL))cb;
- (void)transcribeAudioBuffer:(NSData *)buffer completion:(void(^)(NSString *))cb;
@end
```

### 3.4 Audio Pipeline

```swift
AVAudioEngine → Tap Node → Ring Buffer (5s capacity)
    → On tap stop: send buffer to WhisperEngine
    → Return transcript via callback
    → Update UI + copy to pasteboard
```

**Audio format:** PCM 16-bit mono, 16kHz, 40ms hop length — matches Whisper expected input.

### 3.5 Background Recording

- `AVAudioSession` category: `.playAndRecord` with `.mixWithOthers`, `.allowBluetooth`
- Background mode: `audio` in `UIBackgroundModes`
- Uses `beginGeneratingDeviceOrientationNotifications` or push-to-talk mode
- On lock: show `UIBackgroundTask` to keep alive during transcription

### 3.6 Model Management

- Models stored in app's `Documents/Models/` directory
- On first launch: show model picker, download selected `.bin` from HuggingFace
- `ggml-base.en.bin` (~142 MB) as default — download via URLSession with progress
- User can later switch models in Settings

---

## 4. UI/UX Design

### 4.1 App Screens

**Screen 1: Record (Default)**
- Large microphone button (center)
- Waveform visualization during recording
- Timer showing duration
- "Tap to stop" / "Auto-stop after 60s silence"
- Bottom: "Transcribe & Paste" / "Transcribe & Copy" toggle

**Screen 2: History**
- List of past transcriptions (newest first)
- Each row: first line of transcript, timestamp, duration badge
- Swipe left: delete. Swipe right: share.
- Search bar at top

**Screen 3: Settings**
- Model selection (picker with size/speed info)
- Auto-paste toggle (on/off)
- Widget configuration guide
- Shortcuts setup guide (deep link to Shortcuts app)
- About / licenses

### 4.2 Widget Designs

**Quick Record (Small):**
- Dark circle with mic icon
- Tap state: pulsing red ring

**History (Medium):**
- Last 3 transcripts as pill cards
- Timestamp + first 30 chars

**Lock Screen:**
- Mic icon — starts recording on tap
- "Processing..." state while transcribing

### 4.3 Color Palette

| Role | Color | Hex |
|---|---|---|
| Background | Deep charcoal | `#0D0D0F` |
| Primary | Electric blue | `#3B82F6` |
| Recording active | Coral red | `#EF4444` |
| Processed | Mint green | `#10B981` |
| Text primary | White | `#FFFFFF` |
| Text secondary | Gray | `#9CA3AF` |

### 4.4 Animations

- Recording: Pulsing waveform (CADisplayLink, real-time amplitude)
- Transcription: Typewriter effect on result text
- Processing: Spinning gear + progress bar

---

## 5. Invocation Deep Dive — Auto-Paste

### 5.1 The Challenge

iOS is a sandboxed OS. An app cannot programmatically type into another app's text field. However, there are several legitimate approaches:

### 5.2 Approach A: Shortcuts Paste (Recommended)

1. User creates a Shortcut: "Murmur → Record → Transcribe → Paste"
2. Shortcut uses `Run JavaScript` or `x-callback-url` to open Murmur with `?action=record&mode=paste`
3. Murmur records, transcribes, copies to clipboard
4. Control returns to Shortcuts which runs `Paste` step
5. Since Shortcuts runs in foreground, the target app still has focus — paste works

**URL Scheme:** `murmur://record?mode=paste` — Murmur registers this in `Info.plist`.

### 5.3 Approach B: Back Tap (iOS 18)

- iOS 18 introduces Back Tap — user configures in Settings → Accessibility → Touch → Back Tap → Triple Tap → "Murmur Record"
- When triggered: Murmur launches (or comes to foreground) in background recording mode
- After transcription: copies to pasteboard
- User manually pastes (no way around this without full accessibility trust)

### 5.4 Approach C: Live Activity / Dynamic Island

For iPhone 14 Pro+:
1. User long-presses Dynamic Island → "Murmur Record"
2. Live Activity starts showing recording state
3. On stop: notification shows transcript with "Copy" / "Paste" button
4. Tapping "Paste" opens Shortcuts paste flow

### 5.5 Approach D: Accessibility Voice Control (Universal)

- User enables Voice Control in Settings
- Creates a custom phrase "Murmur that" mapped to open Murmur via Siri
- Recording → transcription → clipboard → "paste" voice command

---

## 6. Widget Implementation Details

### 6.1 Home Screen Widget (WidgetKit)

```swift
struct QuickRecordWidget: Widget {
    let kind: String = "QuickRecordWidget"
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: Provider()) { entry in
            QuickRecordWidgetView(entry: entry)
        }
        .configurationDisplayName("Quick Record")
        .description("Tap to start recording")
        .supportedFamilies([.systemSmall, .accessoryCircular])
    }
}
```

### 6.2 Lock Screen Widget (iOS 16+)

```swift
// In Lock Screen / Camera Row
Button(intent: StartRecordingIntent()) { ... }
    .buttonStyle(.waterAbility)
```

Uses `AppIntent` (iOS 16+) instead of deprecated `IntentConfiguration`.

### 6.3 Widget Timeline

- Quick Record: No timeline needed (static, tap opens app intent)
- History: Update after each recording via `WidgetCenter.shared.reloadAllTimelines()`

---

## 7. Shortcuts & App Intents (iOS 16+)

### 7.1 App Intents Framework

```swift
struct StartRecordingIntent: AppIntent {
    static var title: LocalizedStringResource = "Start Murmur Recording"
    static var description = IntentDescription("Start recording without opening the app")

    func perform() async throws -> some IntentResult {
        // Post notification to shared audio engine
        return .result()
    }
}
```

Register in `AppDelegate` via:
```swift
let intent = StartRecordingIntent()
AppIntentsScheme.handle(intent, completion: ...)
```

### 7.2 Available Intents

| Intent | Parameters | Output |
|---|---|---|
| `StartRecordingIntent` | none | Starts recording |
| `TranscribeAndCopyIntent` | none | Records, transcribes, copies |
| `TranscribeAndSpeakIntent` | none | Records, transcribes, reads aloud |
| `GetLastTranscriptIntent` | none | Returns last transcript text |
| `OpenHistoryIntent` | none | Opens app to history |

---

## 8. Model Configuration

### 8.1 Default Model: `ggml-base.en.bin`

- Download URL: `https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin`
- Size: 142 MB
- First-run download with progress indicator

### 8.2 Available Models (for user selection)

| Model | URL | Size | Avg transcribe time (M3) |
|---|---|---|---|
| tiny.en | ggml-tiny.en.bin | 75 MB | 0.3s |
| base.en | ggml-base.en.bin | 142 MB | 0.6s |
| small.en | ggml-small.en.bin | 466 MB | 1.2s |
| medium.en | ggml-medium.en.bin | 1.5 GB | 3.0s |

### 8.3 Quantized Models (faster, slight quality loss)

| Model | Size | Speed boost |
|---|---|---|
| base.en-q5_0 | 85 MB | ~20% faster |
| small.en-q5_0 | 260 MB | ~25% faster |

Quantized models halve memory usage and significantly improve inference speed on CPU-only devices. For iPhone, quantized is recommended unless storage is plentiful.

---

## 9. Data Model (SQLite)

```sql
CREATE TABLE recordings (
    id TEXT PRIMARY KEY,
    created_at INTEGER NOT NULL,
    duration_seconds REAL NOT NULL,
    transcript TEXT,
    audio_path TEXT,
    model_used TEXT,
    was_auto_paste INTEGER DEFAULT 0
);

CREATE INDEX idx_recordings_created_at ON recordings(created_at DESC);
CREATE INDEX idx_recordings_transcript ON recordings(transcript);
```

- Audio stored as `.m4a` files in app's `Documents/Audio/` directory
- Path stored in `audio_path` column
- Max storage: configurable, default 500 MB (auto-prune oldest when exceeded)

---

## 10. App Groups & Sharing

For widgets and shortcuts to work without opening the app:

```swift
let appGroupID = "group.com.murmur.app"
let userDefaults = UserDefaults(suiteName: appGroupID)
```

Store:
- Current recording state (for widget display)
- Last transcript (for widget history)
- Pending action (`record_and_paste`, `record_and_copy`)

---

## 11. Error Handling

| Scenario | Behavior |
|---|---|
| Microphone permission denied | Show alert with Settings deep link |
| Model file missing | Show download prompt before first record |
| Audio session interrupted (call) | Stop recording, save partial, show notification |
| Transcription fails | Show error, offer retry, keep audio |
| Low storage | Alert before recording, offer to delete old audio |
| App killed during recording | Save audio so far, mark as incomplete |

---

## 12. Testing Plan

| Test | Method |
|---|---|
| Transcription accuracy | Compare output against OpenAI Whisper API on 50 test samples |
| Latency | Measure E2E: tap record → audio in buffer → transcript displayed |
| Background recording | Start recording → lock phone → wait 10s → unlock → check state |
| Widget tap → recording | Tap widget → verify recording starts without opening app |
| Auto-paste via Shortcuts | Create shortcut → run from Shortcuts app → verify paste in target |
| Model switch | Change model in settings → record → verify new model used |
| Storage pruning | Fill to >500 MB → record → verify oldest deleted |

---

## 13. Privacy & Security

- **No network calls for transcription** — all processing on-device
- **Audio never leaves device** — unless user explicitly shares
- **No analytics** — no third-party SDKs (except maybe Firebase Crashlytics for crashes, opt-in)
- **Local storage encrypted** via iOS Data Protection (`NSFileProtectionComplete`)
- **No data uploaded to any server** — whisper.cpp runs fully offline

---

## 14. Build & Release

### 14.1 Dependencies

| Dep | Manager | Version |
|---|---|---|
| whisper.cpp | git submodule + vendored | latest (v1.8.x) |
| SQLite.swift | SPM | 0.14+ |
| SnapKit | SPM | 5.6+ |

### 14.2 XcodeGen project.yml

```yaml
targets:
  Murmur:
    type: application
    platform: iOS
    sources:
      - Murmur
    settings:
      INFOPLIST_FILE: Murmur/Info.plist
      PRODUCT_BUNDLE_IDENTIFIER: com.murmur.app
      MARKETING_VERSION: "1.0.0"
      CURRENT_PROJECT_VERSION: "1"
      CODE_SIGN_IDENTITY: "-"
      CODE_SIGNING_REQUIRED: NO
      CODE_SIGNING_ALLOWED: NO
    dependencies:
      - package: SQLite.swift
      - package: SnapKit
      - framework: WhisperLib ( vendored: true )
    entitlements:
      path: Murmur/Murmur.entitlements
      properties:
        com.apple.security.application-groups:
          - group.com.murmur.app
        com.apple.developer.associated-domains:
          - murmur://
```

### 14.3 Info.plist Keys

```xml
<key>NSMicrophoneUsageDescription</key>
<string>Murmur needs microphone access to transcribe your voice notes.</string>
<key>UIBackgroundModes</key>
<array><string>audio</string></array>
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array><string>murmur</string></array>
    </dict>
</array>
```

### 14.4 Release Targets

- **Minimum iOS:** 16.0 (for App Intents, Lock Screen widgets)
- **Target iOS:** 18.0 (for Back Tap support)
- **Device:** iPhone only (iPad support as future iteration)

---

## 15. Future Enhancements (Post-v1.0)

- [ ] **Multi-language support** — switch from `.en` models to multilingual (tiny/base/small)
- [ ] **Speaker diarization** — show "Speaker 1" / "Speaker 2" labels (via tinydiarize integration)
- [ ] **iPad app** — separate layout for larger screen
- [ ] **Apple Watch companion** — record on watch, transcribe on phone
- [ ] **HomePod integration** — "Hey Siri, murmur that"
- [ ] **Custom vocabulary** — user can add domain-specific words (e.g., "Adarsh" for this group 😄)
- [ ] **Export to Obsidian/Notion** — direct sync to note apps
- [ ] **Transcription sharing via AirDrop** — one-tap share

---

## 16. Development Phases

### Phase 1: Core Transcription (Weeks 1–4)
- [ ] Set up Xcode project with whisper.cpp integration
- [ ] Audio engine (record, buffer, process)
- [ ] Basic transcription UI (mic button + waveform + result)
- [ ] Model download + selection
- [ ] SQLite storage for transcripts

### Phase 2: Shortcuts & Background (Weeks 5–7)
- [ ] App Intents for Shortcuts
- [ ] Background audio mode
- [ ] URL scheme handling (`murmur://`)
- [ ] Shortcuts workflow testing

### Phase 3: Widgets (Weeks 8–9)
- [ ] Home Screen Quick Record widget
- [ ] Lock Screen widget
- [ ] Widget timeline updates

### Phase 4: Polish & Release (Weeks 10–12)
- [ ] UI polish + animations
- [ ] Error handling + edge cases
- [ ] App Store listing + screenshots
- [ ] TestFlight beta
- [ ] Public release

---

## 17. Quick-Start Dev Commands

```bash
# Clone repo with whisper.cpp submodule
git clone --recurse-submodules https://github.com/krish567/Murmur.git
cd Murmur

# Generate Xcode project
xcodegen generate

# Build (simulator)
xcodebuild -project Murmur.xcodeproj \
  -scheme Murmur \
  -configuration Debug \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  build

# Download default model
curl -L "https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin" \
  -o Murmur/Resources/Models/ggml-base.en.bin
```

---

*Last updated: May 2026*
*Author: Krishna K (based on whisper.cpp v1.8.x)*