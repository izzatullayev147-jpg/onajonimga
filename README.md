# Onajonimga — mehr bilan ❤️

To‘rt sahifali, telefon va kompyuterga mos tug‘ilgan kun sayti. HTML/CSS/JavaScript va Node.js ishlatilgan. Musiqa hamda effektlar Web Audio API orqali original tarzda yaratiladi; tashqi musiqa fayli talab qilinmaydi.

## Kompyuterda ishga tushirish

1. Node.js 18 yoki undan yangisini o‘rnating.
2. Loyiha papkasida terminal oching.
3. `.env.example` faylidan nusxa olib `.env` deb nomlang.
4. `.env` ichiga Twilio SID, Auth Token, Twilio raqami va SMS qabul qiluvchi telefon raqamini kiriting.
5. `npm start` buyrug‘ini bajaring.
6. Brauzerda `http://localhost:3000` manzilini oching.

## Telefonda sinash

ZIP faylni ochib, loyiha papkasini kompyuterda yoki Node.js ishlaydigan hostingda ishga tushiring. Faqat `index.html` faylini alohida ochish dizaynni ko‘rsatadi, ammo SMS yuborish uchun `server.js` ham ishlashi shart.

## SMS haqida muhim eslatma

Sayt yakunidagi **Tugatish** tugmasi `/api/finish` endpointiga murojaat qiladi. Server Twilio orqali aynan quyidagi SMSni yuboradi: **“Onangizga telefon qilishingiz mumkin”**. SMS yuborilishi uchun faol Twilio akkaunti, tasdiqlangan jo‘natuvchi raqami, balans va to‘g‘ri `.env` sozlamalari kerak. Twilio xizmati va SMS narxlari alohida. Maxfiy tokenlarni hech qachon `public` papkasiga joylamang yoki ZIPni ommaga ulashmang.

## Musiqa va ovozlar

Birinchi sahifadagi **Musiqani yoqish** tugmasi original, sokin pianino ohangini boshlaydi. Brauzerlar avtomatik ovozni cheklagani uchun bu tugma foydalanuvchi bosishi bilan audioni yoqadi. Quti ochilishi, sahifa almashishi va yakun tugmasi uchun ovoz effektlari ham brauzerda sintez qilinadi.

## Sahifalar

1. Bayramona kirish sahifasi va musiqa tugmasi.
2. Ikki marta bosib ochiladigan qizil sovg‘a qutisi, nurli yurak va mehrli so‘zlar.
3. “يَا نُورَ عَيْنِي” yozuvi va onajonga maktub.
4. Yakuniy “Tugatish” tugmasi va SMS yuborish.
