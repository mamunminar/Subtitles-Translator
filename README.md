# Android Studio ছাড়া APK বানানো (GitHub দিয়ে)

1. github.com-এ বিনামূল্যে অ্যাকাউন্ট খুলুন, New repository বানান।
2. এই ফোল্ডারের সব ফাইল (.github ফোল্ডারসহ) repository-তে আপলোড করুন।
3. Actions ট্যাবে "Build APK" নিজে থেকে চলবে (৫-১০ মিনিট)।
4. শেষ হলে ওই run খুলে নিচে Artifacts থেকে subtitle-translator-apk নামান।
5. zip খুলে app-debug.apk ফোনে ইনস্টল করুন।

# নিজের কম্পিউটারে বানাতে
Node.js 20+ ও Android Studio (JDK 21) থাকলে:
npm install && npx cap add android && npx cap sync android && npx cap open android
তারপর Build > Build APK(s)।
