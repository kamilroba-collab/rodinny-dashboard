# Rodinný dashboard

Nástěnný dashboard pro iPad Air 2 (Safari 15): hodiny, týdenní kalendář, počasí (Open-Meteo), pravidelné úkoly na dnešek a zítřek a úkoly rodiny.

Na telefonu (do 600 px šířky, nebo na šířku do 500 px výšky) se stejná stránka zobrazí jinak: všechny sekce pod sebou a ikony na pevné spodní liště.

Podržením prstu jde položka upravit nebo smazat (smazané je 30 dní v koši v Nastavení). Změny zapisuje Telegram bot, z kalendářů jen do rodinného. Funguje to, až to umí i skript kalendáře a bot; do té doby se úpravy nenabízejí.

Ikona Gustíka otevře chat s rodinným botem přímo na displeji. Zprávy předává skript kalendáře, bot je zpracuje stejně jako zprávy z Telegramu a odpověď se objeví v chatu. Chat je společný pro všechny displeje a ukazuje posledních 24 hodin; soukromé chaty z Telegramu v něm nejsou. Funguje to, až to umí i skript a bot.

Displej jde chránit PINem (Nastavení → PIN). Ověřuje ho skript kalendáře, stránka je jen klávesnice; zařízení si po zadání uloží vlastní token, takže se PIN zadává jednou. Změna PINu odhlásí ostatní zařízení.

Jeden soubor `index.html`, bez knihoven a bez buildu.

**Do repozitáře nepatří žádné tajné údaje.** Adresa kalendáře (Google Apps Script) a token Home Assistantu se zadávají v Nastavení dashboardu a ukládají se jen v prohlížeči iPadu.
