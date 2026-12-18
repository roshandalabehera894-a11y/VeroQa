<div align="center">

# VeroQA AI Vision

**AI-powered vision assistant designed for visually impaired users — scans scenes via camera and speaks natural descriptions aloud.**

[![Launch Live App](https://img.shields.io/badge/Launch%20Live%20App-veroqa.amplify.app-6366F1?style=for-the-badge&logo=awsamplify&logoColor=white)](https://veroqa.amplify.app/)
[![Download Android APK](https://img.shields.io/badge/Download%20Android%20APK-11.6%20MB-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/roshandalabehera894-a11y/VeroQa/raw/main/app-debug.apk)
[![Hosted on AWS Amplify](https://img.shields.io/badge/AWS%20Amplify-Gen%203-FF9900?style=for-the-badge&logo=awsamplify&logoColor=white)](https://aws.amazon.com/amplify/)
[![Amazon Rekognition](https://img.shields.io/badge/Amazon-Rekognition-2563EB?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/rekognition/)
[![Amazon Polly](https://img.shields.io/badge/Amazon-Polly-10B981?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/polly/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](./LICENSE)

**Version 3.0** · [Open Live Web App](https://veroqa.amplify.app/) · [Download Android APK](https://github.com/roshandalabehera894-a11y/VeroQa/raw/main/app-debug.apk) · [Report a Bug](../../issues) · [Request a Feature](../../issues)

</div>

---

## 🌐 Live App

Try VeroQA directly in your browser (works best on mobile or desktop with camera access):

> **🔗 Live Web App:** **[https://veroqa.amplify.app/](https://veroqa.amplify.app/)**
>
> [![Open VeroQA](https://img.shields.io/badge/▶%20Visit%20VeroQA%20Now-https%3A%2F%2Fveroqa.amplify.app%2F-4F46E5?style=for-the-badge)](https://veroqa.amplify.app/)

---

## 📱 Download Android App (APK)

Install **VeroQA AI Vision** natively on your Android device for full-screen CameraX scanning, real-time Amazon Rekognition scene analysis (faces, objects, environment, and visible text), and automatic spoken descriptions powered by Amazon Polly.

> **⬇️ Direct Download:** **[Download app-debug.apk (11.6 MB)](https://github.com/roshandalabehera894-a11y/VeroQa/raw/main/app-debug.apk)**
>
> [![Download VeroQA APK](https://img.shields.io/badge/⬇%20Download%20VeroQA%20APK-app--debug.apk%20(11.6%20MB)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/roshandalabehera894-a11y/VeroQa/raw/main/app-debug.apk)

| Detail | Info |
| :--- | :--- |
| **File** | [`app-debug.apk`](https://github.com/roshandalabehera894-a11y/VeroQa/raw/main/app-debug.apk) |
| **Build Type** | Debug APK (Version 3.0) |
| **File Size** | 11.6 MB |
| **Minimum Android** | Android 7.0+ (API 24) |
| **Stack** | Kotlin · CameraX · AWS Android SDK `2.73.0` |
| **Key Features** | Live rear-camera scanning, face/object/scene/text detection (Amazon Rekognition), and natural spoken audio output (Amazon Polly) |

### How to Install on Android
1. Tap the **Download VeroQA APK** button above to download `app-debug.apk` directly to your phone.
2. Open the downloaded file from your notifications or **Downloads** folder.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Launch **VeroQA**, grant **Camera** permission, and tap **Scan Now** (or **Auto Scan**).

---

## 🎯 Purpose

**VeroQA AI Vision** is an AI-powered vision assistant designed for visually impaired users. It uses the device camera to scan the surrounding environment, detects faces, objects, scenes, and visible text, builds a natural human-like description of the scene, and speaks it aloud automatically.

---

## 🔄 Complete Data Flow

```mermaid
flowchart TD
    A[User Opens Web or Android App] --> B[Camera Starts: Full-Screen Rear Camera]
    B --> C[Tap 'Scan Now' or 'Auto Scan' every 6s]
    C --> D[Capture Camera Frame as JPEG]
    D --> E[Request Temporary Credentials from Amazon Cognito]
    E --> F[Cognito Checks IAM Guest Role & Issues 15-min Credentials]
    F --> G[Send Image to Amazon Rekognition in Parallel]
    G --> G1[DetectFaces: emotion, age, smile, eyes, glasses, beard]
    G --> G2[DetectLabels: objects, scenes, environment]
    G --> G3[DetectText: visible text LINE-filtered]
    G1 & G2 & G3 --> H[Combine Results & Build Scene Description in Browser]
    H --> I[Display Description Overlay on Screen]
    I --> J[Send Text to Amazon Polly Neural TTS]
    J --> K[Play MP3 Audio Automatically]
```

1. User opens the app on a browser or Android device.
2. Camera starts (full screen, rear camera preferred).
3. User taps **Scan Now** (or **Auto Scan** every 6 seconds).
4. Camera frame is captured as a JPEG image.
5. App requests temporary credentials from **Amazon Cognito**.
6. Cognito checks **IAM** role permissions.
7. IAM issues temporary credentials (15-minute expiry).
8. Image is sent to **Amazon Rekognition** (3 parallel API calls):
   - `DetectFaces` → emotion, age, smile, eyes, glasses, beard
   - `DetectLabels` → objects, scenes, environment
   - `DetectText` → any text visible in scene
9. All 3 results are collected and combined.
10. Scene description is built instantly in the browser (no extra API call).
11. Description is displayed on screen.
12. Description is sent to **Amazon Polly**.
13. Polly returns an MP3 audio stream.
14. Audio plays automatically — user hears the full scene description.

---

## 🏗️ System Architecture (7 Layers)

### Layer 1 — Frontend (User Interface)

| Platform | Details |
| :--- | :--- |
| **Web App** | **Technology:** HTML5 + CSS3 + JavaScript (single file: `index.html`)<br>**Camera:** Full screen (`100vw x 100vh`), rear camera preferred<br>**Overlay:** Scene description + raw details on top of camera<br>**Controls:** `Scan Now`, `Auto Scan`, `Stop`, `Speak`, `Mute`<br>**Auto Scan:** Every 6 seconds (prevents overlap with `isScanning` flag)<br>**AWS SDK:** `aws-sdk-2.1400.0.min.js` (loaded from CDN) |
| **Android App** | **Technology:** Kotlin (Android Studio)<br>**Min SDK:** API 24 (Android 7.0+)<br>**Camera:** CameraX (rear camera, `ImageCapture`)<br>**AWS SDK:** `aws-android-sdk` `2.73.0`<br>**Services Used:** Amazon Rekognition, Amazon Polly (via Presigned URL + `MediaPlayer`) |

---

### Layer 2 — Hosting (AWS Amplify)

| Property | Value |
| :--- | :--- |
| **Service** | AWS Amplify (Gen 3) |
| **App Name** | `veroqa` |
| **Region** | `ap-southeast-2` (Sydney) |
| **Live URL** | [https://veroqa.amplify.app/](https://veroqa.amplify.app/) |
| **Deploy Method** | ZIP upload (manual) |
| **HTTPS & CDN** | Enabled automatically by AWS Amplify |

---

### Layer 3 — Authentication (Amazon Cognito)

| Property | Value |
| :--- | :--- |
| **Service** | Amazon Cognito Identity Pool |
| **Pool Name** | `veroqa_identity_pool_v2` |
| **Identity Pool ID** | `<YOUR_COGNITO_IDENTITY_POOL_ID>` |
| **Region** | `ap-southeast-2` (Sydney) |
| **Access Mode** | Unauthenticated (Guest) — no login required |
| **Credential TTL** | 15 minutes (auto-refreshed by SDK) |

**Purpose:** Issues temporary AWS credentials to the app so it can call Amazon Rekognition and Amazon Polly without storing any permanent keys in client-side code.

---

### Layer 4 — Permissions (AWS IAM)

| Property | Value |
| :--- | :--- |
| **Role Name** | `<YOUR_COGNITO_GUEST_ROLE>` |
| **Role Type** | IAM Role (assumed by Cognito unauthenticated users) |
| **Region** | Global (IAM is global) |

**Recommended Least-Privilege Permissions:**
Grants the temporary credentials permission to call only the required Rekognition and Polly actions—nothing else:
- `rekognition:DetectFaces`
- `rekognition:DetectLabels`
- `rekognition:DetectText`
- `polly:SynthesizeSpeech`

---

### Layer 5 — AI Detection (Amazon Rekognition)

- **Service:** Amazon Rekognition (`ap-southeast-2`, Sydney)
- **Input:** JPEG image bytes (captured from camera)
- **Accuracy:** ~88%

**Parallel API Calls:**

| API Call | Configuration | Returns |
| :--- | :--- | :--- |
| `DetectFaces` | `Attributes: ALL` | Emotion, Age Range, Smile, Eyes Open/Closed, Gender, Eyeglasses, Sunglasses, Beard, Mustache, Face Confidence % |
| `DetectLabels` | `MaxLabels: 15`, `MinConfidence: 70%` | Objects, Scenes, Environment (e.g., Person, Car, Tree, Indoors, Outdoors, Road, Building, Sunlight, Night) |
| `DetectText` | Filtered to `LINE` type only (removes duplicates) | Visible text in the image (e.g., signs, labels, screens, books) |

---

### Layer 6 — Scene Description (Built in Browser)

- **Technology:** JavaScript (runs instantly in browser, no extra API call)
- **Input:** `rawData` from all 3 Rekognition results
- **Output:** Natural, human-like sentence description

**Composition Logic:**
1. **Time greeting** → Good morning / afternoon / evening
2. **People** → Count, age, emotion, smile, gender, glasses, sunglasses, beard, eyes
3. **Environment** → Indoors / outdoors, night, sunlight
4. **Objects** → Top 5 detected objects/scenes
5. **Text** → Any visible text read aloud word for word

> **Example Output:**
> *"Good afternoon. I can see one person in front of you. They appear to be 25 to 35 years old. They look happy. They are smiling. They appear to be female. Their eyes are open. You appear to be inside. I can see a laptop, desk, chair in the scene. There is text visible. It reads: Welcome to Veroqa."*

---

### Layer 7 — Text-to-Speech (Amazon Polly)

- **Service:** Amazon Polly (`ap-southeast-2`, Sydney)
- **Voice:** `Joanna` (English US, Female)
- **Engine:** Neural (natural sounding)
- **Output Format:** MP3 stream → played via HTML5 Audio API
- **Controls:** Automatic playback after every scan, **Speak** button to replay anytime, **Mute** button to stop audio immediately

**Available Voices:**

| Voice ID | Language & Accent | Gender | Status |
| :--- | :--- | :--- | :--- |
| **Joanna** | English (US) | Female | Current |
| **Matthew** | English (US) | Male | Available |
| **Amy** | English (UK) | Female | Available |
| **Brian** | English (UK) | Male | Available |
| **Nicole** | English (AU) | Female | Closest to Sydney |

---

## ☁️ AWS Resources Summary

| Service | Resource | Region |
| :--- | :--- | :--- |
| **AWS Amplify** | `veroqa` | `ap-southeast-2` |
| **Amazon Cognito** | `veroqa_identity_pool_v2` (`<YOUR_COGNITO_IDENTITY_POOL_ID>`) | `ap-southeast-2` |
| **AWS IAM** | `<YOUR_COGNITO_GUEST_ROLE>` | Global |
| **Amazon Rekognition** | `DetectFaces` / `DetectLabels` / `DetectText` | `ap-southeast-2` |
| **Amazon Polly** | `SynthesizeSpeech` (`Joanna` Neural) | `ap-southeast-2` |

---

## 💰 Cost Estimate (per 1,000 Scans)

| Service | Operation | Calculation | Estimated Cost |
| :--- | :--- | :--- | :--- |
| **Amazon Rekognition** | `DetectFaces` | `1000 × $0.001` | `$1.00` |
| **Amazon Rekognition** | `DetectLabels` | `1000 × $0.001` | `$1.00` |
| **Amazon Rekognition** | `DetectText` | `1000 × $0.001` | `$1.00` |
| **Amazon Polly** | Neural TTS | `~100 chars avg` | `~$0.16` |
| **AWS Amplify** | Hosting | Free tier | `$0.00` |
| **Total per 1,000 scans** | | | **≈ `$3.16`** |

---

## 🗺️ Future Improvements

| Priority | Feature | Planned AWS Service |
| :--- | :--- | :--- |
| **HIGH** | Save scan history | Amazon DynamoDB |
| **HIGH** | Store captured images | Amazon S3 |
| **HIGH** | User login / accounts | Amazon Cognito User Pools |
| **MEDIUM** | Multi-language speech | Amazon Polly (50+ languages) |
| **MEDIUM** | Real-time video analysis | Amazon Kinesis Video Streams |
| **MEDIUM** | Face recognition (known people) | Amazon Rekognition Collections |
| **LOW** | Push notifications | Amazon SNS |
| **LOW** | Offline mode | Service Workers + Amazon S3 |
| **LOW** | Custom AI model (`>88%` accuracy) | Amazon SageMaker |

---

## 🚀 Deployment Status

- **App:** `veroqa`
- **Platform:** AWS Amplify Gen 3 (`ap-southeast-2`, Sydney)
- **Status:** LIVE (Latest Deploy: Succeeded)
- **Live URL:** [https://veroqa.amplify.app/](https://veroqa.amplify.app/)

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for more information.
