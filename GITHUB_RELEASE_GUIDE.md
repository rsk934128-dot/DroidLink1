# 🚀 DroidLink — GitHub থেকে APK রিলিজ করার সম্পূর্ণ গাইড

এই প্রজেক্টে **GitHub Actions** দিয়ে অটোমেটিক ইউনিট টেস্ট, সাইন করা **Release ও Debug APK** বিল্ড, **SHA-256 চেকসাম**, **ফাইল সাইজ টেবিল** এবং সুন্দর বাংলা-ইংরেজি **Release Notes**-সহ **GitHub Releases** পাবলিশ করার সম্পূর্ণ ব্যবস্থা তৈরি করা আছে।

---

## ১. GitHub-এ প্রজেক্ট পুশ করুন

AI Studio-এর নিচের **GitHub বাটন** দিয়ে সরাসরি আপনার রিপোজিটরিতে Push করুন (অথবা ZIP ডাউনলোড করে টার্মিনাল থেকে পুশ করুন):

```bash
git add .
git commit -m "Set up enhanced GitHub APK release workflow"
git push origin main
```

প্রতিবার `main` বা `master` ব্রাঞ্চে পুশ করলেই স্বয়ংক্রিয়ভাবে **`latest`** রিলিজ আপডেট হয়ে যাবে।

---

## ২. GitHub Secrets সেটআপ (Firebase ও স্থায়ী সাইনিংয়ের জন্য)

GitHub রিপোজিটরিতে যান: **Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | প্রয়োজনীয়তা | কী বসাবেন |
|---|---|---|
| `GOOGLE_SERVICES_JSON` | **জরুরি (Google Sign-In ও Firestore)** | AI Studio থেকে `app/google-services.json` ফাইলের পুরো লেখা কপি করে পেস্ট করুন (অথবা `GOOGLE_SERVICES_JSON_BASE64`-এ Base64 দিন) |
| `FIRESTORE_DATABASE_ID` | ঐচ্ছিক (সুপারিশকৃত) | `ai-studio-android-droidlin-c5f9836d-af4f-4fa7-924f-2d24d3cc09d1` |
| `ANDROID_KEYSTORE_BASE64` | ঐচ্ছিক (স্থায়ী আপডেটের জন্য) | নিচের স্ক্রিপ্ট থেকে পাওয়া Base64 টেক্সট |
| `STORE_PASSWORD` | ঐচ্ছিক (স্থায়ী আপডেটের জন্য) | আপনার কীস্টোরের পাসওয়ার্ড |
| `KEY_PASSWORD` | ঐচ্ছিক (স্থায়ী আপডেটের জন্য) | আপনার কী পাসওয়ার্ড |

> 🔒 **নিরাপত্তা:** `my-upload-key.jks`, `*.jks`, `debug.keystore`, `release-output/` এবং `*-debug.log` সবই `.gitignore`-এ ব্লক করা আছে যাতে কোনো গোপন কী কখনো GitHub-এ লিক না হয়।

### স্থায়ী Release Keystore তৈরি করতে (ঐচ্ছিক)
```bash
bash scripts/generate-release-keystore.sh my-upload-key.jks
```
স্ক্রিপ্টটি রান করলে শেষে Base64 স্ট্রিংয়ের পাশাপাশি **SHA-1** ও **SHA-256** ফিঙ্গারপ্রিন্টও দেখাবে, যেগুলো আপনি সরাসরি Firebase Console-এ যুক্ত করতে পারবেন।

### বর্তমান Debug Keystore ফিঙ্গারপ্রিন্ট (Firebase-এ নিবন্ধিত)
- **SHA-1:** `B3:3D:1C:39:4D:18:56:27:9B:BD:DA:69:BF:32:42:94:A5:D9:0F:A7`
- **SHA-256:** `72:B9:10:17:D7:C7:BB:71:5E:1A:E0:CE:2D:22:B3:29:9C:37:DC:75:F5:FB:0F:52:DA:40:BA:7D:60:7A:66:CA`

> 💡 **Google Sign-In টিপস:** আলাদা Release Keystore সেট না করলে রিলিজ পেজ থেকে **`DroidLink-...-debug.apk`** ইনস্টল করুন — কারণ উপরের `debug.keystore` SHA-1 ইতিমধ্যেই Firebase-এ নিবন্ধিত আছে।

---

## ৩. GitHub থেকে APK রিলিজ করার ৩টি সহজ উপায়

### উপায় A: ১ ক্লিকে Manual রিলিজ (সবচেয়ে সুন্দর ও সহজ)
1. GitHub রিপোজিটরির **Actions** ট্যাবে যান।
2. বাম দিক থেকে **Release Android APK** সিলেক্ট করুন।
3. **Run workflow** বাটনে ক্লিক করুন:
   - **Version name:** যেমন `1.0.0` (খালি রাখলে অটো `1.0.<run_number>`)
   - **Version code:** ঐচ্ছিক (খালি রাখলে অটো বিল্ড নম্বর)
   - **Mark as pre-release:** টেস্ট রিলিজ হলে টিক দিন (`latest` রিলিজ ওভাররাইট হবে না)
   - **Skip unit tests:** জরুরি হটফিক্স হলে টিক দিতে পারেন
   - **Release notes:** চাইলে বাংলায় বা ইংরেজিতে আপডেটের বিবরণ লিখুন
4. **Run workflow** চাপুন — ২-৩ মিনিটের মধ্যেই **Releases** পেজে APK চলে আসবে!

### উপায় B: ভার্সন ট্যাগ পুশ করে (Terminal থেকে)
```bash
git tag v1.0.0
git push origin v1.0.0
```

### উপায় C: `main` ব্রাঞ্চে পুশ করে (Rolling `latest` রিলিজ)
`main` বা `master` ব্রাঞ্চে কোড পুশ করলেই অটোমেটিক বিল্ড হয়ে `latest` ট্যাগে নতুন APK পাবলিশ হয়ে যাবে।

---

## ৪. প্রতিটি রিলিজে যা যা পাওয়া যাবে
- `DroidLink-vX.X.X-release.apk` — মোবাইলে ইনস্টল করার মূল রিলিজ APK
- `DroidLink-vX.X.X-debug.apk` — Firebase debug SHA-1 সহ ডিবাগ/টেস্টিং APK
- `DroidLink-vX.X.X-sha256.txt` — ফাইল যাচাইয়ের SHA-256 চেকসাম
- সুন্দর ফরম্যাট করা **Release Notes** (ফাইল সাইজ, সাইনিং স্ট্যাটাস, Firebase স্ট্যাটাস ও SHA-1/SHA-256 টেবিলসহ)
