# KahootClone

> Real-Time Classroom Quiz — Technical Specification
> v1.0  •  Stack: .NET 8 + Blazor Server + SignalR  •  For Claude Code


## 0. Project Overview

Context: Designed for classroom/training environments. The instructor acts as the Host, while students participate as Players via mobile devices by entering a 6-digit room PIN.

Core Loop: Host selects a Quiz → Players join the lobby → Host starts the game → Questions are displayed with a Countdown Timer → Players submit answers → Scoring based on speed and accuracy → Real-time Leaderboard updates → Repeat until the Quiz ends.


### Tech Stack


| Layer | Technology | หมายเหตุ |
| --- | --- | --- |
| Backend / Frontend | .NET 8 Blazor Server | Single project architecture — no separate API required. |
| Real-time | ASP.NET Core SignalR | Broadcasts questions, timers, and scores simultaneously. |
| Styling | Tailwind CSS via CDN | Dark theme inspired by Kahoot's visual identity. |
| Timer | System.Threading.Timer + SignalR broadcast | Server-authoritative countdown |
| Storage | In-memory ConcurrentDictionary | MVP stage — data does not persist across restarts. |
| QR Code | QRCoder (NuGet) | Generates join URLs for player convenience. |


### Kahoot vs. Simple Polls — Key Technical Differences
State Machine: The game flows through specific phases (Lobby → Question → Answer → Leaderboard → End) controlled strictly by the server.

Server-Authoritative Timer: Timers run on the server to prevent client-side manipulation or cheating.

Scoring Algorithm: Scores are calculated based on (Correctness) × (Response Speed) on the server-side.

Quiz Data Model: Includes Questions, Options, and CorrectIndices rather than simple poll selections.

## Phase 0: Project Setup


### 0.1 Scaffold

```
dotnet new blazorserver -n KahootClone --framework net8.0cd KahootClonedotnet add package Microsoft.AspNetCore.SignalRdotnet add package QRCodergit init && git add . && git commit -m "chore: scaffold"
```


### 0.2 Project Structure

```
KahootClone/  Models/    Quiz.cs            <- Quiz + Question + Option    GameSession.cs     <- runtime game state    Player.cs          <- player in session  Services/    IGameService.cs    GameService.cs     <- Singleton, owns all sessions    TimerService.cs    <- server-side countdown per session  Hubs/    GameHub.cs         <- SignalR hub  Pages/    Index.razor        <- landing: create quiz / join game    QuizBuilder.razor  <- /build  host สร้าง/เลือก quiz    HostLobby.razor    <- /host/{pin}
host control panel    PlayerLobby.razor  <- /play/{pin}
player join + game  Shared/    CountdownRing.razor   <- SVG countdown visual    Podium.razor          <- top-3 leaderboard  wwwroot/js/    gameInterop.js     <- confetti, sound cues (optional)
```


### 0.3 Tailwind Config (CDN)

```
<script src="https://cdn.tailwindcss.com"></script><script>  tailwind.config = {
darkMode: "class",    theme: { extend: { colors: {      "k-red":    "#E21B3C",   // Kahoot answer red      "k-blue":   "#1368CE",   // Kahoot answer blue      "k-yellow": "#D89E00",   // Kahoot answer yellow      "k-green":  "#26890C",   // Kahoot answer green      "surface":  "#1A1A2E",   // dark bg      "card":     "#16213E",   // card bg    }}}  }</script>
```


> **Note:** DONE?
dotnet build — 0 errors, 0 warnings. Tailwind dark bg ปรากฏใน browser.



## Phase 1: Data Models & Game State Machine


### 1.1 Quiz Models (static data — สร้างโดย Host)

```
public record QuizOption(string Text, bool IsCorrect);public class QuizQuestion{
public string Text       { get; set; } = "";
public List<QuizOption> Options { get; init; } = new(); // 2–4 options    public int TimeLimitSec  { get; set; } = 20;
// per-question override    public int Points        { get; set; } = 1000; // base score}public class Quiz{
public Guid   Id        { get; init; } = Guid.NewGuid();
public string Title     { get; set; } = "";
public List<QuizQuestion> Questions { get; init; } = new();
public DateTime CreatedAt { get; init; } = DateTime.UtcNow;}
```


### 1.2 GameSession (runtime state)

```
public enum GamePhase{
Lobby,        // รอ player เข้าร่วม    ShowQuestion, // แสดง question + countdown    ShowAnswers,  // timer หมด — เฉลย + mini leaderboard    Leaderboard,  // leaderboard เต็มจอ ก่อนข้อถัดไป    Finished,     // จบ quiz ทั้งหมด}public class GameSession{
public string Pin          { get; init; }
// 6-digit PIN    public Quiz   Quiz         { get; init; }
public GamePhase Phase     { get; set; } = GamePhase.Lobby;
public int    CurrentIndex { get; set; } = -1; // -1 = not started    public int    SecondsLeft  { get; set; }
public ConcurrentDictionary<string, Player> Players { get; } = new();
// key = connectionId    public ConcurrentDictionary<string, int> Answers { get; } = new();
// key = connectionId, value = optionIndex answered this round    public DateTime QuestionStartedAt { get; set; }
public DateTime CreatedAt { get; init; } = DateTime.UtcNow;}
```


### 1.3 Player

```
public class Player{
public string ConnectionId { get; init; }
public string Nickname     { get; set; } = "";
public int    TotalScore   { get; set; } = 0;
public int    Rank         { get; set; } = 0;
public bool   HasAnswered  { get; set; } = false; // reset each question}
```


### 1.4 Game State Machine — Allowed Transitions


| From | To | Triggered by | Action |
| --- | --- | --- | --- |
| Lobby | ShowQuestion | Host: StartGame | CurrentIndex=0, start timer, broadcast question |
| ShowQuestion | ShowAnswers | Timer reaches 0 | Reveal correct answer, calc scores |
| ShowAnswers | Leaderboard | Host: NextStep | Broadcast ranked leaderboard |
| Leaderboard | ShowQuestion | Host: NextStep | CurrentIndex++, start timer, broadcast next question |
| Leaderboard | Finished | Host: NextStep (last Q) | Broadcast final podium |
| Any | Finished | Host: EndGame | Force stop, broadcast finished |


> **Note:** WHY
State machine อยู่บน server ทั้งหมด Client เพียง render ตาม phase ที่ได้รับ ไม่มี client-side state ที่อาจ desync กัน



## Phase 2: Scoring Algorithm & Game Service


### 2.1 Scoring Formula

```
// Server calculates score when question timer ends (ShowAnswers phase)int CalcScore(Player player, QuizQuestion q, GameSession session){
var answer = session.Answers.GetValueOrDefault(player.ConnectionId, -1);
bool correct = answer >= 0 && q.Options[answer].IsCorrect;
if (!correct) return 0;
double elapsed = (DateTime.UtcNow - session.QuestionStartedAt).TotalSeconds;
double ratio   = Math.Max(0, 1 - (elapsed / q.TimeLimitSec));
// ratio: 1.0 if answered instantly, ~0 if answered at last second    return (int)(q.Points * (0.5 + 0.5 * ratio));
// min 50% of base points for correct answer, max 100% for instant answer}
```


### 2.2 IGameService Interface

```
public interface IGameService{
// Quiz management    Quiz CreateQuiz(string title, IEnumerable<QuizQuestionDto> questions);
IEnumerable<Quiz> GetAllQuizzes();
Quiz? GetQuiz(Guid id);
// Session management    GameSession CreateSession(Guid quizId);
GameSession? GetSession(string pin);
bool RemoveSession(string pin);
IEnumerable<GameSession> GetAllSessions(); // for cleanup    // Player actions    JoinResult JoinSession(string pin, string connectionId, string nickname);
void RemovePlayer(string connectionId, string pin);
AnswerResult SubmitAnswer(string pin, string connectionId, int optionIndex);
// Host actions (return updated session)    GameSession? StartGame(string pin);
GameSession? NextStep(string pin);
// ShowAnswers -> Leaderboard -> next Q / Finished    GameSession? EndGame(string pin);}public record JoinResult(bool Success, string? Error, Player? Player);public record AnswerResult(bool Success, string? Error);
```


### 2.3 PIN Generation

```
// 6-digit numeric PIN — easier to read aloud in classroomstring GeneratePin(){
for (int i = 0; i < 20; i++)    {
var pin = Random.Shared.Next(100000, 999999).ToString();
if (!_sessions.ContainsKey(pin)) return pin;    }
throw new InvalidOperationException("Cannot generate unique PIN");}
```


### 2.4 Server-Side Timer (TimerService)

TimerService ทำงานเป็น Singleton ดูแล timer ของทุก session พร้อมกัน:

```
public class TimerService{
// key = PIN, value = CancellationTokenSource สำหรับยกเลิก timer    private ConcurrentDictionary<string, CancellationTokenSource> _timers = new();
public void StartTimer(string pin, int seconds,        Func<Task> onTick, Func<Task> onExpired)    {
Cancel(pin); // cancel any existing timer for this PIN        var cts = new CancellationTokenSource();        _timers[pin] = cts;        _ = Task.Run(async () => {
for (int i = seconds; i >= 0; i--)            {
if (cts.Token.IsCancellationRequested) return;
await onTick();
// broadcast SecondsLeft = i                if (i > 0) await Task.Delay(1000, cts.Token);            }
if (!cts.Token.IsCancellationRequested)                await onExpired();
// transition to ShowAnswers        }, cts.Token);    }
public void Cancel(string pin)    {
if (_timers.TryRemove(pin, out var cts)) cts.Cancel();    }}
```


> **Note:** WHY
Timer วิ่งบน server ทำให้ทุก player เห็นเวลาเดียวกัน และป้องกันการ delay client-side เพื่อตอบช้าๆ



## Phase 3: GameHub (SignalR)


### 3.1 Hub Methods — Client → Server


| Method | Parameters | Who calls | Action |
| --- | --- | --- | --- |
| JoinSession | pin, nickname | Player | Validate, add player, broadcast PlayerJoined |
| SubmitAnswer | pin, optionIndex | Player | Record answer (once per question), update HasAnswered |
| StartGame | pin | Host | Validate host, transition Lobby→ShowQuestion, start timer |
| NextStep | pin | Host | Advance state machine (ShowAnswers→Leaderboard→nextQ/Finished) |
| EndGame | pin | Host | Force finish, cancel timer, broadcast Finished |
| HostJoin | pin | Host browser | Add host connectionId to session, join SignalR group |


### 3.2 Hub Events — Server → Client


| Event | Payload | Sent to | Trigger |
| --- | --- | --- | --- |
| PlayerJoined | { nickname, count } | Host | Player joins lobby |
| GameStarted | { question, timeLimit } | All | StartGame called |
| QuestionData | { text, options[], index, total } | All | New question begins |
| TimerTick | { secondsLeft } | All | Every second during ShowQuestion |
| AnswerAccepted | { optionIndex } | Caller only | SubmitAnswer success |
| AnswerCount | { answered, total } | Host only | Each answer submitted |
| ShowAnswers | { correctIndex, scores[] } | All | Timer expires |
| LeaderboardUpdate | { players[] ranked } | All | After ShowAnswers |
| NextQuestion | { question, index } | All | NextStep during Leaderboard |
| GameFinished | { finalRanking[] } | All | Last question done / EndGame |
| Error | { message } | Caller only | Any validation failure |


### 3.3 Hub: SubmitAnswer (anti-cheat)

```
public async Task SubmitAnswer(string pin, int optionIndex){
var session = _gameService.GetSession(pin);
if (session?.Phase != GamePhase.ShowQuestion)    {
await Clients.Caller.SendAsync("Error", "Not accepting answers now");
return;    }
var result = _gameService.SubmitAnswer(pin, Context.ConnectionId, optionIndex);
if (!result.Success)    {
await Clients.Caller.SendAsync("Error", result.Error);
return;    }
// Tell THIS player their answer was locked in    await Clients.Caller.SendAsync("AnswerAccepted", optionIndex);
// Tell HOST how many have answered (no option revealed)    var answered = session.Answers.Count;
var total    = session.Players.Count;
await Clients.Group("host_" + pin).SendAsync("AnswerCount", answered, total);}
```


> **Note:** WHY
Player ไม่เห็นว่าคนอื่นตอบอะไร — เห็นแค่จำนวนคนที่ตอบแล้ว (เหมือน Kahoot จริง) เพื่อป้องกัน copy คำตอบ



## Phase 4: UI Components


### 4.1 Component Map


| Component / Page | Route | ใครใช้ | หน้าที่ |
| --- | --- | --- | --- |
| Index.razor | / | ทุกคน | "Create Quiz" หรือ "Join Game" (ใส่ PIN) |
| QuizBuilder.razor | /build | Host | สร้าง quiz: ชื่อ, เพิ่ม/ลบ/เรียง question |
| QuizList.razor | /quizzes | Host | เลือก quiz ที่มีอยู่ แล้ว Host |
| HostLobby.razor | /host/{pin} | Host | Lobby + host control panel ตลอด game |
| PlayerLobby.razor | /play/{pin} | Player | Join + รับทุก phase ของ game |


### 4.2 HostLobby.razor — Phase-based Rendering

Host เห็น view ที่เปลี่ยนตาม GamePhase โดยไม่ navigate:

```
@switch (phase){
case GamePhase.Lobby:        // แสดง PIN ใหญ่, QR Code, รายชื่อ player ที่เข้าร่วม, ปุ่ม "Start"        break;
case GamePhase.ShowQuestion:        // แสดง question text, จำนวนคนตอบแล้ว (x/total), countdown        // ไม่แสดง options — host ไม่ต้องการ, ป้องกัน project screen        break;
case GamePhase.ShowAnswers:        // เฉลย: highlight correct option, bar chart ของ answer distribution        // ปุ่ม "Next" เพื่อไป Leaderboard        break;
case GamePhase.Leaderboard:        // Top 5 leaderboard, ปุ่ม "Next Question" หรือ "End Game"        break;
case GamePhase.Finished:        // Podium (top 3), final ranking table, ปุ่ม "Play Again"        break;}
```


### 4.3 PlayerLobby.razor — Phase-based Rendering

Player เห็น view เปลี่ยนตาม phase ที่ Hub broadcast มา:

```
// Lobby: แสดง nickname ที่ตั้ง + "Waiting for host..."// ShowQuestion: 4 ปุ่มสีใหญ่ (Red/Blue/Yellow/Green) — Kahoot style//   - กดแล้ว lock ทันที, แสดง "Answer locked in!"//   - ปุ่มที่ไม่ได้กด fade ออก// ShowAnswers: แสดงว่าตัวเองถูก/ผิด + คะแนนที่ได้รอบนี้// Leaderboard: แสดง rank ปัจจุบันของตัวเอง// Finished: แสดง final rank + total score
```


### 4.4 Answer Button — Tailwind Classes


| ปุ่ม | Tailwind Classes (active) | Icon / Symbol |
| --- | --- | --- |
| Option A (Red) | bg-k-red hover:bg-red-600 text-white rounded-2xl p-6 text-xl font-bold w-full | ▲ Triangle |
| Option B (Blue) | bg-k-blue hover:bg-blue-700 text-white rounded-2xl p-6 text-xl font-bold w-full | ◆ Diamond |
| Option C (Yellow) | bg-k-yellow hover:bg-yellow-600 text-white rounded-2xl p-6 text-xl font-bold w-full | ● Circle |
| Option D (Green) | bg-k-green hover:bg-green-700 text-white rounded-2xl p-6 text-xl font-bold w-full | ■ Square |
| Disabled (all) | opacity-40 cursor-not-allowed pointer-events-none | — |


### 4.5 Countdown Ring (CountdownRing.razor)

SVG circle stroke-dashoffset animated — ลด stroke ทุก second จาก full ไป 0:

```
<svg viewBox="0 0 120 120" class="w-32 h-32">  <circle cx="60" cy="60" r="54" fill="none"          stroke="#374151" stroke-width="12"/>  <circle cx="60" cy="60" r="54" fill="none"          stroke="@ringColor" stroke-width="12"          stroke-dasharray="339.3"          stroke-dashoffset="@dashOffset"          stroke-linecap="round"          transform="rotate(-90 60 60)"          style="transition: stroke-dashoffset 1s linear"/>  <text x="60" y="68" text-anchor="middle"        class="text-3xl font-bold fill-white">@SecondsLeft</text></svg>// dashOffset = 339.3 * (1 - SecondsLeft / TimeLimitSec)// ringColor: green -> yellow -> red เมื่อเวลาน้อยลง
```


> **Note:** DONE?
Manual test: Host start game — Player เห็น 4 ปุ่มพร้อมกัน. Player กด — ปุ่ม lock ทันที. Timer countdown sync ทุก client. Timer หมด — เฉลยขึ้นทั้ง Host และ Player. Leaderboard เรียงคะแนนถูก.



## Phase 5: Quiz Builder


### 5.1 QuizBuilder.razor (/build)

Form สร้าง quiz — ทั้งหมดใน Blazor (ไม่มี JS form):

- Title: text input, required, max 100 chars
- Questions list: add/remove dynamically, drag-to-reorder (ใช้ HTML5 draggable attribute)
- Per question: question text, 2–4 option inputs, radio button เลือก correct answer, time limit dropdown (5/10/20/30 sec), point value (500/1000/2000)
- Validation: ทุก question ต้องมี text + ≥2 options + 1 correct answer
- Submit: call GameService.CreateQuiz → navigate ไป /quizzes

### 5.2 QuizList.razor (/quizzes)

- แสดง quiz ที่มีใน memory เป็น card list
- "Host this Quiz" button — สร้าง GameSession ใหม่ → navigate ไป /host/{pin}
- "Delete" button — ลบ quiz ออกจาก memory
- ถ้าไม่มี quiz แสดง empty state + ปุ่ม "Create your first quiz"

> **Note:** DONE?
สร้าง quiz 3 ข้อ → บันทึก → กด Host → PIN ปรากฏ → Player เข้าร่วม → เล่นจนจบ — ทุก quiz ที่สร้างใช้งานได้



## Phase 6: Security, Edge Cases & Cleanup


### 6.1 Edge Cases ที่ต้องจัดการ


| กรณี | Mitigation |
| --- | --- |
| Player disconnect ระหว่างเกม | Override OnDisconnectedAsync — ลบ player จาก session, broadcast PlayerLeft ให้ host |
| Host disconnect | ตรวจว่า connectionId ตรงกับ host — ถ้า host drop: pause game, แสดง "Host disconnected" ให้ players |
| SubmitAnswer หลัง timer หมด | Phase check ใน SubmitAnswer — reject ถ้าไม่ใช่ ShowQuestion |
| SubmitAnswer ซ้ำ (double tap) | HasAnswered flag ใน Player — set true ครั้งแรก, reject ครั้งถัดไป |
| optionIndex out of range | Validate 0 <= index < options.Count ก่อน record |
| PIN ที่ไม่มีอยู่ | JoinSession return JoinResult(false, "Game not found") |
| Nickname ซ้ำ | เพิ่ม suffix อัตโนมัติ (e.g. "Alice_2") หรือ reject — เลือก approach เดียวกันให้ consistent |
| Session memory leak | SessionCleanupService (BackgroundService) sweep session ที่ Finished หรือ CreatedAt > 8 ชั่วโมง |
| Quiz ไม่มี question | Validate ใน CreateQuiz — ต้องมี ≥1 question |
| StartGame บน session ที่ไม่ใช่ Lobby | Validate phase == Lobby ก่อน start |


### 6.2 SessionCleanupService

```
public class SessionCleanupService : BackgroundService{
private static readonly TimeSpan Interval = TimeSpan.FromMinutes(10);
private static readonly TimeSpan MaxAge   = TimeSpan.FromHours(8);
protected override async Task ExecuteAsync(CancellationToken ct)    {
while (!ct.IsCancellationRequested)        {
await Task.Delay(Interval, ct);
var cutoff = DateTime.UtcNow - MaxAge;
foreach (var s in _gameService.GetAllSessions()                .Where(s => s.Phase == GamePhase.Finished                         || s.CreatedAt < cutoff))            {                _timerService.Cancel(s.Pin);                _gameService.RemoveSession(s.Pin);            }        }    }}
```


## Timeline


| วัน | Phase | Acceptance Criteria |
| --- | --- | --- |
| วันที่ 1 (เช้า) | Phase 0: Setup | Project build สำเร็จ, Tailwind render, git commit แรก |
| วันที่ 1 (บ่าย) | Phase 1: Models + State machine | GameSession, Player, Quiz model compile ถูกต้อง, transition logic unit test ผ่าน |
| วันที่ 2 (เช้า) | Phase 2: GameService + TimerService | CreateSession, JoinSession, SubmitAnswer, scoring ทำงานถูก, timer broadcast ทุก 1 วิ |
| วันที่ 2 (บ่าย) | Phase 3: GameHub | Host + 2 Player ทดสอบ manual ผ่าน game loop 1 รอบ |
| วันที่ 3 (เช้า) | Phase 4: UI | HostLobby + PlayerLobby render ถูกต้องทุก phase, countdown ring เคลื่อนที่, answer button lock |
| วันที่ 3 (บ่าย) | Phase 5: Quiz Builder | สร้าง quiz ได้, บันทึก, host ทันที |
| วันที่ 4 | Phase 6: Edge cases + polish | Disconnect handling, cleanup service, error states ทุก scenario |


## Out of Scope (MVP)

ไม่ implement ใน v1 — defer ไป v2:

- User authentication / host accounts
- Persistent storage (SQLite/PostgreSQL)
- Image/media ใน question
- Team mode
- Rate limiting บน SignalR hub methods
- Analytics / export ผลคะแนน
- Audio/sound effects (confetti optional)
- Mobile PWA
KahootClone Spec v1.0 — Generated for Claude Code