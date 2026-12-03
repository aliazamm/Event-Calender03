# Event Calender M — Android WebView

## অ্যাপের তথ্য
- App name: Event Calender M
- Package: `com.eventcalenderm.webviewapp`
- Web App: `https://script.google.com/macros/s/AKfycbx10qxP0XUh3Yke0J2pU2mmDeHxSpeC4UbhluBQv6OJeOeeDXTZDrGEjOkrD_QzdhDq/exec`

## GitHub-এ Build করার নিয়ম
1. ZIP ফাইল Extract করুন।
2. GitHub-এ নতুন Repository তৈরি করুন।
3. Extract করা ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার Repository-র মূল (root) জায়গায় Upload করুন। `.github` ফোল্ডারটিও Upload করতে হবে।
4. Commit changes করুন।
5. Repository-র **Actions** ট্যাবে যান।
6. **Build Event Calender M APK** workflow নির্বাচন করুন।
7. **Run workflow** চাপুন (অথবা main/master-এ push হলে স্বয়ংক্রিয়ভাবে build হবে)।
8. Build সফল হলে workflow run খুলে নিচের **Artifacts** থেকে `Event-Calender-M-APK` ডাউনলোড করুন।
9. ZIP Extract করে `app-debug.apk` ফোনে Install করুন।

## প্রয়োজনীয় নোট
- প্রথমবার APK ইনস্টল করার সময় Android-এর অনুমতি চাইলে প্রয়োজন অনুযায়ী Allow করুন।
- ফাইল আপলোডে Android System File Picker ব্যবহৃত হয়; আলাদা করে সব ফাইলের স্টোরেজ অনুমতি লাগে না।
- Camera permission কেবল ওয়েবসাইট ক্যামেরা চাইলে চাওয়া হবে।
- ফোন নম্বরে ট্যাপ করলে সরাসরি কলের অনুমতি চাইতে পারে; অনুমতি না দিলে Dialer খুলবে।
- Share অপশনটি অ্যাপের উপরের ডানদিকের তিন-ডট মেনুতে।
- Google Apps Script Web App অবশ্যই ব্যবহারকারীদের জন্য সঠিকভাবে Deploy করা থাকতে হবে।
- অ্যাপটি Debug APK তৈরি করে। Play Store-এ প্রকাশ করতে হলে আলাদা signed release build প্রয়োজন।
