# Ігри Svit Academy — games.svitacademy.com

Окремий сайт-бібліотека інтерактивних HTML-ігор. Ізольований від основного
сайту svitacademy.com, тож ігри ніколи не зашкодять головному сайту.

## Структура

```
svitacademy-games/
├── index.html                      ← бібліотека (список усіх ігор)
├── assets/
│   ├── games.js                    ← КАТАЛОГ ІГОР (редагувати тут)
│   ├── library.css                 ← стилі бібліотеки
│   └── logo-mark.png, favicon-*
├── games/
│   └── moie-pershe-znaiomstvo/
│       ├── index.html              ← сама гра
│       └── assets/                 ← 30 картинок гри (див. файл-підказку в папці)
├── _headers, 404.html, robots.txt
```

## Як додати НОВУ гру (на майбутнє)

1. Створи папку `games/назва-гри/` і поклади туди `index.html` гри
   (усі її картинки — у `games/назва-гри/assets/`).
2. Відкрий `assets/games.js` і додай один блок:

```js
{
  title: "Назва гри",
  slug: "назва-гри",              // = назва папки, латиницею
  desc: "Короткий опис.",
  ages: "5–7 років",
  tag: "Тема",
  cover: "games/назва-гри/assets/cover.jpg"   // або прибери рядок
}
```

3. Залий у GitHub — картка з’явиться в бібліотеці автоматично.
   Адреса гри: `games.svitacademy.com/games/назва-гри/`

## Картинки першої гри

Гра «Моє перше знайомство» чекає 30 зображень у
`games/moie-pershe-znaiomstvo/assets/` — точні назви у файлі
`ПОКЛАСТИ-СЮДИ-КАРТИНКИ.txt` там же. Поки їх немає — гра працює,
а на місці фото м’яка заставка.

## Як опублікувати як піддомен games.svitacademy.com

1. Створи НОВИЙ репозиторій на GitHub (напр. `svitacademy-games`) і залий
   туди вміст цієї папки (через GitHub Desktop, як робили з основним сайтом).
2. Cloudflare → Workers & Pages → **Create** → **Pages** → Connect to Git →
   обери репозиторій `svitacademy-games`. Build command — порожньо,
   Output directory — `/` (корінь). Deploy.
3. У новому проєкті: **Custom domains** → **Set up a custom domain** →
   введи `games.svitacademy.com` → Cloudflare сам додасть потрібний CNAME
   (домен уже в Cloudflare). Через кілька хвилин піддомен запрацює.
```
