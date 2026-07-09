# קיוסק — אוצר הספרים הממוחשב · ערוץ שחרורים

כאן מתפרסמות גרסאות מוכנות (`kiosk.zip`) של הקיוסק, שעמדות הקיוסק מושכות מהן **עדכון אוטומטי**.
למטה מדריך התקנה מלא. **אין צורך ב‑.NET** — הכל עצמאי (self‑contained).

- 📦 **הגרסה האחרונה:** [Releases](https://github.com/moshefurman/Kiosk-Releases/releases/latest)
- 💻 **קוד המקור:** https://github.com/moshefurman/Kiosk

---

## דרישות
- Windows 10/11 (64‑bit), הרשאות **מנהל**.
- לחסימת Ctrl+Alt+Del: Windows Enterprise / Education / IoT (פיצ'ר Keyboard Filter).

## התקנה
1. הורד את `kiosk.zip` מ‑**[Releases](https://github.com/moshefurman/Kiosk-Releases/releases/latest)**.
2. חלץ לתיקייה (בתוכה כבר `install.ps1`, `uninstall.ps1`, `harden.ps1`).
3. הכנס לאותה תיקייה את קבצי ההגדרות שלך — `Config\` ו‑`images\`.
4. פתח **PowerShell כמנהל** באותה תיקייה:
   ```powershell
   .\install.ps1 -KioskUser kiosk                 # הקיוסק ירוץ רק עבור המשתמש 'kiosk'
   .\install.ps1 -KioskUser kiosk -InstallDir D:\Kiosk
   ```
> **`-KioskUser`** קובע לאיזה משתמש הקיוסק שייך: השירות מפעיל את הקיוסק **רק** כשהמשתמש הזה מחובר.
> כל משתמש אחר (למשל מנהל) מקבל שולחן עבודה **רגיל בלי הגבלות**. (ריק = כל משתמש.)

השירות **KioskWatchdog** נרשם (הפעלה אוטומטית, הפעלה‑מחדש בכשל) ומפעיל את הקיוסק על שולחן עבודה מבודד.

## הפעלה (רישוי — נעילה למחשב) 🔑
בהפעלה הראשונה מוצג **מזהה מכונה**. שלח אותו לספק, קבל קוד הפעלה חתום עבור אותה מכונה, והזן אותו.
קוד של מחשב אחד לא יעבוד על אחר. (`Debug=1` ב‑`Settings.ini` עוקף — פיתוח בלבד.)

## הקשחת אבטחה 🔒 (פר‑משתמש)
המדיניות מוחלת **רק על המשתמש שתציין** — משתמשים אחרים נשארים רגילים:
```powershell
.\harden.ps1 -User kiosk                         # בלי Task Manager/Lock/Sign-out — למשתמש 'kiosk' בלבד
.\harden.ps1 -User kiosk -EnableKeyboardFilter   # חוסם Ctrl+Alt+Del (מנהלים פטורים; reboot + הרצה חוזרת)
.\harden.ps1 -User kiosk -AutoLogin -Password ***  # התחברות אוטומטית באתחול
.\harden.ps1 -User kiosk -Undo                   # ביטול
```
- **מקשים לחסימה** — `Config\Settings.ini` סעיף `[Security]` (`BlockWinKey`, `BlockAltTab`, ... `BlockKeys=PrintScreen,F1`). פעיל רק כשהקיוסק רץ (כלומר רק למשתמש הקיוסק).
- **שומר מסך** — `[ScreenSaver]` (`TimeOut` שניות, `HolyDays`, `File`) — עובד גם על השולחן המבודד.

## עדכון אוטומטי ♻️
השירות בודק את דף השחרורים ומתקין גרסה חדשה יותר לבד. ההגדרות, התמונות והרישיון נשמרים.

## יציאה מהקיוסק
**Ctrl+Alt+X** → שם + סיסמת Windows. יציאה תקינה: נסגר ונשאר סגור. חזרה: reboot או `Restart-Service KioskWatchdog`.

## הסרה
```powershell
.\uninstall.ps1
.\harden.ps1 -User kiosk -Undo
```

## פתרון תקלות
| תסמין | פתרון |
|-------|-------|
| הקיוסק לא עולה | ודא שאתה מחובר כמשתמש שהוגדר ב‑`-KioskUser` |
| מסך הפעלה חוזר | הקוד לא תואם למזהה המכונה |
| Ctrl+Alt+Del עובד | `harden.ps1 -User kiosk -EnableKeyboardFilter` (Enterprise/Education/IoT + reboot) |
| רץ בלי הגנות | `Debug=1` ב‑`Settings.ini` — הגדר `Debug=0` לייצור |
