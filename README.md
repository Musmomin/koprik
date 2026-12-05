# Ko'prik til maktabi

O'zbek tilida so'zlashuvchilar uchun chet tilini oson o'rgatadigan veb-dastur. Hozircha ingliz va rus tillari.

- 6 ta hayotiy mavzu, har tilda 48 ta so'z va ibora: rasm, ovoz, o'zbek lotin harflarida o'qilishi, misol gap.
- 5 xil mashq: ma'nosini tanlash, eshitib topish, teskari tanlash, yozish (ingliz tilida), ovoz chiqarib aytish.
- Kartochka qutisi (Leitner usuli): to'g'ri topilgan so'z keyingi bo'limga o'tadi (ertaga, 3 kun, hafta, 2 hafta, oy), xato qilingani o'sha kuni yana takrorlanadi.
- AI ustoz va "yana misollar" (Claude orqali, ixtiyoriy).

## Tuzilishi

Hammasi bitta `index.html` faylida. Yangi til qo'shish uchun `const L={...}` ichiga yangi til bloki qo'shiladi
(`name`, `adj`, `lc`, `bcp`, `typ` va 6 ta mavzu). Dvigatelni o'zgartirish shart emas.

## Ishga tushirish

Faylni brauzerda oching. Claude artifact sifatida ochilganda qo'shimcha imkoniyatlar ishlaydi:
natijalarni akkauntda saqlash, Claude ovozi, mikrofon orqali gapirish, AI ustoz.
Oddiy brauzerda natijalar shu brauzerda saqlanadi, ovoz brauzerning o'zidan chiqadi.

## Qarorlar (Kengash, 2026-12-05)

- Bepul, serversiz; avval kunlik qaytish (retention) tekshiriladi.
- AI faqat qo'shimcha, asosiy darslar AI'siz va tez ishlaydi.
- Keyingi qadamlar: bir hafta sinov, keyin Telegram bot versiyasi va yangi tillar.
