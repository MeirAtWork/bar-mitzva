# Bar Mitzva — מפרט פיתוח מלא למתכנת

גרסה 1.0 — בסיס למימוש MVP

## 1. מטרות ודרישות
מערכת web לשיחת וידאו 1:1 עם מסמך משותף לקריאה בלבד. שני המשתתפים יכולים לגלול ולסמן טקסט. אין עריכת מסמך בזמן שיחה. הסימונים זמניים ונמחקים בסיום החדר.

דרישות: שני משתתפים לכל היותר; אודיו ווידאו דו-כיווניים; יעד 720p; WebRTC P2P עם TURN fallback; מספר מסמכים וגרסאות; גלילה משותפת לשני הכיוונים; סימונים משותפים; 50 חדרים/100 משתמשים במקביל כיעד שיא מזדמן.

לא כלול ב-MVP: הקלטה, עריכת מסמכים, חדרים קבוצתיים, chat, SFU, שיתוף מסך ושמירת highlights היסטורית.

## 2. Stack ופריסה
Node.js LTS + TypeScript, Next.js + React, Socket.IO, PostgreSQL, Coturn, Nginx/reverse proxy, Docker Compose. בדיקות עם Vitest/Jest ו-Playwright; בדיקות עומס עם k6 וכלי WebRTC מתאים.

Compose כולל web, api, db, turn ו-proxy. ל-Postgres volume מתמשך, healthchecks, restart policies, log rotation, resource limits ו-backups. אין צורך ב-Redis במופע API יחיד. בריבוי מופעי API יש להוסיף Redis adapter ל-Socket.IO ולתכנן שיתוף מצב חדרים. אפשר להפריד את Coturn לשרת משלו.

משתני סביבה: DATABASE_URL, API_PORT, WEB_ORIGIN, SESSION_SECRET, TURN_HOST, TURN_REALM, TURN_SHARED_SECRET, TURN_MIN_PORT, TURN_MAX_PORT, LOG_LEVEL, APP_BASE_URL. אין לשמור secrets ב-Git.

## 3. רכיבי מערכת
Frontend: auth, dashboard, document list, room lobby, room view, local/remote video, document viewer, connection status, WebRTC manager, scroll sync ו-highlight renderer.

Backend: auth middleware, REST API, Socket.IO gateway, room/membership service, in-memory ephemeral state עבור highlights ו-scroll sequence, TURN credential endpoint ו-cleanup job.

PostgreSQL שומר נתונים קבועים בלבד. Highlights נשמרים בזיכרון השרת. במקרה restart הם יאבדו — בהתאם לדרישה הזמנית. Reconnect לאותו מופע API מקבל snapshot של הסימונים הקיימים.

## 4. סכמת PostgreSQL
השתמשו ב-UUID וב-timestamptz.

### users
id UUID PK; email CITEXT UNIQUE NOT NULL; password_hash TEXT NULL; display_name TEXT NOT NULL; created_at/updated_at TIMESTAMPTZ; disabled_at TIMESTAMPTZ NULL.

### documents
id UUID PK; title TEXT NOT NULL; status TEXT CHECK draft/published/archived; created_by UUID FK users; created_at; updated_at.

### document_versions
id UUID PK; document_id UUID FK documents; version INTEGER; content JSONB NOT NULL; content_sha256 TEXT NOT NULL; created_at; UNIQUE(document_id, version).

התוכן הוא מערך בלוקים. לכל בלוק מזהה יציב, type, text ו-metadata מוגבל. אין לקבל HTML לא מסונן.

### rooms
id UUID PK; invite_token_hash TEXT UNIQUE NOT NULL; document_version_id UUID FK document_versions; created_by UUID FK users; status CHECK waiting/active/ended/expired; created_at; started_at NULL; ended_at NULL; expires_at NOT NULL.

### room_participants
id UUID PK; room_id UUID FK rooms ON DELETE CASCADE; user_id UUID FK users; joined_at; left_at NULL; role TEXT; UNIQUE(room_id,user_id).

הבטחת מקסימום שני משתתפים פעילים חייבת להתבצע אטומית: transaction ו-SELECT FOR UPDATE על room row לפני join. יש להגדיר grace period ל-reconnect.

### אינדקסים
users(email); document_versions(document_id, version DESC); rooms(status, expires_at); room_participants(room_id) WHERE left_at IS NULL; room_participants(user_id, joined_at DESC).

### SQL migration בסיסי
~~~sql
CREATE EXTENSION IF NOT EXISTS citext;
CREATE TABLE users (
 id uuid PRIMARY KEY, email citext UNIQUE NOT NULL, password_hash text,
 display_name text NOT NULL, created_at timestamptz NOT NULL DEFAULT now(),
 updated_at timestamptz NOT NULL DEFAULT now(), disabled_at timestamptz
);
CREATE TABLE documents (
 id uuid PRIMARY KEY, title text NOT NULL,
 status text NOT NULL CHECK (status IN ('draft','published','archived')),
 created_by uuid REFERENCES users(id),
 created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE document_versions (
 id uuid PRIMARY KEY, document_id uuid NOT NULL REFERENCES documents(id),
 version integer NOT NULL, content jsonb NOT NULL, content_sha256 text NOT NULL,
 created_at timestamptz NOT NULL DEFAULT now(), UNIQUE(document_id, version)
);
CREATE TABLE rooms (
 id uuid PRIMARY KEY, invite_token_hash text UNIQUE NOT NULL,
 document_version_id uuid NOT NULL REFERENCES document_versions(id),
 created_by uuid NOT NULL REFERENCES users(id),
 status text NOT NULL CHECK (status IN ('waiting','active','ended','expired')),
 created_at timestamptz NOT NULL DEFAULT now(), started_at timestamptz,
 ended_at timestamptz, expires_at timestamptz NOT NULL
);
CREATE TABLE room_participants (
 id uuid PRIMARY KEY, room_id uuid NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
 user_id uuid NOT NULL REFERENCES users(id), joined_at timestamptz NOT NULL DEFAULT now(),
 left_at timestamptz, role text NOT NULL DEFAULT 'participant', UNIQUE(room_id,user_id)
);
CREATE INDEX rooms_status_expires_idx ON rooms(status, expires_at);
CREATE INDEX room_participants_active_idx ON room_participants(room_id) WHERE left_at IS NULL;
CREATE INDEX room_participants_user_idx ON room_participants(user_id, joined_at DESC);
~~~
ה-SQL הוא בסיס למיגרציה; יש להוסיף UUID generation, constraints והרשאות לפי סביבת ההרצה.

## 5. REST API
Base path: /api/v1. JSON בלבד. כל נתיב פרט ל-auth endpoints דורש session תקף. פורמט שגיאה:
~~~json
{ "error": { "code": "ROOM_FULL", "message": "Room is full", "requestId": "..." } }
~~~

### Authentication
- POST /auth/register — email, password, displayName.
- POST /auth/login — email, password.
- POST /auth/logout — ביטול session.
- GET /auth/me — המשתמש הנוכחי.

Cookies: HttpOnly, Secure, SameSite=Lax/Strict; CSRF protection לפעולות משנות מצב אם משתמשים ב-cookie auth. סיסמאות Argon2id. Rate limit ל-login.

### Documents
- GET /documents — רשימת מסמכים מורשים.
- GET /documents/:documentId — metadata וגרסה published אחרונה.
- GET /documents/:documentId/versions/:versionId — תוכן גרסה למורשה.

דוגמת response:
~~~json
{
 "id":"uuid","title":"מסמך לדוגמה","version":3,"versionId":"uuid",
 "content":{"blocks":[{"id":"p-001","type":"paragraph","text":"טקסט..."}]}
}
~~~

### Rooms
- POST /rooms — body: documentVersionId, expiresInMinutes. מחזיר roomId, inviteUrl, expiresAt.
- POST /rooms/join — body: inviteToken. מאמת token, תוקף, הרשאות וקיבולת.
- GET /rooms/:roomId — פרטי חדר למשתתף מורשה.
- POST /rooms/:roomId/end — סיום חדר.
- POST /rooms/:roomId/leave — עזיבה.

Invite token חייב להיות אקראי עם entropy גבוה; ב-DB שומרים hash בלבד.

### TURN credentials
GET /rtc/ice-servers — למשתמש מאומת. מחזיר STUN/TURN URLs עם username/credential זמניים (למשל 10 דקות) לפי TURN REST shared-secret mechanism. ה-shared secret לעולם לא נשלח לדפדפן.

## 6. Socket.IO contract
Namespace: /room. אימות socket ב-handshake. הצטרפות לחדר רק דרך room service לאחר בדיקת participant פעיל.

כללי payload: roomId חייב להתאים לחדר אליו ה-socket הצטרף; userId נגזר מה-session; schema validation (למשל Zod); הגבלת קצב וגודל הודעה; acknowledgements לאירועים שדורשים אישור.

### Client → Server
| Event | Payload | תפקיד |
|---|---|---|
| room:join | { roomId } | הצטרפות מאומתת |
| room:leave | { roomId } | עזיבה |
| rtc:offer | { roomId, description } | העברת SDP offer |
| rtc:answer | { roomId, description } | העברת SDP answer |
| rtc:ice | { roomId, candidate } | העברת ICE |
| scroll:update | { roomId, seq, anchor } | עדכון עוגן גלילה |
| highlight:add | { roomId, highlight } | הוספת סימון |
| highlight:remove | { roomId, highlightId } | הסרת סימון |
| participant:media-state | { roomId, audioEnabled, videoEnabled } | מצב מדיה |

### Server → Client
| Event | Payload | תפקיד |
|---|---|---|
| room:state | { roomId, status, participants, documentVersionId } | snapshot |
| room:participant-joined | { participant } | הצטרפות |
| room:participant-left | { userId, reason } | עזיבה |
| rtc:offer | { fromUserId, description } | offer |
| rtc:answer | { fromUserId, description } | answer |
| rtc:ice | { fromUserId, candidate } | ICE |
| scroll:update | { fromUserId, seq, anchor } | גלילה מרוחקת |
| highlight:added | { highlight } | סימון נוסף |
| highlight:removed | { highlightId, fromUserId } | סימון הוסר |
| highlight:snapshot | { highlights } | snapshot ב-reconnect |
| room:ended | { reason } | סיום |
| error | { code, message } | שגיאה |

### Highlight payload
~~~json
{
 "id":"uuid","blockId":"p-001","startOffset":12,"endOffset":31,"color":"yellow"
}
~~~
השרת מוסיף ownerUserId, createdAt ו-room-local sequence. מאמת blockId, offsets שלמים ובטווח הטקסט, startOffset < endOffset, וצבע מתוך allowlist. אין לקבל HTML או CSS arbitrary.

### Scroll anchor
~~~json
{ "blockId":"p-001", "offsetRatio":0.42 }
~~~
offsetRatio בתחום 0..1. אפשר להוסיף viewportRatio. אם blockId לא קיים בגרסת המסמך של החדר, דוחים.

## 7. WebRTC flow
1. שני המשתתפים מתחברים ל-Socket.IO.
2. המשתתף הראשון שנכנס מוגדר initiator.
3. initiator יוצר RTCPeerConnection עם ICE servers מ-/rtc/ice-servers.
4. מוסיף local audio/video tracks, יוצר offer ושולח rtc:offer.
5. הצד השני מגדיר remote description, מוסיף tracks, יוצר answer ושולח rtc:answer.
6. שני הצדדים מחליפים ICE candidates דרך rtc:ice.
7. יש להחזיק candidate queue עד ש-remoteDescription מוגדר.
8. להאזין ל-iceConnectionState/connectionState ולהציג connecting/connected/reconnecting/failed.
9. ב-failed לבצע restartIce או reconnect מבוקר.
10. בסיום לסגור RTCPeerConnection ולעצור tracks.

הגדרות התחלתיות: 1280x720, 24–30 FPS, bitrate יעד 1–1.5 Mbps לכל uplink; adaptive bitrate; Opus לאודיו. אין להניח שכל מכשיר יוכל לספק 720p בפועל.

## 8. סנכרון גלילה
שני הצדדים יכולים לשלוט. מקור אמת הוא העדכון האחרון שהשרת קיבל ואישר. אין לשדר אירוע שנוצר מגלילה מרוחקת. throttle של כ-90ms, ושליחת עדכון סופי ב-scroll end. יש להשתמש ב-blockId + offsetRatio ולא ב-scrollTop בלבד.

### פסאודו-קוד לקוח
~~~ts
let localSeq = 0;
let lastRemoteSeq = 0;
let applyingRemote = false;
let lastSentAt = 0;

function onLocalScroll() {
  if (applyingRemote) return;
  const now = Date.now();
  if (now - lastSentAt < 90) return;
  lastSentAt = now;
  localSeq += 1;
  socket.emit("scroll:update", {
    roomId, seq: localSeq, anchor: getVisibleAnchor()
  });
}

function onRemoteScroll(message) {
  if (message.seq <= lastRemoteSeq) return;
  lastRemoteSeq = message.seq;
  applyingRemote = true;
  scrollToAnchor(message.anchor);
  requestAnimationFrame(() => { applyingRemote = false; });
}
~~~
ה-seq שמוצג ללקוח צריך להיות serverSeq גלובלי שמוקצה על ידי השרת, ולא seq מקומי של משתמש אחר.

### פסאודו-קוד שרת
~~~ts
function handleScrollUpdate(socket, payload) {
  const room = requireAuthorizedRoom(socket, payload.roomId);
  validateAnchor(payload.anchor, room.documentVersion);
  rateLimit(socket, "scroll:update");
  room.scrollServerSeq += 1;
  socket.to(room.id).emit("scroll:update", {
    fromUserId: socket.userId,
    seq: room.scrollServerSeq,
    anchor: payload.anchor
  });
}
~~~
בגלילה בו-זמנית last accepted update wins. אם בדיקות UX יראו קפיצות, ניתן להוסיף arbitration window קצר של 100–150ms.

## 9. Highlights
השרת מחזיק Map בזיכרון לפי roomId ו-highlightId. אין persistence ל-DB. לכל סימון: id, blockId, startOffset, endOffset, ownerUserId, color, createdAt.

ב-MVP מומלץ להגביל בחירה לבלוק יחיד. הלקוח קורא window.getSelection(), מזהה blockId וממיר את תחילת/סוף הבחירה ל-offsets ביחס לטקסט הנקי של הבלוק. בחירה שחוצה בלוקים תפורק למספר סימונים או תיחסם עם הודעה ברורה.

אין לנסות לשנות את ה-native selection של המשתמש האחר. יש לצייר overlays לפי offsets: CSS Custom Highlight API היכן שנתמך ו-fallback של Range/overlay spans בדפדפנים אחרים.

### פסאודו-קוד לקוח
~~~ts
function onCreateHighlight(selection) {
  const range = normalizeSelectionToBlockOffsets(selection);
  if (!range || range.startOffset >= range.endOffset) return;
  socket.emit("highlight:add", {
    roomId,
    highlight: {
      id: crypto.randomUUID(), blockId: range.blockId,
      startOffset: range.startOffset, endOffset: range.endOffset,
      color: myColor
    }
  });
}
socket.on("highlight:added", ({ highlight }) => {
  highlightStore.upsert(highlight);
  renderHighlightOverlays(highlightStore.forDocument());
});
socket.on("highlight:removed", ({ highlightId }) => {
  highlightStore.remove(highlightId);
  renderHighlightOverlays(highlightStore.forDocument());
});
~~~

### פסאודו-קוד שרת
~~~ts
function addHighlight(socket, payload) {
  const room = requireAuthorizedRoom(socket, payload.roomId);
  validateHighlight(payload.highlight, room.documentVersion);
  rateLimit(socket, "highlight:add");
  const highlight = {
    ...payload.highlight,
    ownerUserId: socket.userId,
    createdAt: new Date().toISOString()
  };
  room.highlights.set(highlight.id, highlight);
  io.to(room.id).emit("highlight:added", { highlight });
}
~~~
ברירת מחדל: רק בעל הסימון יכול להסיר אותו. בעת reconnect שולחים highlight:snapshot. בסיום חדר מוחקים את Map של החדר.

## 10. Room lifecycle ו-reconnect
- waiting עד שיש שני משתתפים; לאחר מכן active.
- disconnect זמני: לסמן disconnected ולהתחיל grace period (60–90 שניות).
- reconnect בתוך grace period: לאמת משתמש וחדר, לשייך socket מחדש, לשלוח room:state ו-highlight:snapshot.
- בתום grace period לסמן participant left.
- end: לעדכן status ל-ended, לשדר room:ended, לנקות highlights ולסגור sockets/peer connections.
- expires_at נאכף בשרת; token לא תקף אחרי expiry.
- socket disconnect לא מסיים חדר מיד.

## 11. אבטחה ופרטיות
HTTPS/WSS בלבד; אימות והרשאה לכל REST ו-Socket.IO event; userId מה-auth context בלבד; invite token עם לפחות 128 ביט אקראיים ו-hash ב-DB; max 2 active participants תחת transaction/row lock; Zod validation; rate limits ו-payload caps; XSS sanitization ו-CSP; CORS allowlist; CSRF לפי שיטת auth; TURN credentials קצרי חיים; אין לשמור highlights, SDP או ICE logs מעבר לנדרש; אין לרשום secrets/tokens או תוכן מסמך בלוגים.

## 12. מבנה תיקיות מוצע
~~~text
bar-mitzva/
  apps/
    web/src/
      app/
      components/
      features/auth/
      features/rooms/
      features/documents/
      features/webrtc/
      features/sync/
      lib/
    api/src/
      modules/auth/
      modules/documents/
      modules/rooms/
      modules/rtc/
      modules/realtime/
      middleware/
      config/
      server.ts
  packages/shared/src/
    schemas/
    types/
    events/
  infra/
    docker/nginx/
    docker/coturn/
    compose.yml
  db/
    migrations/
    seeds/
  docs/
    architecture.md
    development-spec.md
  .env.example
  .gitignore
  README.md
~~~

## 13. בדיקות וקבלה
Functional:
- משתמש יוצר חדר ומזמין משתתף שני.
- משתתף שלישי מקבל ROOM_FULL.
- שני המשתתפים רואים/שומעים.
- מסמך וגרסה זהים נטענים בשני הצדדים.
- גלילה משני הצדדים מסונכרנת ללא feedback loop.
- סימון של כל צד מופיע אצל שניהם; הסרה מסירה אצל שניהם.
- סימונים נעלמים בסיום חדר.
- reconnect משחזר highlights כל עוד השרת לא אותחל מחדש.

Load/network:
- בדיקת 50 חדרים/100 משתמשים.
- P2P מלא, TURN מלא ותרחיש מעורב.
- UDP חסום, TCP/TLS fallback, packet loss, jitter וניתוקים.
- מדידת CPU/RAM, תעבורה, שיעור TURN, זמן התחברות ואיכות מדיה.
- יעד UX ראשוני: עדכון גלילה בדרך כלל מתחת ל-200ms ברשת תקינה; יעד בדיקה ולא SLA.
- בדיקת Chrome, Edge, Firefox ו-Safari במכשירים מייצגים.

## 14. סדר מימוש
1. Monorepo, TypeScript, lint/test, Docker Compose ו-health checks.
2. PostgreSQL migrations, auth ו-document read API.
3. Room create/join, invitation token ו-capacity enforcement.
4. Socket.IO authentication ו-room lifecycle.
5. WebRTC P2P + TURN fallback.
6. Document viewer ו-stable block IDs.
7. Scroll sync.
8. Highlight selection/render/remove.
9. Reconnect ו-cleanup.
10. Security review, E2E, load tests ו-deployment runbook.

## 15. החלטות לאישור לפני production
ספק זהות (email/password או SSO); האם מארח יכול לסיים חדר עבור שני הצדדים (המלצה: כן); האם כל משתתף יכול למחוק סימון של השני (ברירת מחדל: לא); grace period ל-reconnect; מדיניות שמירת נתוני משתמשים וחדרים; ספק VPS ומגבלות תעבורה/UDP/TURN.
