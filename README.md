# Rodinný dashboard

Nástěnný dashboard pro iPad Air 2 (Safari 15): hodiny, týdenní kalendář, počasí (Open-Meteo), pravidelné úkoly na dnešek a zítřek a úkoly rodiny.

Na telefonu (do 600 px šířky, nebo na šířku do 500 px výšky) se stejná stránka zobrazí jinak: všechny sekce pod sebou a ikony na pevné spodní liště.

Podržením prstu jde položka upravit nebo smazat (smazané je 30 dní v koši v Nastavení). Změny zapisuje Telegram bot, z kalendářů jen do rodinného. Funguje to, až to umí i skript kalendáře a bot; do té doby se úpravy nenabízejí.

Displej jde chránit PINem (Nastavení → PIN). Ověřuje ho skript kalendáře, stránka je jen klávesnice; zařízení si po zadání uloží vlastní token, takže se PIN zadává jednou. Změna PINu odhlásí ostatní zařízení.

Jeden soubor `index.html`, bez knihoven a bez buildu.

**Do repozitáře nepatří žádné tajné údaje.** Adresa kalendáře (Google Apps Script) a token Home Assistantu se zadávají v Nastavení dashboardu a ukládají se jen v prohlížeči iPadu.
