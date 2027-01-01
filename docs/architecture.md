# Bar Mitzva — High-Level Product & Architecture

## מטרת המוצר
שירות ווב לשיחת וידאו אחד-על-אחד, שבה שני המשתתפים רואים זה את זה ושניהם צופים באותו מסמך טקסט קבוע. המסמך לקריאה בלבד; המשתתפים יכולים לגלול יחד ולסמן קטעי טקסט. אין עריכה משותפת של תוכן המסמך.

## החלטות מוצר
- בכל חדר שני משתתפים לכל היותר.
- שיחת אודיו ווידאו דו-כיוונית, יעד איכות 720p.
- WebRTC במצב P2P כברירת מחדל; TURN relay רק כאשר חיבור ישיר נכשל.
- קהל יעד עיקרי: ישראל.
- יעד עומס: עד 50 שיחות פעילות במקביל (100 משתמשים), שיא מזדמן ולא עומס רציף.
- משך שיחה ממוצע משוער: 60 דקות.
- במערכת מספר מסמכים; כל חדר משויך למסמך ולגרסה מסוימים.
- המסמך משותף לקריאה בלבד. שני המשתתפים יכולים לגלול ומיקום הגלילה מסונכרן.
- שני המשתתפים יכולים לבחור/להדגיש טקסט. הסימונים של שני הצדדים מוצגים לשניהם.
- הסימונים זמניים ונמחקים בסיום החדר. אין לשמור אותם ב-PostgreSQL.

## ארכיטקטורה מוצעת
- Frontend: Next.js + React + TypeScript.
- Backend: Node.js + TypeScript + Socket.IO עבור signaling וסנכרון מצב החדר.
- Authentication: Hamikdash Auth ב-Cloudflare Workers + D1, כספק זהויות חיצוני יחיד. אין לממש login/password/OAuth מקומיים ב-Bar Mitzva.
- Database: PostgreSQL עבור מיפוי משתמשים מקומי, מסמכים, גרסאות, חדרים, משתתפים ו-sessions מקומיים. אין לשמור סיסמאות של ספק הזהות.
- Media: WebRTC P2P; שרת האפליקציה אינו מעביר מדיה כאשר P2P עובד.
- NAT traversal: Coturn כשרת STUN/TURN; TURN משמש fallback בלבד.
- Edge: Nginx או reverse proxy מנוהל עבור HTTPS/WSS וניתוב.
- Deployment: Docker Compose בשלב הראשון. Redis אינו נדרש במופע API יחיד; יידרש adapter/Redis אם נריץ כמה מופעי API.

## זרימת שיחה
1. משתמש מאומת יוצר חדר או מצטרף באמצעות קישור/קוד הזמנה.
2. השרת מאמת הרשאה ומגביל את החדר לשני משתתפים.
3. השרת טוען את המסמך והגרסה המשויכים לחדר.
4. המשתתפים מחליפים WebRTC offer/answer ו-ICE candidates דרך Socket.IO.
5. המדיה עוברת P2P ככל האפשר; TURN משמש כאשר אין נתיב ישיר.
6. אירועי גלילה וסימונים מועברים דרך Socket.IO ומוחלים בשני הדפדפנים.
7. ביציאה/סיום החדר מנקים את מצב הסימונים הזמני.

## סנכרון מסמך
- מסמכים וגרסאות immutable בזמן שחדר פעיל.
- גלילה תיוצג באמצעות מזהה בלוק/פסקה ומיקום יחסי בתוך הבלוק, ולא באמצעות scrollTop מוחלט בלבד.
- שני הצדדים רשאים לשלוט בגלילה. עדכון אחרון תקף מנצח; משתמשים ב-throttle, sequence number ו-echo suppression למניעת לולאות.
- סימון יישמר כאובייקט זמני הכולל block ID, offsets, participant ID, צבע ומזהה סימון. יש להציג סימונים של שני המשתתפים בנפרד.

## פריסה ותפעול
Docker Compose מומלץ כדי לקבע גרסאות ולהריץ סביבה עקבית. שירותים אפשריים: web, api, postgres, coturn, nginx. יש לשמור נתונים מתמשכים של PostgreSQL ב-volume, לאחסן secrets ב-environment/secret manager ולא להכניסם ל-Git.
יש לוודא שספק ה-VPS מאפשר UDP, תעבורת TURN ופתיחת פורטי relay. אין להניח ששרת זול יחיד יעמוד בכל תרחיש שבו כל השיחות עוברות דרך TURN.

## ביצועים וקיבולת
- יעד בדיקה: 50 חדרים / 100 משתמשים בו-זמנית.
- וידאו יעד: 1280x720, כ-24–30 FPS, bitrate אדפטיבי; להתחיל סביב 1–1.5 Mbps לכל צד ולכוונן לפי בדיקות.
- יש למדוד שיעור שימוש ב-TURN, תעבורה, CPU, RAM, packet loss, jitter וזמני התחברות.
- P2P מפחית עומס שרת, אך TURN יכול לייצר תעבורה משמעותית. יש לבדוק תרחישי fallback מעורבים.

## אבטחה
- HTTPS/WSS בלבד.
- מזהה משתמש נגזר מה-session המאומת בצד השרת; אין לסמוך על userId שנשלח מהלקוח.
- קישורי הזמנה אקראיים, מוגבלי זמן וניתנים לביטול.
- בדיקת חברות והרשאות בכל אירוע Socket.IO.
- הגבלת קצב וגודל payload לאירועי scroll/highlight.
- הגבלת חדר לשני משתתפים.
- מניעת XSS בתוכן מסמכים, הגנה מפני CSRF לפי שיטת האימות, סיסמאות עם Argon2id אם יש סיסמאות מקומיות.
- TURN credentials זמניים; אין לחשוף סוד קבוע בדפדפן.
- גיבויים ל-PostgreSQL וניטור שירותים.

## לא כלול בגרסה הראשונה
עריכת מסמך בזמן שיחה, יותר משני משתתפים, הקלטת שיחות, שמירת סימונים לאחר סיום החדר, SFU/media server.

## הנחות פתוחות לאימות
בחירת ספק VPS ומיקום שרת קרוב לקהל הישראלי; מדיניות אימות משתמשים והזמנות; פורמט התוכן הסופי (HTML בטוח או JSON של בלוקים); בדיקות תאימות דפדפנים ו-fallback להצגת highlights.


## אימות משתמשים — Hamikdash Auth
ספק הזהויות של המוצר הוא [puzolabs/hamikdash-auth](https://github.com/puzolabs/hamikdash-auth), שרץ בנפרד על Cloudflare Workers ומשתמש ב-D1 שלו. Bar Mitzva אינו ניגש ישירות ל-D1 ואינו מנהל סיסמאות, OAuth או אימות משתמשים בעצמו.

התחברות לאתר נפרד מתבצעת ב-Authorization Code + PKCE (S256):
1. ה-Backend שלנו יוצר state ו-code_verifier אקראיים ושומר אותם זמנית בצד השרת.
2. הדפדפן מופנה ל-`GET /api/auth/client/authorize` אצל Hamikdash Auth, עם redirect_uri מדויק, code_challenge ו-code_challenge_method=S256.
3. Hamikdash Auth מטפל בהתחברות הקיימת ומחזיר את הדפדפן ל-callback המוגדר מראש עם code ו-state.
4. ה-Backend מאמת state ומחליף את הקוד ב-`POST /api/auth/client/token` (server-to-server) עם code_verifier ו-redirect_uri.
5. ה-Backend שומר את ה-Bearer token בצד השרת בלבד, מאמת משתמש דרך `GET /api/auth/client/me`, ומנפיק session cookie מקומי ל-Bar Mitzva.
6. Logout מבטל את ה-token מול `POST /api/auth/client/signout` ומבטל גם את ה-session המקומי.

ה-token של Hamikdash Auth הוא opaque token חתום ומגובה ב-session שניתן לביטול ב-D1; אין להתייחס אליו כ-JWT ואין לחשוף אותו ל-JavaScript בדפדפן. ה-token תקף עד 30 ימי חוסר פעילות ומתארך בשימוש. `/me` מוגבל ל-30 בקשות לדקה לכל token, לכן יש להשתמש ב-cache קצר בצד השרת ולשמור על יכולת רענון/ביטול.

יש להוסיף את ה-callback המדויק של Bar Mitzva ל-`ALLOWED_REDIRECT_URIS` בהגדרות Cloudflare של Hamikdash Auth. הרשימה נבדקת בהתאמה מדויקת; HTTPS בלבד, ללא wildcard וללא custom scheme. אין לשתף cookies בין subdomains. פרטי המימוש והחוזה המלאים נמצאים ב-`docs/development-spec.md` ובמסמכי Hamikdash Auth.
