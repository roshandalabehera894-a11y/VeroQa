╔═════════════════════════════════════════════════════════════════════╗
║                    VEROQA AI VISION                                 ║
║              Complete System Architecture                           ║
║                    Version 3.0                                      ║
╚═════════════════════════════════════════════════════════════════════╝

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PURPOSE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Veroqa is an AI-powered vision assistant designed for visually
  impaired users. It uses the device camera to scan the environment,
  detects faces, objects, scenes and text, builds a human-like
  description of the scene, and speaks it aloud automatically.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  COMPLETE DATA FLOW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  1. User opens app on browser or Android device
  2. Camera starts (full screen, rear camera preferred)
  3. User taps Scan Now (or Auto Scan every 6 seconds)
  4. Camera frame captured as JPEG image
  5. App requests temporary credentials from AWS Cognito
  6. Cognito checks IAM role permissions
  7. IAM issues temporary credentials (15 min expiry)
  8. Image sent to Amazon Rekognition (3 parallel API calls)
       ├── DetectFaces   → emotion, age, smile, eyes, glasses, beard
       ├── DetectLabels  → objects, scenes, environment
       └── DetectText    → any text visible in scene
  9. All 3 results collected and combined
  10. Scene description built instantly in browser (no extra API)
  11. Description displayed on screen
  12. Description sent to Amazon Polly
  13. Polly returns MP3 audio
  14. Audio plays automatically — user hears full scene description

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LAYER 1 — FRONTEND (User Interface)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Web App
  ───────
  Technology     : HTML5 + CSS3 + JavaScript (single file)
  File           : index.html
  Camera         : Full screen (100vw x 100vh), rear camera preferred
  Overlay        : Scene description + raw details on top of camera
  Buttons        : Scan Now, Auto Scan, Stop, Speak, Mute
  Auto Scan      : Every 6 seconds (blocks overlap with isScanning flag)
  AWS SDK        : aws-sdk-2.1400.0.min.js (loaded from CDN)

  Android App
  ───────────
  Technology     : Kotlin (Android Studio)
  Min SDK        : API 24 (Android 7.0+)
  Camera         : CameraX (rear camera, ImageCapture)
  AWS SDK        : aws-android-sdk 2.73.0
  Services used  : Rekognition, Polly (via PresignedURL + MediaPlayer)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LAYER 2 — HOSTING (AWS Amplify)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Service        : AWS Amplify (Gen 3)
  App Name       : veroqa
  Region         : ap-southeast-2 (Sydney)
  Account        : 082241212407
  Console URL    : https://082241212407-uh4z6yph.ap-southeast-2
                   .console.aws.amazon.com/amplifygen3/apps/veroqa
  Live URL       : https://veroqa.amplify.app
  Deploy method  : ZIP upload (manual)
  HTTPS          : Yes (auto provided by Amplify)
  CDN            : Yes (auto provided by Amplify)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LAYER 3 — AUTHENTICATION (Amazon Cognito)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Service        : Amazon Cognito Identity Pool
  Pool Name      : veroqa_identity_pool_v2
  Identity Pool  : ap-southeast-2:70bb461a-6591-4d3c-9866-1347fb848794
  Region         : ap-southeast-2 (Sydney)
  Access Mode    : Unauthenticated (Guest) — no login required
  Credential TTL : 15 minutes (auto refreshed by SDK)

  PURPOSE        : Issues temporary AWS credentials to the app
                   so it can call Rekognition and Polly without
                   storing any permanent keys in the code.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LAYER 4 — PERMISSIONS (AWS IAM)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Role Name      : CognitoIdentityPoolGuestRole-GuUg4_Ws
  Role Type      : IAM Role (assumed by Cognito unauthenticated users)
  Region         : Global (IAM is global)

  Attached Policies
  ─────────────────
  AmazonRekognitionFullAccess   → allows all Rekognition API calls
  AmazonPollyFullAccess         → allows all Polly API calls

  PURPOSE        : Grants the temporary credentials permission
                   to call only Rekognition and Polly — nothing else.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LAYER 5 — AI DETECTION (Amazon Rekognition)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Service        : Amazon Rekognition
  Region         : ap-southeast-2 (Sydney)
  Input          : JPEG image bytes (captured from camera)
  Accuracy       : ~88%

  API Calls (run in parallel)
  ───────────────────────────
  DetectFaces
    Attributes   : ALL
    Returns      : Emotion, Age Range, Smile, Eyes Open/Closed,
                   Gender, Eyeglasses, Sunglasses, Beard, Mustache,
                   Face Confidence %

  DetectLabels
    MaxLabels    : 15
    MinConfidence: 70%
    Returns      : Objects, Scenes, Environment
                   e.g. Person, Car, Tree, Indoors, Outdoors,
                        Road, Building, Sunlight, Night

  DetectText
    Returns      : All text visible in the image
                   Filtered to LINE type only (removes duplicates)
                   e.g. signs, labels, screens, books

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LAYER 6 — SCENE DESCRIPTION (Built in Browser)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Technology     : JavaScript (runs instantly in browser, no API call)
  Input          : rawData from all 3 Rekognition results
  Output         : Natural human-like sentence description

  Logic
  ─────
  1. Time greeting     → Good morning / afternoon / evening
  2. People            → Count, age, emotion, smile, gender,
                         glasses, sunglasses, beard, eyes
  3. Environment       → Indoors / outdoors, night, sunlight
  4. Objects           → Top 5 detected objects/scenes
  5. Text              → Any text read aloud word for word

  Example Output
  ──────────────
  "Good afternoon. I can see one person in front of you.
   They appear to be 25 to 35 years old. They look happy.
   They are smiling. They appear to be female. Their eyes
   are open. You appear to be inside. I can see a laptop,
   desk, chair in the scene. There is text visible.
   It reads: Welcome to Veroqa."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LAYER 7 — TEXT TO SPEECH (Amazon Polly)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Service        : Amazon Polly
  Region         : ap-southeast-2 (Sydney)
  Voice          : Joanna (English US, Female)
  Engine         : Neural (most natural sounding)
  Output Format  : MP3
  Input          : Scene description text string
  Output         : MP3 audio stream → played via HTML5 Audio API
  Trigger        : Automatic after every scan completes
  Manual         : Speak button to replay anytime
  Stop           : Mute button stops audio immediately

  Available Voices
  ────────────────
  Joanna   → English US Female  (current)
  Matthew  → English US Male
  Amy      → English UK Female
  Brian    → English UK Male
  Nicole   → English AU Female  (closest to Sydney)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  AWS RESOURCES SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Service              Resource                          Region
  ───────              ────────                          ──────
  AWS Amplify          veroqa                            ap-southeast-2
  Amazon Cognito       veroqa_identity_pool_v2           ap-southeast-2
  AWS IAM              CognitoIdentityPoolGuestRole      global
  Amazon Rekognition   DetectFaces/Labels/Text           ap-southeast-2
  Amazon Polly         SynthesizeSpeech (Joanna)         ap-southeast-2

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  COST ESTIMATE (per 1000 scans)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Amazon Rekognition   DetectFaces    1000 x $0.001  = $1.00
  Amazon Rekognition   DetectLabels   1000 x $0.001  = $1.00
  Amazon Rekognition   DetectText     1000 x $0.001  = $1.00
  Amazon Polly         Neural TTS     ~100 chars avg = ~$0.16
  AWS Amplify          Hosting        Free tier       = $0.00
  ─────────────────────────────────────────────────────────
  TOTAL per 1000 scans                               ≈ $3.16

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  FUTURE IMPROVEMENTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Priority   Feature                          AWS Service
  ────────   ───────                          ───────────
  HIGH       Save scan history                Amazon DynamoDB
  HIGH       Store captured images            Amazon S3
  HIGH       User login / accounts            Cognito User Pools
  MEDIUM     Multi-language speech            Polly (50+ languages)
  MEDIUM     Real-time video analysis         Kinesis Video Streams
  MEDIUM     Face recognition (known people)  Rekognition Collections
  LOW        Push notifications               Amazon SNS
  LOW        Offline mode                     Service Workers + S3
  LOW        Custom AI model (>88% accuracy)  Amazon SageMaker

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  CURRENT DEPLOYMENT STATUS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  App              : veroqa
  Platform         : AWS Amplify Gen 3
  Region           : ap-southeast-2 (Sydney)
  Status           : LIVE
  Live URL         : https://veroqa.amplify.app
  Latest Deploy    : Succeeded
