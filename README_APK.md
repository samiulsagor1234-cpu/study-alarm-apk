# ডেইলি রুটিন ও স্টাডি অ্যালার্ম — Android APK Build Kit

এই জিপ ফোল্ডারে আপনার `www/index.html` কোডসহ সম্পূর্ণ **Capacitor Android Project** দেওয়া হয়েছে।

## পদ্ধতি ১: পিসিতে Android Studio / Gradle ছাড়াই GitHub Actions দিয়ে APK তৈরি
1. GitHub-এ একটি নতুন Repository তৈরি করুন।
2. এই জিপের সব ফাইল (`.github` ফোল্ডারসহ) সেই Repository-তে আপলোড করুন।
3. GitHub-এর **Actions** ট্যাবে যান এবং **Build Android APK** রান করুন।
4. বিল্ড শেষ হলে **Artifacts** থেকে `daily-study-routine-debug-apk` (`app-debug.apk`) ডাউনলোড করে আপনার ফোনে ইনস্টল করুন।

## পদ্ধতি ২: পিসিতে লোকালি APK তৈরি (Node.js + Android Studio / SDK থাকলে)
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
তৈরি হওয়া APK ফাইলটি পাবেন:
`android/app/build/outputs/apk/debug/app-debug.apk`
