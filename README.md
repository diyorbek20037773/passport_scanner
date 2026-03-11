# 🛂 Bojxona Nazorati - Passport Scanner

O'zbekiston Respublikasi biometrik pasportlari (ICAO 9303 TD3 standarti) MRZ zonasini avtomatik skanerlash, o'qish va ma'lumotlarni tekshirish uchun mo'ljallangan professional web-ilova. Loyiha "Targeting and Risk Monitoring Department" uchun ishlab chiqilgan.

## 🌟 Asosiy Imkoniyatlar

* **Real vaqtda skanerlash:** Kompyuter yoki smartfon kamerasi orqali pasportning MRZ qismini avtomatik kesib olish.
* **Yuqori aniqlik (OCR):** PaddleOCR dvigateli yordamida yozuvlarni yuqori aniqlikda o'qish.
* **To'liq ma'lumot:** Pasport raqami, JSHSHIR (PINFL), ism-sharif, tug'ilgan sana, amal qilish muddati, jins va davlat kodlarini avtomatik ajratib olish.
* **Zamonaviy UI:** Tailwind CSS yordamida yozilgan, ham telefon, ham kompyuter ekranlariga moslashuvchan (responsive) oq fonli toza interfeys.
* **Tezkor Backend:** FastAPI asosida qurilgan asinxron va yengil server.

## 🛠 Texnologiyalar

* **Frontend:** HTML5, CSS3 (Tailwind CSS), Vanilla JavaScript
* **Backend:** Python, FastAPI, Uvicorn
* **AI / OCR:** PaddleOCR, OpenCV
* **Deploy:** Docker, Railway.app (tayyorlangan)

## 📁 Loyiha Strukturasi

```text
passport-scanner/
├── server.py             # FastAPI backend server logikasi
├── index.html            # Frontend UI (Kamera va Natijalar)
├── requirements.txt      # Python kutubxonalar ro'yxati
├── Dockerfile            # Railway/Server uchun Docker sozlamalari
└── .gitignore            # Git qolib ketishi kerak bo'lgan fayllar# passport_scanner
# passport_scanner
