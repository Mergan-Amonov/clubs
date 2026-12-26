# TIU talabalar klublari sayti

Mustaqil statik sayt: 47 ta klub, 3 til (UZ / EN / RU), qidiruv va yoʻnalish boʻyicha filtr.
Server, maʼlumotlar bazasi va build kerak emas: fayllarni istalgan statik hostingga yuklash yetarli.

## Fayllar
- `index.html` — sahifa (dizayn + kod)
- `data.js` — barcha klublar maʼlumoti (3 tilda). Klub qoʻshish, oʻchirish yoki tahrirlash shu yerda.
- `img/logos/` — klublarning haqiqiy logotiplari
- `img/tiu-globe.png` — kartochka fonidagi TIU globusi
- `img/tiu-logo.png` — TIU logotipi

## Klub qoʻshish
`data.js` ichidagi `"clubs"` roʻyxatiga yangi blok qoʻshing:
```js
{
 "id": "chess2", "area": "sport",            // area: law, debate, biz, it, psy, lang, arts, sport, org
 "logo": "logos/chess2.jpg",                 // haqiqiy logotip; null bo'lsa TIU uslubidagi nomli kartochka chiqadi
 "initials": "SH",
 "name":  {"uz": "...", "en": "...", "ru": "..."},
 "desc":  {"uz": "...", "en": "...", "ru": "..."},
 "meta":  {"uz": "", "en": "", "ru": ""},
 "links": {"uz": [{"href": "https://t.me/...", "text": "Klub kanali"}], "en": [...], "ru": [...]}
}
```
Klublar soni va yoʻnalishlar soni avtomatik hisoblanadi.

## Lokal koʻrish
`index.html` ni brauzerda ochish kifoya.

## Subdomen ulash (GitHub Pages)
1. Repo → Settings → Pages → Source: `main` branch, `/ (root)`.
2. Custom domain: `clubs.tiu.uz` (repo ildizida `CNAME` fayli paydo boʻladi).
3. tiu.uz DNS paneliga (IT boʻlimi) yozuv qoʻshiladi:
   `clubs  CNAME  <github-username>.github.io.`
4. DNS tarqalgach "Enforce HTTPS" ni yoqing.

Til havolasi: `?lang=uz`, `?lang=en`, `?lang=ru`.

## Logotip almashtirish
Klubning haqiqiy logotipi chiqsa: faylni `img/logos/<id>.jpg` (yoki .png) qilib saqlang va `data.js` da shu klubning `"logo"` qatoriga
`"logos/<id>.jpg"` yozing. Logotipi yo'q klublarda TIU ko'k fonida klub nomi chiqadi.

## Klubning toʻliq maʼlumoti (kartochka bosilganda ochiladigan oyna)
`data.js` dagi klub blokiga quyidagilarni qoʻshing (har biri 3 tilda):
```js
 "about":  {"uz": ["1-xatboshi", "2-xatboshi"], "en": [...], "ru": [...]},
 "fields": {"uz": [["Soha", "..."], ["Klub rahbari", "..."], ["Faoliyat jadvali", "..."],
                   ["Aʼzolik tartibi", "..."], ["Soʻnggi yutuqlar", "..."]], "en": [...], "ru": [...]},
 "join":   "https://t.me/...",          // "Telegram orqali qoʻshilish" tugmasi
 "photo":  "photos/<id>.jpg"            // oʻng tomondagi rasm; boʻlmasa logotip chiqadi
```
`about` boʻlmasa qisqa tavsif, `fields` boʻlmasa faqat yoʻnalish koʻrsatiladi.
Har bir klubning oʻz havolasi bor: `.../index.html#<id>`, masalan `#yak`.
