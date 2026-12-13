# ESH – Websites & Applications

האתר של ESH (Eran Sara Hamdan) – אתר סטטי מהיר, ללא תלויות, על Firebase Hosting.

## מבנה
- `public/index.html` – כל האתר (HTML + CSS + JS בקובץ אחד)
- `public/assets/` – לוגו, אייקונים ותמונת שיתוף
- `firebase.json` – הגדרות Hosting וקאש

## הגדרות יצירת קשר
בתחתית `public/index.html` יש שני משתנים: `WHATSAPP` ו-`EMAIL`. ממלאים אותם והכפתורים והטופס מתחברים אוטומטית.

## פריסה
1. **אתר בדיקה** – כל push ל-`main` עולה אוטומטית לערוץ `test` ב-Firebase.
2. **אתר חי** – רק אחרי אישור: GitHub → Actions → **Deploy to LIVE** → Run workflow.

### הגדרה חד-פעמית
- Secret בשם `FIREBASE_SERVICE_ACCOUNT_ESH` (מפתח JSON של Service Account עם הרשאת Firebase Hosting Admin).
- אם מזהה הפרויקט ב-Firebase אינו `esh-projects` – Variable בשם `FIREBASE_PROJECT_ID` עם המזהה, ולעדכן גם את `.firebaserc`.

### פריסה ידנית מהמחשב
```
firebase hosting:channel:deploy test   # בדיקה
firebase deploy --only hosting         # חי
```
