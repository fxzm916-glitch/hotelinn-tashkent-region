HOTELINNTASHKENT REGION — HTML

GitHub Pages uchun:
1. ZIP faylni oching.
2. hotelinn-tashkent-region papkasidagi index.html va assets papkasini repository rootiga yuklang.
3. GitHub → Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Custom domain uchun Settings → Pages → Custom domain bo‘limiga domeningizni kiriting va registrar DNS yozuvlarini GitHub ko‘rsatmasiga ko‘ra sozlang.

Yangilanishlar:
- To‘q yashil premium ranglar.
- Sahifa, karta, hover va scroll animatsiyalari.
- OpenStreetMap/Leaflet interaktiv xaritasi va hudud markerlari.
- Mehmonxona rasmlari <img> orqali yuklanadi; yuklanmasa assets/hotel-fallback.svg ko‘rsatiladi.
- Admin panelda rasmni optimallashtirib almashtirish va yangi obyekt qo‘shish.
- Takrorlangan o‘sish bloki va tasdiqlanmagan sertifikat nomlari olib tashlangan.

ADMIN DEMO
Parol: region2026

Admin rasmlari va qo‘shilgan obyektlar hozircha faqat shu brauzer localStorage xotirasida saqlanadi. Barcha tashrif buyuruvchilar va qurilmalarda ko‘rinishi uchun Supabase/Firebase Storage, ma’lumotlar bazasi va server-side autentifikatsiya ulash kerak.

Google Fonts, Leaflet, OpenStreetMap xarita plitkalari va Unsplash rasmlari internet talab qiladi. GitHub Pages’da xarita va tashqi rasmlar ishlashi uchun internet aloqasi zarur.
