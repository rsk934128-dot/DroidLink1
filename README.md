<div align="center">
  <img src="vercel-web/public/images/droidlink-logo.jpg" alt="DroidLink Logo" width="108" style="border-radius: 22px;" />
  <h1>DroidLink — Remote Android Host, Direct Pair & Cloud Console</h1>
  <p>
    <strong>Always-On Android Host · Firebase Direct Pair (PIN & Google Sign-In) · WebRTC Live Screen, Camera & Two-Way Mic · Call Recording + GPS Map & Google Drive Sync · Cloud File Manager · Light & Dark Mode</strong>
  </p>

  <p>
    <img alt="Platform" src="https://img.shields.io/badge/Platform-Android%207.0%2B%20(API%2024--36)-3DDC84?style=flat-square&logo=android&logoColor=white" />
    <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose%20M3-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
    <img alt="Firebase" src="https://img.shields.io/badge/Cloud-Firebase%20Auth%20%26%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black" />
    <img alt="WebRTC" src="https://img.shields.io/badge/Streaming-WebRTC%20P2P%20%26%20DataChannel-0EA5E9?style=flat-square" />
    <img alt="Vercel" src="https://img.shields.io/badge/Web%20Console-Vercel%20Serverless-000000?style=flat-square&logo=vercel&logoColor=white" />
    <img alt="Theme" src="https://img.shields.io/badge/UI-Light%20%26%20Dark%20Mode-00E5A3?style=flat-square" />
    <img alt="CI/CD" src="https://img.shields.io/badge/Release-GitHub%20Actions%20APK-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
  </p>

  <br />
  <img src="docs/images/droidlink_readme_hero.jpg" alt="DroidLink Hero Showcase — Screen Mirror, GPS Location, Audio Stream, Battery Ring & Encrypted Data" width="100%" />
</div>

<br />

<p align="center">
  <a href="#-মূল-ফিচারসমূহ-visual-feature-showcase">✨ ফিচারসমূহ</a> •
  <a href="#-সিস্টেম-আর্কিটেকচার-architecture">🏗️ আর্কিটেকচার</a> •
  <a href="#-প্রজেক্ট-স্ট্রাকচার">📂 স্ট্রাকচার</a> •
  <a href="#-দ্রুত-শুরু-করার-নিয়ম-quick-start">🚀 কুইক স্টার্ট</a> •
  <a href="#-apk-রিলিজ-ও-লোকাল-বিল্ড">📦 বিল্ড ও রিলিজ</a> •
  <a href="#-পারমিশন-ও-নিরাপত্তা">🔐 নিরাপত্তা</a>
</p>

**DroidLink** একটি আধুনিক **বাংলা ও ইংরেজি (Bilingual)** অ্যান্ড্রয়েড রিমোট-অ্যাক্সেস হোস্ট অ্যাপ, **ফোন-টু-ফোন Direct Pair কন্ট্রোলার** এবং ক্লাউড ওয়েব কনসোল সিস্টেম। ফোনে একবার প্রয়োজনীয় অনুমতি দিয়ে চালু রাখলে এটি ব্যাকগ্রাউন্ডে (এবং ফোন রিস্টার্ট হওয়ার পরও) সচল থাকে — ফলে আপনি অন্য একটি অ্যান্ড্রয়েড ফোন (**Direct Pair PIN** দিয়ে), **Vercel Cloud ওয়েবসাইট** অথবা **লোকাল ওয়েব পোর্টাল** থেকে নিরাপদে আপনার ডিভাইসটি পরিচালনা করতে পারবেন।

---

## ✨ মূল ফিচারসমূহ (Visual Feature Showcase)

### ১. 🔗 Firebase Direct Pair, QR কানেক্ট ও মাল্টি-ডিভাইস ফ্লিট

<p align="center">
  <img src="docs/images/direct_pair_fleet.jpg" alt="DroidLink Direct Pair PIN, QR Code & Multi-Device Fleet Sync" width="95%" />
</p>

- **Google Sign-In + Firestore সিঙ্ক:** `CredentialManager` দিয়ে নিরাপদ Google লগইন এবং `Firebase Firestore` অ্যাটমিক ট্রানজ্যাকশন ভিত্তিক রিয়েল-টাইম ডিভাইস টেলিমেট্রি সিঙ্ক।
- **PIN-ভিত্তিক ফোন-টু-ফোন পেয়ারিং (Direct Pair):** SHA-256 হ্যাশ করা ৪–৮ ডিজিটের `Pairing PIN` ব্যবহার করে এক ফোন থেকে অন্য ফোন সরাসরি কন্ট্রোল ও মনিটর করুন — কোনো আলাদা সার্ভার ছাড়াই!
- **মাল্টি-ডিভাইস ফ্লিট ও QR স্ক্যান:** একই অ্যাকাউন্টে QR কোড স্ক্যান করে একাধিক অ্যান্ড্রয়েড ডিভাইস যুক্ত করুন এবং মুহূর্তেই ডিভাইস পরিবর্তন করুন।

---

### ২. 📞 কল রেকর্ডিং আর্কাইভ, ডুয়াল-নাম্বার GPS ম্যাপ ও Google Drive সিঙ্ক

<p align="center">
  <img src="docs/images/call_recording_gps_map.jpg" alt="Call Recording Archive with Waveform, GPS Route Map and Cloud Sync" width="95%" />
</p>

- **অটো ও ম্যানুয়াল কল রেকর্ডিং:** Cellular (GSM) এবং VoIP কল শনাক্ত করে `.m4a` অডিও রেকর্ড ও লোকাল **Room Database**-এ সংরক্ষণ করে; কল শেষ হলেই স্বয়ংক্রিয়ভাবে ক্লাউড কনসোল ও **Google Drive**-এ সিঙ্ক হয়।
- **গোপন আর্কাইভ সুরক্ষা (Hidden Privacy):** রেকর্ডিংগুলো ফোনের সাধারণ ফাইল ম্যানেজার ও রিমোট ফাইল ম্যানেজার থেকে লুকানো থাকে — শুধুমাত্র DroidLink অ্যাপ ও ওয়েব কনসোলের নিরাপদ আর্কাইভ থেকে শোনা যায়।
- **ডুয়াল-নাম্বার ও GPS ম্যাপ পিন:** প্রতিটি কলের সাথে Host/Caller উভয় নাম্বার এবং কলের সময়ের **GPS লোকেশন ম্যাপ পিন** সংরক্ষণ হয়।
- **স্মার্ট সার্চ, ফিল্টার ও ট্যাগিং:** নাম্বার বা শিরোনাম সার্চ, **Minimum Duration Filter** (`30s`, `1m`, `3m`, `5m`, `10m+`), কাস্টম ট্যাগ (`Important`, `Work`, `Family`) এবং কনফার্মেশনসহ নিরাপদ ডিলিট সুবিধা।

---

### ৩. 🖥️ WebRTC লাইভ স্ক্রিন, রিমোট ক্যামেরা ও টু-ওয়ে মাইক্রোফোন স্টুডিও

<table>
  <tr>
    <td align="center" width="33%">
      <img src="vercel-web/public/images/remote-screen.jpg" alt="WebRTC Remote Screen & Gesture Control" width="100%" />
      <br /><br />
      <strong>🖥️ লাইভ স্ক্রিন ও কন্ট্রোল</strong>
      <br />
      <sub><code>MediaProjection</code> + WebRTC দিয়ে কম ল্যাটেন্সিতে লাইভ স্ক্রিন এবং Accessibility / Shizuku <code>DataChannel</code> দিয়ে Tap, Swipe, Scroll, Back, Home ও Recents কন্ট্রোল।</sub>
    </td>
    <td align="center" width="33%">
      <img src="vercel-web/public/images/remote-camera.jpg" alt="WebRTC Remote Camera Studio" width="100%" />
      <br /><br />
      <strong>📷 রিমোট ক্যামেরা স্টুডিও</strong>
      <br />
      <sub>কনসোল থেকেই ফোনের Front ও Back ক্যামেরা লাইভ স্ট্রিমিং, রিয়েল-টাইম Flashlight/Torch টগল ও ক্যামেরা মাইক অডিও।</sub>
    </td>
    <td align="center" width="33%">
      <img src="vercel-web/public/images/remote-mic.jpg" alt="Two-Way Microphone Exchange & Master Volume" width="100%" />
      <br /><br />
      <strong>🎙️ মাইক্রোফোন ও ভলিউম</strong>
      <br />
      <sub>টু-ওয়ে ইন্টারকম (Talk to Phone), লাইভ ওয়েভফর্ম ভিজ্যুয়ালাইজার, <code>.webm</code> ক্লিপ রেকর্ড ও রিমোট <strong>Master Volume Slider</strong>।</sub>
    </td>
  </tr>
</table>

---

### ৪. 📁 অল ফাইল ম্যানেজার, জিওফেন্সিং ও অ্যান্টি-থেফট সুরক্ষা

<p align="center">
  <img src="docs/images/cloud_file_manager_security.jpg" alt="All File Manager Access, Geofencing and Admin Security" width="95%" />
</p>

- **📁 রিমোট ফাইল ম্যানেজার (SAF Relay):** অনুমোদিত ফোল্ডার (Downloads, Documents, Pictures, SD Card) ব্রাউজ, সার্চ, ডাউনলোড, আপলোড, নতুন ফোল্ডার তৈরি ও ডিলিট করা যায় *(কল রেকর্ডিং ফোল্ডার সম্পূর্ণ হাইড থাকে)*।
- **🗺️ লাইভ GPS ম্যাপ, জিওফেন্স ও IP/SIM লুকআপ:** লাইভ ডিভাইস অবস্থান, **Safe Zone জিওফেন্স অ্যালার্ট**, Public IP জিওলোকেশন এবং সক্রিয় সিম কার্ডের তথ্য।
- **🛡️ এডমিন প্যানেল ও অ্যান্টি-থেফট:** **Device Admin** আন-ইনস্টল সুরক্ষা, রিমোট লক স্ক্রিন নোটিশ, **SIM Change Alert**, সাইলেন্ট মোডেও জোরে **Anti-Theft Siren** এবং **EMI Kiosk Auto-Lock**।

---

### ৫. 🌗 গ্লোবাল লাইট ও ডার্ক মোড

<p align="center">
  <img src="docs/images/light_dark_theme_showcase.jpg" alt="DroidLink Global Light and Dark Theme Showcase" width="95%" />
</p>

- **১-ক্লিক থিম টগল:** অ্যান্ড্রয়েড অ্যাপ (Top Bar, Sign-In, Settings), লোকাল ওয়েব পোর্টাল এবং Vercel ক্লাউড কনসোল — সবখানেই **Emerald (`#00E5A3`)** ও **Cyan (`#0EA5E9`)** অ্যাকসেন্টসহ **Light Mode** এবং **Dark Mode**।
- **অলওয়েজ-অন ব্যাকগ্রাউন্ড হোস্ট:** `WebPortalService` ও `BootCompletedReceiver`-এর মাধ্যমে রিস্টার্টের পরও কানেকশন সচল থাকে।

---

## 🏗️ সিস্টেম আর্কিটেকচার (Architecture)

<p align="center">
  <img src="docs/images/architecture_pipeline.jpg" alt="DroidLink System Architecture — Android Host, Encrypted WebRTC P2P Tunnel, Firebase Firestore & Vercel Web Console" width="95%" />
</p>

| লেয়ার | ভূমিকা |
|---|---|
| **Android Host Device** | Kotlin + Jetpack Compose ফোরগ্রাউন্ড সার্ভিসসমূহ (`WebPortalService`, `CallRecorderService`, `RemoteCameraService`, `ScreenMonitorService`, `RemoteMicService`, `RemoteControlAccessibilityService`, `ShizukuManager`) |
| **Encrypted WebRTC P2P** | কম ল্যাটেন্সির লাইভ স্ক্রিন, ক্যামেরা, টু-ওয়ে অডিও এবং `DataChannel` জেসচার/কমান্ড এক্সচেঞ্জ |
| **Firebase Auth & Firestore** | Google Sign-In, `pairLinks` (SHA-256 PIN লুকআপ), অ্যাটমিক `runTransaction` ডিভাইস টেলিমেট্রি, রিয়েল-টাইম কমান্ড ও ক্লাউড রেকর্ডিং লগ (`firestore.rules` দ্বারা সুরক্ষিত) |
| **Vercel Web Console** | সার্ভারলেস API রাউট এবং ডেস্কটপ/মোবাইল ব্রাউজার-ভিত্তিক আধুনিক রিমোট কন্ট্রোল ড্যাশবোর্ড |

---

## 📂 প্রজেক্ট স্ট্রাকচার

| ফোল্ডার / ফাইল | বিবরণ |
|---|---|
| `app/` | Kotlin + Jetpack Compose (Material 3) অ্যান্ড্রয়েড অ্যাপ, Room Database, CameraX, ML Kit Barcode/QR, WebRTC এবং Shizuku সাপোর্ট |
| `firestore.rules` | শূন্য-ট্রাস্ট (Zero-Trust) Firebase Firestore সিকিউরিটি রুলস |
| `firebase-blueprint.json` | Firestore কালেকশন ও ডেটা স্কিমা ব্লুপ্রিন্ট |
| `firestore.test.js` | লোকাল Firestore ইমুলেটর সিকিউরিটি রুলস ইউনিট টেস্ট |
| `vercel-web/` | Vercel Serverless API ও ওয়েব কনসোল ফ্রন্টএন্ড (`public/index.html`) |
| `docs/images/` | README ও ডকুমেন্টেশনের ভিজ্যুয়াল শোকেস ইমেজ ও আর্কিটেকচার ব্যানার |
| `.github/workflows/` | GitHub Actions অটোমেটেড CI (`android-ci.yml`) ও APK রিলিজ পাইপলাইন (`release-apk.yml`) |
| `scripts/` | স্থায়ী রিলিজ সাইনিং কীস্টোর তৈরির স্ক্রিপ্ট (`generate-release-keystore.sh`) |

---

## 🚀 দ্রুত শুরু করার নিয়ম (Quick Start)

### ধাপ ১: Firebase সেটআপ (Direct Pair ও Cloud Sync)
১. Firebase প্রজেক্টে **Firestore Database** ও **Google Sign-In Authentication** চালু করুন।  
২. `app/google-services.json` এবং `app/src/main/res/values/firebase_applet_config.xml` (`firestore_database_id`) যুক্ত করুন।  
৩. `firestore.rules` ডিপ্লয় করুন এবং আপনার ডিবাগ/রিলিজ কীস্টোরের **SHA-1 ও SHA-256** ফিঙ্গারপ্রিন্ট Firebase Console-এ নিবন্ধন করুন।

### ধাপ ২: Vercel ওয়েব কনসোল ডিপ্লয় (ঐচ্ছিক)
১. রিপোজিটরিটি GitHub-এ পুশ করে [Vercel](https://vercel.com)-এ **Add New Project** নির্বাচন করুন।  
২. **Root Directory** হিসেবে `vercel-web` দিয়ে **Deploy** করুন।  
৩. প্রয়োজনীয় Environment Variables যোগ করুন: `KV_REST_API_URL`, `KV_REST_API_TOKEN`, `SESSION_SECRET`, এবং ঐচ্ছিকভাবে Google Drive ব্যাকআপের জন্য `GOOGLE_CLIENT_ID` ও `GOOGLE_CLIENT_SECRET`।

> বিস্তারিত গাইড দেখুন: [`vercel-web/README.md`](vercel-web/README.md)

### ধাপ ৩: মোবাইল অ্যাপ ইনস্টল ও কানেক্ট করুন
১. সর্বশেষ `DroidLink-v...-release.apk` (বা `debug.apk`) ফোনে ইনস্টল করুন।  
২. প্রয়োজনীয় পারমিশন দিন (**Camera, Microphone, Phone State, Location, Notifications, Accessibility Service** এবং ফোল্ডার এক্সেস)।  
৩. **Google Sign-In** অথবা ওয়েব কনসোলের **QR কোড / Direct Pair PIN** দিয়ে ফোন যুক্ত করুন।

> 💡 **Android 13+ এ Accessibility-তে `"Restricted setting"` দেখালে:**  
> *Settings → Apps → DroidLink → ডানদিকের **`⋮` (৩ ডট)** মেনু → **Allow restricted settings*** অন করে পুনরায় **Accessibility → Downloaded apps → DroidLink Remote Control** চালু করুন।

---

## 📦 APK রিলিজ ও লোকাল বিল্ড

### লোকাল বিল্ড (Android Studio / CLI)
- **Requirements:** JDK 21 · Android SDK 36 (`minSdk 24`, `targetSdk 36`)
```bash
# Debug APK বিল্ড
./gradlew :app:assembleDebug

# Unit Tests রান
./gradlew :app:testDebugUnitTest
```

### GitHub Actions অটোমেটেড রিলিজ
- **১-ক্লিক রিলিজ:** **Actions → Release Android APK → Run workflow** থেকে ভার্সন নম্বর দিয়ে রান করলেই `APK` ও `SHA-256` চেকসামসহ GitHub Release তৈরি হবে।
- **ট্যাগ পুশ করে রিলিজ:**
  ```bash
  git tag v1.0.0
  git push origin v1.0.0
  ```

> বিস্তারিত বাংলা রিলিজ গাইড দেখুন: [`GITHUB_RELEASE_GUIDE.md`](GITHUB_RELEASE_GUIDE.md)

---

## 🔐 পারমিশন ও নিরাপত্তা

DroidLink-এ প্রতিটি রিমোট ফিচার ইউজারের স্পষ্ট অনুমতি এবং দৃশ্যমান ফোরগ্রাউন্ড সার্ভিসের অধীনে চলে:

| পারমিশন | ব্যবহার |
|---|---|
| `CAMERA` · `RECORD_AUDIO` · `MODIFY_AUDIO_SETTINGS` | রিমোট ক্যামেরা, টু-ওয়ে মাইক্রোফোন ইন্টারকম ও মাস্টার ভলিউম কন্ট্রোল |
| `FOREGROUND_SERVICE_*` · `RECEIVE_BOOT_COMPLETED` | নিরবচ্ছিন্ন ব্যাকগ্রাউন্ড হোস্ট সার্ভিস ও রিবুট রিকভারি |
| `BIND_ACCESSIBILITY_SERVICE` | ইউজার-অনুমোদিত রিমোট স্ক্রিন ট্যাপ, সোয়াইপ ও নেভিগেশন |
| `READ_PHONE_STATE` · `READ_PHONE_NUMBERS` | কল শনাক্তকরণ ও ডুয়াল-নাম্বার রেকর্ডিং সিঙ্ক |
| `ACCESS_FINE_LOCATION` · `ACCESS_COARSE_LOCATION` | কল রেকর্ডিং GPS ম্যাপ পিন, লাইভ ট্র্যাকিং ও জিওফেন্সিং |
| `BIND_DEVICE_ADMIN` · SAF | অনুমোদিত ডিভাইস অ্যাডমিন সুরক্ষা ও নিরাপদ ফোল্ডার-ভিত্তিক ফাইল এক্সেস |

---

<div align="center">
  <img src="vercel-web/public/images/og-preview.jpg" alt="DroidLink Preview Banner" width="85%" />
  <br /><br />
  <p>Made with ❤️ using <strong>Kotlin · Jetpack Compose · WebRTC · Firebase · Vercel</strong></p>
</div>
