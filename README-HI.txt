CHAT & CALL - ANDROID APP PROJECT

Yeh Android Studio project hai, abhi compiled APK nahi hai.

IMPORTANT:
Aapki original ZIP mein Node.js server.js backend hai. Sirf index.html ko APK mein rakhne se login, OTP, chat aur calls kaam nahi karenge. Server ko pehle HTTPS hosting par deploy karna hoga.

APK banane ke steps:
1. Android Studio mein ChatCallAndroid folder open karein.
2. app/src/main/java/com/example/chatcall/MainActivity.java kholein.
3. APP_URL mein apne deployed server ka HTTPS address daalein.
4. Android Studio mein Build > Build Bundle(s) / APK(s) > Build APK(s) chunein.
5. APK app/build/outputs/apk/debug/app-debug.apk mein milega.

Backend run:
Node.js 18+ server par original server.js run karein. public folder ko server.js ke saath rakhein. HTTPS zaroori hai, khaaskar camera/microphone calls ke liye.

Security note: Original project prototype hai; ismein end-to-end encryption, push notifications aur production-level abuse protection nahi hai. OTP default test mode mein screen/terminal par dikh sakta hai. Public users ke liye deploy karne se pehle isko secure karein.
