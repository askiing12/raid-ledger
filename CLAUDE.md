# Raid Ledger

אתר לניהול סבבי רייד של קבוצת Lost Ark. עברית, RTL. קובץ אחד: HTML, CSS ו-JavaScript רגיל, בלי שלב build ובלי תלויות להתקנה. הנתונים המשותפים ב-Firebase Firestore, האתר ב-Netlify.

## קבצים
- `public/index.html`: כל האתר. רק התיקייה `public` עולה לאוויר.
- `firestore.rules`: עותק של חוקי Firestore. שינוי כאן **לא** משנה את Firebase. מעדכנים ידנית ב-Firebase Console, רק באישור בעל הריפו.
- `netlify.toml`: אומר ל-Netlify לפרסם את `public`.

## מבנה `public/index.html`
לפי הסדר. מחפשים לפי שם, לא לפי מספר שורה.
1. `<style>`: העיצוב. צבעי הבוסים לפי `body[data-boss]`.
2. HTML: מסך כניסה, תפריט, חמשת המסכים (`view-raids`, `view-roster`, `view-income`, `view-tiers`, `view-auction`), חלונות.
3. `<script>` ראשי: לכל נושא יש כותרת באותיות גדולות, למשל `STATE MANAGEMENT & STORAGE`, `HARD RULES & VALIDATION HELPERS`, `DRAG & DROP + RUN MANAGEMENT`, `AUCTION HOUSE ROTATION`.
4. `<script type="module">` בסוף: סנכרון Firebase.

דברים שחשוב לדעת:
- כל המצב ב-`appState`. אחרי שינוי: `saveState()` ואז `renderAll()`.
- רק מה שב-`SHARED_KEYS` מגיע לענן. שדה משותף חדש מוסיפים גם ל-`LATER_KEYS`, כדי שדף ישן שעוד פתוח אצל מישהו לא ימחק אותו.
- בענן נשמרים רק `stateJson` ו-`updatedAt`. החוקים דוחים כל שדה אחר.
- עריכות בו-זמניות מתמזגות ב-`mergeChanges`. לא עוקפים אותה, ולא כותבים לענן לפני שהגיע המצב הראשון ממנו.
- טקסט שמגיע ממשתמש עובר `escapeHtml` לפני שהוא נכנס ל-HTML.

## הרצה
פותחים את `public/index.html` בדפדפן. אין מה להתקין.

כל כתובת שאינה `eloquent-dolphin-9383a8.netlify.app` מתחברת לחדר `RAID-LEDGER-TEST`, ולמטה בתפריט כתוב "חדר בדיקות". קוד הכניסה בחדר בדיקות חדש: `test`.
- לא משנים את `LIVE_HOST`, `LIVE_ROOM` או `currentRoomId()` כדי להגיע לחדר האמיתי.
- אם כתובת האתר הרשמית משתנה, חייבים לעדכן את `LIVE_HOST` לפני המעבר. אחרת כל הקבוצה תגיע לחדר הבדיקות.
- חדר הבדיקות משותף לכל המפתחים. מי שצריך חדר לבד משנה את מזהה החדר בהגדרות.

## איך עובדים
- אין commit ישירות ל-`main`. כל מיזוג ל-`main` עולה לאתר החי.
- ענף חדש לכל שינוי, Pull Request, ואז בדיקה בכתובת ה-Deploy Preview של Netlify.
- אחרי שהבדיקה עברה, כל אחד מהמפתחים יכול למזג לבד. Claude ממזג רק אם המפתח ביקש במפורש.
- אם משהו נשבר באתר החי: קודם מחזירים גרסה קודמת ב-Netlify, ואז מתקנים בענף.
- לפני PR: לבדוק במחשב וברוחב טלפון, לוודא שאין שגיאות ב-Console, ולבדוק סנכרון בין שני חלונות.
- כל העלאה לאתר החי עולה קרדיטים ב-Netlify, אז עדיף לאחד כמה שינויים קטנים ל-PR אחד.

## לא נכנס לריפו
סיסמאות, מפתחות פרטיים (למשל service account), גיבויי נתונים וקובצי `.env`.
ה-`apiKey` של Firebase שבקוד הוא מזהה ציבורי ולא סוד. על הנתונים מגנים חוקי Firestore, לא קוד הכניסה לאתר, שנבדק רק בדפדפן.
