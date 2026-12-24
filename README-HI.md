# CAPCUT PRO INDIA — PWA + Android starter

यह शुरुआती प्रोजेक्ट पैकेज है, प्रकाशित ऐप या तैयार APK नहीं। इसमें एक काम करने वाला वीडियो-पिकर/प्रीव्यू PWA और उसी वेब UI को खोलने वाला Android WebView प्रोजेक्ट है।

## 1) Chrome पर PWA प्रकाशित करना (GitHub Pages)

1. GitHub पर लॉगिन करें और नया **Public repository** बनाएँ, नाम `capcut-pro-india` रखें।
2. इस ZIP को extract करके इसकी सभी फाइलें repository के root में upload करें। `.github` folder भी शामिल करें।
3. `Settings → Pages → Build and deployment` में **GitHub Actions** चुनें।
4. `Actions` टैब में `Deploy PWA to GitHub Pages` workflow सफल होने दें।
5. GitHub Pages URL `https://YOUR-USERNAME.github.io/capcut-pro-india/` जैसा होगा।
6. Android Chrome में URL खोलें → ⋮ → **Install app** या **Add to Home screen**।

## 2) APK बनाना (GitHub Actions से, फोन पर भी)

1. उसी repository में `Actions` टैब खोलें।
2. `Build Android APK` workflow चुनें → `Run workflow` दबाएँ।
3. सफल build के बाद workflow run के नीचे **Artifacts** में `capcut-pro-india-debug-apk` डाउनलोड करें।
4. ZIP extract करके `app-debug.apk` इंस्टॉल करें। Android पूछे तो इस स्रोत से install की अनुमति दें।

यह debug APK टेस्टिंग के लिए है। Play Store/public distribution के लिए release signing, privacy policy, app testing और store requirements अलग से पूरी करनी होंगी।

## 3) अभी क्या काम करता है?

- वीडियो फाइल चुनना और डिवाइस पर preview/play/pause करना।
- PWA manifest और service worker; hosting पर HTTPS मिलने के बाद install prompt/browser install उपलब्ध।
- Android WebView wrapper में वही UI और Android file chooser।

## 4) अभी क्या शामिल नहीं है?

यह पूर्ण वीडियो एडिटर नहीं है। ट्रिम/स्प्लिट/मर्ज, 56 इफेक्ट, 60 फिल्टर, ऑडियो मिक्सिंग, transitions और वास्तविक MP4/4K rendering अभी implement नहीं हैं। इन्हें अलग native/video-processing engine के साथ बनाना होगा। 4K export डिवाइस की क्षमता पर निर्भर करेगा।

## 5) जरूरी सावधानी

- यह स्वतंत्र प्रोजेक्ट है; CapCut/ByteDance से संबद्ध नहीं।
- नाम/लोगो/ब्रांडिंग प्रकाशित करने से पहले ट्रेडमार्क और अधिकार जाँचें।
- यूज़र वीडियो डिवाइस पर ही preview होता है; इस starter में वीडियो सर्वर पर upload नहीं होता।
