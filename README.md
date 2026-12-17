# 🪔 Ancient Wisdom, Modern Success

**Spirituality Meets Motivation** — પ્રાચીન કથાઓમાંથી આજના જીવન માટે પ્રેરણા.

39 વાર્તાઓ (લક્ષ્ય: 101) · 8 વિષયો: રામાયણ, મહાભારત, શ્રીકૃષ્ણ, પુરાણ કથાઓ, ઉપનિષદ, પ્રેરણાદાયી જીવનકથા, વિજ્ઞાન, ભગવાન સ્વામિનારાયણ.
દરેક વાર્તામાં: કથા · Motivational Topic · Life Lesson · Practical Example · Powerful Quote.

## Features
- વિષય પ્રમાણે ફિલ્ટર અને વાર્તા શોધ
- "આજની વાર્તા" (રોજ બદલાય છે)
- રીડર: વિભાગ ટૅબ, અક્ષર મોટા/નાના, પાછળની/આગળની વાર્તા (← → કી પણ ચાલે), રીડિંગ પ્રોગ્રેસ
- ♥ મારી પસંદ (બ્રાઉઝરમાં સેવ થાય છે), શેર / લિંક કૉપી, દરેક વાર્તાની પોતાની લિંક (`#s12`, ક્રમાંક કાર્ડ પર દેખાય છે તે જ)
- લાઇટ / ડાર્ક થીમ, મોબાઇલ ફ્રેન્ડલી

## App તરીકે ઇન્સ્ટોલ કરો
- Android / Windows / Mac (Chrome, Edge): "⬇ ઇન્સ્ટોલ" બટન દબાવો.
- iPhone / iPad (Safari): Share → Add to Home Screen.

`index.html`, `manifest.webmanifest`, `sw.js` અને ચાર icon ફાઇલ બધી repository ના root માં રાખવી.

## GitHub Pages પર ચલાવવાની રીત
1. GitHub પર નવી repository બનાવો (દા.ત. `ancient-wisdom`).
2. બધી ફાઇલ upload કરો.
3. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
4. 1-2 મિનિટ પછી લિંક: `https://<તમારું-username>.github.io/ancient-wisdom/`

લોકલમાં જોવા માટે `index.html` ને બ્રાઉઝરમાં ખોલો (ફૉન્ટ માટે ઇન્ટરનેટ જોઈએ).

## નવી વાર્તા ઉમેરવી
`index.html` માં `var DATA=` વાળી લાઇન શોધો. તેમાં `S` (વાર્તાઓ) અને `C` (વિષયો) છે.

```js
{c:"નામ", t:"વિષય/શીર્ષક", e:"🙏", g:["#ff9a3c","#e03131"],
 p:"કથા ... (નવા ફકરા માટે <br><br>)",
 m:"Motivational topic",
 l:"• શીખ 1<br>• શીખ 2",
 x:"Practical example",
 q:"સૂત્ર"}
```
પછી તે વાર્તાનો ક્રમાંક (S ની index, 0 થી શરૂ) સંબંધિત વિષયના `i:[...]` માં ઉમેરો. કુલ લક્ષ્ય બદલવું હોય તો `TOTAL=101` બદલો.

---
Created by **Prashant Thakar**
