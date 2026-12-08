AMAR ELECTRICALS – GitHub / Render सेटअप

या ZIP मधील Amar_Electricals_Android_App फोल्डरमधील सर्व फाइल्स GitHub Repository च्या root मध्ये upload करा.

Render Web Service सेटिंग:
- Root Directory: Amar_Electricals_Android_App/server
- Runtime: Node
- Build Command: npm install
- Start Command: npm start
- Node: package.json मध्ये >=20

महत्त्वाचे:
1) SQLite आणि uploads टिकवण्यासाठी Render Persistent Disk जोडणे आवश्यक. Mount path: /var/data आणि Environment Variable DATA_DIR=/var/data ठेवा.
2) ADMIN_API_KEY साठी लांब, अंदाज न लावता येणारी गुप्त value सेट करा.
3) फक्त HTTPS वर वापरा.
4) WhatsApp notification साठी Meta WhatsApp Cloud API credentials स्वतंत्रपणे आवश्यक आहेत. नसल्यास विनंत्या online Inbox मध्ये साठतील; WhatsApp आपोआप येणार नाही.
5) या source मध्ये Push notification enrollment UI नाही. Push keys नसल्यास push चालणार नाही.
6) हा PWA आहे, Android APK नाही.
7) Production वापरापूर्वी security review, backup आणि privacy notice आवश्यक.
