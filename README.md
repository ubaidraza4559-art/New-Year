# Happy New Year 2027 — ft.fav ♥

Static website, no build needed. Sirf `index.html` + `pics/` folder.

## Flow
Loading surprise → midnight invitation (clock) → 10–1 countdown →
confetti Happy New Year 2027 reveal → 2026 photo memories →
4 balloon wishes → envelope letter → fireworks finale (tap the sky).

## Pics lagana
`pics/` folder mein ye files rakho:
- `pics/1.jpg`
- `pics/2.jpg`
- `pics/3.jpg`
- `pics/4.jpg`
- `pics/5.jpg`

Pic na ho to khoobsurat placeholder khud show hota hai, website nahi rukti.
Captions / wishes / letter change karne ke liye `index.html` ke script mein
sab se upar `CONFIG` wala hissa edit karo (wahan "EDIT HERE" likha hai).

## Song (optional)
Apni pasand ki `song.mp3` isi folder mein rakho, phir CONFIG mein
`musicSrc: "song.mp3"` kar do. Music button wohi bajayega.

## GitHub / Vercel par lagana
1. GitHub par new repo banao (masalan `new-year-ftfav`).
2. Is folder ki saari files repo mein upload/push karo
   (`index.html`, `README.md`, `pics/` folder).
3. Vercel → Add New Project → woh repo import karo.
4. Framework preset: **Other**. Build command khaali rakho. Deploy.
5. Jo link mile, wohi ft.fav ko bhejna hai. Koi login nahi lagega.
