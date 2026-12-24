# Shohjahon & Yasmina — online taklifnoma (yashil akvarel uslub)

Statik sayt: `index.html` + rasmlar + musiqa. Server kerak emas.

## Fayllar
| Fayl | Nima |
|---|---|
| index.html | Butun sayt. Ma'lumotlar `const CONFIG = {...}` ichida |
| parda.jpg, manzara.jpg | Ochilish pardasi va asosiy manzara |
| parda-tepa.png, gullar.png, kapalak.png, qush.png | Shaffof bezaklar |
| music.m4a | Fon musiqasi |

## Ma'lumotlarni o'zgartirish
`index.html` → `CONFIG`: ismlar, oila, sana, manzil, xarita havolalari, karta raqami, musiqa.
Shaxsiy havola: `.../?mehmon=Akmal aka`

## GitHubga yuklash va havola olish
```bash
git init
git add .
git commit -m "Taklifnoma"
git branch -M main
git remote add origin https://github.com/USERNAME/shohjahon-yasmina.git
git push -u origin main
```
Keyin GitHub'da: **Settings → Pages → Branch: main / (root) → Save**.
Havola: `https://USERNAME.github.io/shohjahon-yasmina/`

## Tilaklar
"Tilaklar" bo'limida Telegramga o'tish tugmasi bor (`id="wishBtn"`). Havolani `index.html` ichida o'zgartirishingiz mumkin.

Rasm va musiqa har biri ~500 KB dan oshmasa, telefonda tez ochiladi.
