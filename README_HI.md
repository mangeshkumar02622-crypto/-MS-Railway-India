# M/S RAILWAY INDIA — Android source project

यह Kotlin + Jetpack Compose आधारित शुरुआती Android प्रोजेक्ट है। इसमें हिंदी/English UI, स्टेशन सर्च, ज़ोन फ़िल्टर, स्टेशन से स्टेशन कोड चुनना और ट्रेन के नमूना स्टॉप/रूट दिखाना शामिल है।

## जरूरी सच्चाई

इस ZIP में **पूरा भारतीय रेलवे डेटाबेस शामिल नहीं है**। `app/src/main/assets/stations.json` और `trains.json` में केवल सीमित नमूना रिकॉर्ड हैं। इन्हें जानबूझकर DEMO के रूप में चिह्नित किया गया है। पूरे और अद्यतन स्टेशन/ट्रेन डेटा के लिए भारत सरकार के OGD डेटा/API या अधिकृत रेलवे डेटा सेवा से नवीनतम डेटा और उपयोग की अनुमति/शर्तें जाँचकर जोड़ना होगा। लाइव रनिंग/प्लेटफॉर्म जानकारी इस ऑफलाइन नमूना डेटा से उपलब्ध नहीं होगी।

## APK कैसे बनाएं

1. कंप्यूटर पर Android Studio (नया स्थिर संस्करण) और JDK 17 स्थापित करें।
2. Android Studio → Open → इस `MsRailwayIndia` फ़ोल्डर को चुनें।
3. Gradle Sync पूरा होने दें।
4. Build → Build Bundle(s) / APK(s) → Build APK(s) चुनें।
5. APK सामान्यतः `app/build/outputs/apk/debug/app-debug.apk` में बनेगी।

## पूरा डेटा जोड़ना

JSON फ़ाइलें इस स्कीमा के अनुसार बदलें:

`stations.json`: `code`, `name`, `nameHi`, `zone`, `division`

`trains.json`: `number`, `name`, `from`, `to`, `stops[]`; हर stop में `code`, `arrival`, `departure`, `km`.

डेटा अपडेट करने से पहले स्टेशन कोड, ट्रेन शेड्यूल, लाइसेंस/उपयोग की शर्तें और अपडेट तारीख सत्यापित करें। बड़ी ट्रेन JSON फ़ाइलों के लिए Room/SQLite डेटाबेस और डाउनलोड/अपडेट प्रक्रिया लगाना बेहतर होगा।

## प्रोजेक्ट

- Package: `com.msrailwayindia.app`
- Minimum Android: API 24 (Android 7.0)
- UI: Jetpack Compose / Material 3
- Offline: assets में मौजूद JSON नमूना डेटा

## केवल मोबाइल फोन से APK बनाने का तरीका (GitHub Actions)

1. मोबाइल ब्राउज़र में https://github.com खोलें और अकाउंट में साइन इन करें।
2. नया Repository बनाएं। नाम `MS-Railway-India` रखें और Public या Private चुनें।
3. ZIP को फोन में Extract करें। Extract किए गए `MsRailwayIndia` फ़ोल्डर के अंदर की सभी फ़ाइलें और फ़ोल्डर Repository के root में अपलोड करें। `.github/workflows/build-apk.yml` भी अपलोड होना चाहिए।
4. GitHub Repository में `Actions` टैब खोलें। यदि workflow दिखे तो `Build M-S Railway India APK` चुनें और `Run workflow` दबाएं।
5. Build पूरा होने पर उसी workflow run के नीचे `Artifacts` में `MS-RAILWAY-INDIA-debug-apk` डाउनलोड करें। ZIP को Extract करें।
6. `app-debug.apk` खोलकर Android की अनुमति मिलने पर install करें। केवल अपनी बनाई हुई APK इंस्टॉल करें।

यदि `Actions` बंद हों, Repository के `Settings > Actions > General` में Actions को अनुमति दें। Build error आने पर Actions run के लाल error का स्क्रीनशॉट साझा करें।

## जरूरी सीमा

इस प्रोजेक्ट में अभी केवल नमूना स्टेशन/ट्रेन डेटा है। यह सभी भारतीय रेलवे स्टेशनों और सभी ट्रेनों का पूर्ण या लाइव आधिकारिक डेटाबेस नहीं है। वास्तविक और पूर्ण डेटा जोड़ने के लिए सत्यापित डेटासेट/अधिकृत API की जरूरत होगी। GitHub Actions से बनी यह debug APK परीक्षण/व्यक्तिगत इंस्टॉल के लिए है; Play Store वितरण के लिए अलग signed release build चाहिए।
