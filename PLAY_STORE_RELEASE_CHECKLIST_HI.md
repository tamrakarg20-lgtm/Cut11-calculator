# Play Store Release Checklist (Hindi)

यह प्रोजेक्ट Play Store submission की तैयारी के लिए है; यह अभी प्रकाशित नहीं हुआ है।

1. Android Studio में इस project को खोलें और Gradle sync करें।
2. Android SDK Platform 36 और compatible Build Tools इंस्टॉल करें।
3. ऐप को वास्तविक Android फोन पर टेस्ट करें: सामान्य जोड़/घटाव, प्रतिशत, दशमलव, बड़ी संख्याएँ, divide-by-zero, orientation और अलग-अलग स्क्रीन आकार।
4. Build > Generate Signed Bundle / APK > Android App Bundle चुनें।
5. अपनी release signing key बनाएं और उसे सुरक्षित offline backup में रखें। Keystore और password किसी के साथ साझा न करें।
6. Play Console में Developer name **Cut11** के साथ developer account बनाएं, नया ऐप बनाएं और generated .aab अपलोड करें।
7. Store listing में app name, short/full description, 512×512 icon, phone screenshots, category, support email और privacy policy URL दें।
8. Data safety और content rating forms को वास्तविक app behavior के अनुसार भरें।
9. Personal developer account के लिए Play Console द्वारा दिखाए गए testing/device verification steps पूरे करें।
10. Review के लिए submit करें। Google की मंजूरी के बाद ही ऐप Play Store पर उपलब्ध होगा।

ध्यान दें: Google Play पर नए ऐप के लिए 31 अगस्त 2026 से Android 16 / API 36 target आवश्यक है। इस प्रोजेक्ट का targetSdk 36 सेट किया गया है।
