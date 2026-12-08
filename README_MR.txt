AMAR ELECTRICALS - FULL SOURCE PACKAGE (PWA + ONLINE BACKEND)

या पॅकेजमध्ये ग्राहकांसाठी आणि दुकानासाठी Android-installable PWA तसेच ग्राहकांच्या फाइल/तक्रारी online जमा करण्यासाठी Node.js backend आहे.

मुख्य सुविधा:
- ग्राहक सेवा, दुकान संपर्क आणि WhatsApp click-to-chat
- Print order: Gallery मधून image/PDF upload, B&W/Colour/Original निवड, copies
- फोटो Auto Enhance; OpenCV.js उपलब्ध असल्यास document edge detection/perspective crop चा प्रयत्न
- Online Help: उपकरणाचा फोटो + तक्रार ऑनलाइन सर्व्हरवर जमा
- Shop admin: PIN, विक्री, खर्च, stock, repair jobs, reports, CSV आणि JSON backup
- Online Inbox: server admin key वापरून ग्राहकांच्या print/help requests, attachments download आणि status update
- PWA install: Android Chrome मधून Install app

महत्त्वाचे: Online Upload वापरण्यासाठी server/ मधील backend Node.js 20+ वर deploy करणे आणि PWA त्याच HTTPS origin वर host करणे आवश्यक आहे. ZIP extract करून फोनमध्ये उघडल्याने online upload आपोआप सुरू होत नाही.

Backend setup:
1. Hosting/VPS वर Node.js 20+ वापरा.
2. server folder मध्ये जा.
3. npm install चालवा.
4. .env.example ची .env प्रत तयार करा.
5. ADMIN_API_KEY साठी लांब random secret सेट करा.
6. npm start चालवा.
7. HTTPS reverse proxy/hosting ने port 3000 सार्वजनिक HTTPS वर serve करा.
8. PWA files ह्याच origin वर host करा. /api/health उघडून {"ok":true} तपासा.

WhatsApp विषयी स्पष्टता:
- WhatsApp Business App स्वतःहून कोणत्याही website upload ला silent receive करत नाही.
- या build मध्ये customer files server Inbox मध्ये upload होतात.
- Optional WhatsApp Cloud API text alert साठी WA_ACCESS_TOKEN, WA_PHONE_NUMBER_ID आणि WA_NOTIFY_TO आवश्यक आहेत.
- WA_NOTIFY_TO हा Cloud API sender नंबरपेक्षा वेगळा WhatsApp recipient नंबर असणे आवश्यक आहे; Cloud API sender स्वतःलाच message करू शकत नाही.
- WhatsApp alert text-only आहे. Attachments Admin Inbox मधून download होतात. ग्राहकाने पाठवलेली फाइल तुझ्या WhatsApp Business chat मध्ये थेट येते असे समजू नये.

मर्यादा / अजून करावयाचे:
- हा signed APK नाही; PWA आहे.
- Android वर प्रत्यक्ष device testing या build मध्ये केलेली नाही.
- OpenCV.js बाहेरून load होते; इंटरनेट नसल्यास automatic perspective crop उपलब्ध नसेल. Basic image enhancement local browser मध्ये होते.
- WhatsApp Cloud API credentials, hosting आणि domain येथे configure केलेले नाहीत.
- Sales/stock/expenses/repair records अजून त्या browser/device च्या local storage मध्ये आहेत; अनेक मोबाईलमध्ये cloud sync नाही.
- Push notification backend endpoints उपलब्ध आहेत, पण VAPID enrollment UI configure केलेले नाही.
- Admin Inbox API key ने सुरक्षित आहे; production deployment पूर्वी HTTPS, backups, file retention, privacy notice, stronger admin authentication आणि security review करा.

पहिला local admin PIN: 1234 (Settings मधून बदला). सार्वजनिक वापरापूर्वी PIN बदला.
