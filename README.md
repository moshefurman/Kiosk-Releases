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
3. הכנס לאותה תיקייה את קבצי ההגדרות שלך — `Config\` ו‑`images\` (אותם קבצים של הגרסה הישנה).
4. פתח **PowerShell כמנהל** באותה תיקייה:
   ```powershell
   .\install.ps1                       # מתקין ל-C:\Program Files\Kiosk
   .\install.ps1 -InstallDir D:\Kiosk  # או מיקום אחר
   ```
זה מעתיק את הכל ורושם את השירות **KioskWatchdog** (הפעלה אוטומטית, הפעלה‑מחדש בכשל). השירות מפעיל
את הקיוסק על שולחן עבודה מבודד בתוך הסשן של המשתמש המחובר.

## הפעלה (רישוי — נעילה למחשב) 🔑
בהפעלה הראשונה מוצג **מזהה מכונה**. שלח אותו לספק, קבל קוד הפעלה חתום עבור אותה מכונה, והזן אותו.
קוד של מחשב אחד לא יעבוד על אחר. (`Debug=1` ב‑`Settings.ini` עוקף — פיתוח בלבד.)

## הקשחת אבטחה 🔒
```powershell
.\harden.ps1                                       # מדיניות: בלי Task Manager/Lock/Sign-out/החלפת משתמש
.\harden.ps1 -EnableKeyboardFilter                 # חוסם Ctrl+Alt+Del (reboot + הרצה חוזרת)
.\harden.ps1 -AutoLogin -User kiosk -Password ***    # התחברות אוטומטית באתחול
.\harden.ps1 -Undo                                 # ביטול
```
- **מקשים לחסימה** — `Config\Settings.ini` סעיף `[Security]` (`BlockWinKey`, `BlockAltTab`, ... `BlockKeys=PrintScreen,F1`). `1` חוסם, `0` מתיר.
- **שומר מסך** — `[ScreenSaver]` (`TimeOut` שניות, `HolyDays`, `File`) — עובד גם על השולחן המבודד.

## עדכון אוטומטי ♻️
השירות בודק את דף השחרורים ומתקין גרסה חדשה יותר לבד. ההגדרות, התמונות והרישיון נשמרים.

## יציאה מהקיוסק
**Ctrl+Alt+X** → שם + סיסמת Windows. יציאה תקינה: נסגר ונשאר סגור. חזרה: reboot או `Restart-Service KioskWatchdog`.

## הסרה
```powershell
.\uninstall.ps1
.\harden.ps1 -Undo
```

## פתרון תקלות
| תסמין | פתרון |
|-------|-------|
| מסך הפעלה חוזר | הקוד לא תואם למזהה המכונה |
| השירות רץ אך אין UI | חייב משתמש **מחובר** בסשן פעיל |
| Ctrl+Alt+Del עובד | `harden.ps1 -EnableKeyboardFilter` (Enterprise/Education/IoT + reboot) |
| רץ בלי הגנות | `Debug=1` ב‑`Settings.ini` — הגדר `Debug=0` לייצור |
