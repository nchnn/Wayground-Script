# Wayground Room & Teacher (Professor) Endpoints Reference

Recovered from Wayground's production join bundle (`index.B7weS-ne.js`, REA Evidence `ev_3340220095cad0dd773282e9cc0d88c5cd12d872733b69b95038324ca9b77e6d`) and verified against live `wayground.com` responses.

---

## 1. Quick Flow Overview

```text
Join Code (roomCode)
  -> POST /play-api/v5/checkRoom
  -> gets room.hash (roomHash), room.hostId, room.quizId (if present)

If room.quizId is missing:
  -> GET /_gameapi/main/public/v1/students/games/{roomHash}
  -> gets data.items[0].quizId, host, quiz summary

Teacher (Host) Profile:
  -> GET /_api/main/user/{hostId}

Quiz Details & Actual Creator:
  -> GET /api/main/quiz/{quizId}
  -> gets createdBy._id, parentDetail (clone origin), questions, traits

Teacher's Public Quizzes & Collections:
  -> POST /_sserverv2/main/v3/search/profile  (publicly indexed quizzes only)
  -> GET /_api/schoolMain/tags/user/{userId}?type=quiz  (public collections)
  -> GET /_api/schoolMain/tags/{tagId}  (quizIds inside a collection)
```

---

## 2. Room Endpoints

### 2.1 Resolve a Join Code (`roomCode` -> `roomHash` + Host + Quiz)

- **Method & URL:** `POST https://wayground.com/play-api/v5/checkRoom`
- **Auth:** None required
- **Purpose:** Resolves a 6-digit join code to the active room object (`room.hash`, `room.hostId`, `room.hostName`, `room.hostOccupation`, `room.quizId`, `room.options`, `room.state`, `room.players`).
- **Note:** The bundle also references a feature-flagged route `POST /_gameapi/main/public/v1/room-codes/{roomCode}/check`, which currently returns `404` on production.

**Example Request:**
```bash
curl -s -X POST "https://wayground.com/play-api/v5/checkRoom" \
  -H "Content-Type: application/json" \
  -d '{"roomCode":"123456"}'
```

**Example Response (not found):**
```json
{
  "__cid__": null,
  "success": false,
  "error": {
    "message": "Room not found",
    "type": "room.NOT_FOUND",
    "statusCode": 404,
    "via": "RError"
  }
}
```

When a room is active, `room` contains:
- `room.hash`: 24-char `roomHash` (used in `/_gameapi/main/public/v1/...` endpoints)
- `room.hostId`, `room.hostSessionId`, `room.hostName`, `room.hostOccupation`: the teacher hosting the room
- `room.quizId`, `room.quizName`, `room.quizType`, `room.totalQuestionsInQuiz`
- `room.options`: anti-cheat, focus mode, timer, loginRequired, showAnswers
- `room.groupData`: present if the room is tied to a Wayground Class

---

### 2.2 Check an Assignment Room

- **Method & URL:** `POST https://wayground.com/play-api/v5/checkAssignment`
- **Purpose:** Validates an assigned/homework room and returns the `room` object with assignment metadata and `hostId`.

---

### 2.3 Where to Get `roomHash`

1. `POST /play-api/v5/checkRoom` -> `room.hash`
2. `POST /play-api/v5/checkAssignment` or `POST /play-api/v5/join` -> `room.hash`
3. Browser URL when in a game: `https://wayground.com/join/game/<roomHash>`
4. Logged-in student dashboard endpoints:
   - Running games: `GET https://wayground.com/_gameapi/main/public/v1/students/games/running?page=1` (`roomHash`)
   - Completed games: `GET https://wayground.com/_gameapi/main/public/v1/students/games/completed?start=0&pageSize=5` (`gameInfo.roomHash`)

---

### 2.4 Room Game & Quiz Resolution by `roomHash`

| Endpoint | Method | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `/_gameapi/main/public/v1/students/games/{roomHash}` | `GET` | Usually none for public/active room | Returns `data.items[0]` (`quizId`, `host.id`, `gameCode`, `groupsInfo`, `assignmentTitle`), `data.quizzes`, and `data.users`. Used as fallback when `checkRoom` omits `quizId`. |
| `/_gameapi/main/public/v1/games/{roomHash}` | `GET` | Session/room | Returns raw game state: `id`, `code`, `hostId`, `hostSessionId`, and `players[]` (`id`, `mongoId`, `score`, `totalAttempt`, `totalCorrect`, `isOver`). |
| `/_gameapi/main/public/v1/games/{roomHash}/quiz-info?gameState={state}&gameType={type}&fetchQuizName={bool}` | `GET` | Session/room | Fetches quiz metadata scoped to an active room. |
| `/play-api/v5/join` (or `/_gameapi/main/public/v1/games/{roomHash}/join`) | `POST` | Room | Registers a player in the room and returns the full `room` payload. |
| `/_gameapi/main/public/v1/games/{roomHash}/rejoin` | `POST` | Session | Restores an existing player session (`data.room`). |
| `/play-api/fetchPlayers` | `POST` | Room | Returns `{ players }` for `{ "roomHash": "...", "source": "strikeScreen", "playerId": "" }`. |
| `/_gameapi/main/public/v1/games/{roomHash}/player-approvals?playerId={id}` | `GET` | Room | Checks host approval status when waiting-room approval is enabled. |
| `/_gameapi/main/public/v1/games/{roomHash}/player-assets` | `GET` | Room | Fetches logged-in players' assets in the room. |

---

## 3. Teacher (Professor) Endpoints

Wayground separates the **Room Host** (`room.hostId`, the teacher who started/assigned the room) from the **Quiz Creator** (`quiz.createdBy._id`, the original author of the quiz).

### 3.1 Get Teacher Profile by `userId`

- **Method & URL:** `GET https://wayground.com/_api/main/user/{userId}`
- **Auth:** None required (verified 200 OK)
- **Purpose:** Returns the teacher's public profile, occupation, subjects, grades, username, and organization IDs.
- **Note:** Looking up by username (`GET /_api/main/user?username=...`) returns `401 Unauthorized`. You must use the 24-char `userId`.

**Example Request:**
```bash
curl -s "https://wayground.com/_api/main/user/611a2678e3f11f0021fc309b"
```

**Example Response (trimmed):**
```json
{
  "success": true,
  "message": "Ok",
  "data": {
    "user": {
      "_id": "611a2678e3f11f0021fc309b",
      "local": {
        "username": "ecmaniquis_64593",
        "casedUsername": "ecmaniquis_64593"
      },
      "firstName": "EC",
      "lastName": "M",
      "occupation": "teacher",
      "subject_tags": ["Mathematics"],
      "grades": [13],
      "google": {
        "profileId": "116096631401132743491"
      }
    }
  }
}
```

---

### 3.2 Get Quiz Creator & Clone Origin (`parentDetail`)

- **Method & URL:** `GET https://wayground.com/api/main/quiz/{quizId}`
- **Auth:** None required (verified 200 OK)
- **Purpose:** Returns the full quiz object including `createdBy` (with `local.username`, `google.displayName`, `_id`), `cloned` / `parentDetail`, `info.questions`, and `info.traits`.
- **Alternative:** `GET https://wayground.com/_quizserver/main/v2/quiz/{quizId}?bypassProfanity=false&returnPrivileges=false&source=join` returns a smaller `createdBy` object (without `google` fields) plus `info.questions`.
- **Summary-only endpoint:** `GET https://wayground.com/_api/main/quiz/{quizId}/info` only returns `creator.occupation` (no `userId` or name).

**Example Request:**
```bash
curl -s "https://wayground.com/api/main/quiz/6b00d48dba3c3703e2954c02"
```

**Example Key Fields Returned:**
```json
{
  "success": true,
  "data": {
    "quiz": {
      "_id": "6b00d48dba3c3703e2954c02",
      "cloned": true,
      "parentDetail": {
        "quizId": "6af3b37269e39b1ae63918af",
        "userId": "611a2678e3f11f0021fc309b",
        "mimicParent": false
      },
      "createdBy": {
        "_id": "611a2678e3f11f0021fc309b",
        "firstName": "EC",
        "lastName": "M",
        "occupation": "teacher",
        "country": "PH",
        "local": { "username": "ecmaniquis_64593" },
        "google": { "displayName": "ESMERALDA MANIQUIS" }
      }
    }
  }
}
```

**How `parentDetail` works:**
When `cloned: true`, `parentDetail.quizId` points to the original quiz that was duplicated ("Copy & Edit"), and `parentDetail.userId` is its author. You can fetch `GET /api/main/quiz/{parentDetail.quizId}` to inspect the source quiz even if neither quiz is publicly indexed.

**How to tell if the host created the quiz:**
Compare `room.hostId` (from `checkRoom`) against `data.quiz.createdBy._id`:
- Equal: the host authored the quiz (or cloned it themselves).
- Different: the host is running another teacher's quiz.

---

### 3.3 List a Teacher's Publicly Indexed Quizzes

- **Method & URL:** `POST https://wayground.com/_sserverv2/main/v3/search/profile`
- **Auth:** None required (verified 200 OK)
- **Limit:** Max `12` hits per request. Paginate by incrementing `from` by `12` until `all.length >= data.total`.
- **Important Limitation:** Only returns quizzes indexed for public profile listing. Unindexed (`shouldIndex` unset), private, or draft quizzes do **not** appear here. Querying `GET /_api/main/quiz?createdBy={userId}` returns `401`.

**Example Request:**
```bash
curl -s -X POST "https://wayground.com/_sserverv2/main/v3/search/profile" \
  -H "Content-Type: application/json" \
  -d '{"userId":"611a2678e3f11f0021fc309b","from":0,"size":12}'
```

**Example Response (trimmed):**
```json
{
  "success": true,
  "data": {
    "total": 122,
    "hits": [
      {
        "resourceType": "quiz",
        "quizId": "692d33e980aad3df8b89b38a",
        "name": "HTML True or False Quiz (20 Items)",
        "type": "quiz",
        "noOfQuestions": 24,
        "createdAt": "2025-12-01T06:21:29.980Z"
      }
    ]
  }
}
```

---

### 3.4 List a Teacher's Public Collections (`tags`)

Collections are folders created by the user on their profile. They may contain both their own quizzes and other teachers' quizzes they saved.

1. **Get collection IDs (`tagId`s):**
   - `GET https://wayground.com/_api/schoolMain/tags/user/{userId}?type=quiz`
2. **Get `quizId`s inside a collection:**
   - `GET https://wayground.com/_api/schoolMain/tags/{tagId}`
3. **Decode collection creation date:**
   Neither endpoint includes `createdAt`, so decode the first 8 hex chars of `_id` (MongoDB ObjectId Unix timestamp):
   ```js
   new Date(parseInt("62afd1f732b498001d4ff840".slice(0, 8), 16) * 1000).toISOString();
   // "2022-06-20T01:49:43.000Z"
   ```

**Example Requests:**
```bash
curl -s "https://wayground.com/_api/schoolMain/tags/user/611a2678e3f11f0021fc309b?type=quiz"
curl -s "https://wayground.com/_api/schoolMain/tags/62afd1f732b498001d4ff840"
```

---

### 3.5 Class / Group Teacher Token Resolution

If a room includes `room.groupData.createToken`, the client resolves the class teacher via:
- `GET https://wayground.com/_clsserver/main/public/group/token-to-teacher?t={createToken}`

---

## 4. Open-Ended / Teacher-Graded Quizzes

When a quiz has `info.traits.isQuizWithoutCorrectAnswer: true` and questions with `type: "OPEN"`:
- `structure.options` is `[]` and there is no `answer` field in `GET /api/main/quiz/{quizId}`.
- `structure.settings.hasCorrectAnswer` is `false` and `structure.settings.hasEvaluationCriteria` is `true`.
- The evaluation criteria/rubric is stored server-side and not exposed in the public quiz payload. When the student submits via `POST /play-api/v4/proceedGame` (or `POST /_gameapi/main/public/v1/games/{roomHash}/proceed`), Wayground's backend evaluates the response against that rubric immediately and returns `result`, `isCorrect`, and `marks`, which the teacher can later review.

---

## 5. End-to-End Node.js Example (Join Code -> Room -> Teacher -> Public Quizzes)

```js
async function inspectByRoomCode(roomCode) {
  // 1. Resolve join code -> room
  const checkRes = await fetch("https://wayground.com/play-api/v5/checkRoom", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ roomCode })
  });
  const checkJson = await checkRes.json();
  const room = checkJson.room;
  if (!room) throw new Error(checkJson?.error?.message || "Room not found");

  const roomHash = room.hash;
  let quizId = room.quizId || room.quizInfo?.quizId;

  // 2. Fallback if quizId is not in checkRoom response
  if (!quizId && roomHash) {
    const gameRes = await fetch(`https://wayground.com/_gameapi/main/public/v1/students/games/${roomHash}`);
    const gameJson = await gameRes.json();
    quizId = gameJson?.data?.items?.[0]?.quizId;
  }

  // 3. Fetch host profile
  const hostProfile = room.hostId
    ? await fetch(`https://wayground.com/_api/main/user/${room.hostId}`).then(r => r.json())
    : null;

  // 4. Fetch quiz + actual creator
  const quizData = quizId
    ? await fetch(`https://wayground.com/api/main/quiz/${quizId}`).then(r => r.json())
    : null;
  const creatorId = quizData?.data?.quiz?.createdBy?._id;

  // 5. Fetch creator's publicly indexed quizzes (first page of 12)
  const publicQuizzes = creatorId
    ? await fetch("https://wayground.com/_sserverv2/main/v3/search/profile", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ userId: creatorId, from: 0, size: 12 })
      }).then(r => r.json())
    : null;

  return {
    roomHash,
    hostId: room.hostId,
    hostName: room.hostName,
    hostIsCreator: Boolean(room.hostId && creatorId && room.hostId === creatorId),
    hostProfile: hostProfile?.data?.user,
    quizId,
    parentQuizId: quizData?.data?.quiz?.parentDetail?.quizId || null,
    creator: quizData?.data?.quiz?.createdBy,
    publicQuizTotal: publicQuizzes?.data?.total ?? 0,
    publicQuizSample: publicQuizzes?.data?.hits ?? []
  };
}
```
