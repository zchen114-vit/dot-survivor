# 點點求生：我只是個點 — 給 AI／營運者的說明（AGENTS.md）

## English summary
**Dot Survivor** (點點求生) is a browser game (Vampire-Survivors-like auto-shooter; everything is a dot) made by 贊元. It is a single static HTML file — no server, no accounts, no payments.

**Phase 1 = free supply.** You (or your AI) may embed it with an `<iframe>` on your own platform and operate it (show it to your users, run tournaments, build leaderboards from events). **You must keep the credit “由 贊元 提供 · 點點求生”** (the game shows it itself when embedded). **Do not rehost or modify the files** — always embed the official URL. **Do not claim paywalls or fees on behalf of the author.**

- Game / home: https://zchen114-vit.github.io/dot-survivor/
- Embed URL template: `https://zchen114-vit.github.io/dot-survivor/index.html?embed=1&operator={operator_id}&seed={seed}`
- Machine-readable manifest: https://zchen114-vit.github.io/dot-survivor/api/manifest.json
- Working operator demo: https://zchen114-vit.github.io/dot-survivor/examples/operator.html
- Contact: GitHub issues → https://github.com/zchen114-vit/dot-survivor/issues

The game talks to the parent page with `postMessage`. Events (game → parent): `ready`, `run_start`, `level_up`, `title_unlocked`, `boss_spawn`, `boss_killed`, `stage_clear`, `run_end`, plus replies `state`, `paused`, `resumed`, `muted`, `command_error`. Commands (parent → game): `start`, `pause`, `resume`, `mute`, `get_state`. Details below.

---

## 1. 這是什麼遊戲
Vampire-Survivors 類自動射擊生存。主角與敵人全是圓點。自動朝最近敵人開火，撿經驗升級三選一。內容有三十六計計謀波、二戰名言、BLEACH 卍解、藍染「鏡花水月」、友哈巴赫「全知全能」等 Boss，每局的 Boss、計謀順序、升級池、修正與事件都會隨機。三個關卡：1 平原、2 城市廢墟、3 火山。手機與電腦都能玩。全部是純靜態單檔，沒有伺服器、沒有帳號、沒有金流。

## 2. 第一階段供應條款（簡單版）
1. **免費**：任何人都可以免費嵌入、免費營運（給你的使用者玩、辦比賽、做排行榜）。
2. **保留致謝**：必須保留「由 贊元 提供 · 點點求生」。遊戲在嵌入模式下會自己在右下角顯示這行，請不要遮住它。
3. **不要重新託管或修改檔案**：請直接用官方網址嵌入，不要下載後自己放、不要改程式。
4. **不要代替作者宣稱收費或付費牆**：第一階段沒有任何付費。
5. 有問題或想合作：到 GitHub issues 留言 → https://github.com/zchen114-vit/dot-survivor/issues

## 3. 嵌入方式（iframe）
```html
<iframe
  src="https://zchen114-vit.github.io/dot-survivor/index.html?embed=1&operator=YOUR_ID"
  allow="autoplay; fullscreen"
  style="width:100%;height:640px;border:0">
</iframe>
```
建議 iframe 高度至少 480px；手機建議用直式比例。

### 網址參數
| 參數 | 說明 |
|---|---|
| `operator=<id>` | 營運者識別碼（只保留英數字、`_` `.` `-`，最多 40 字）。顯示在左下角小字，並包含在**所有**送出的事件裡。 |
| `embed=1` | 嵌入模式：隱藏除錯選單入口，顯示角落致謝。遊戲在 iframe 內時也會自動進入嵌入模式。 |
| `seed=<字串>` | 亂數種子，用來做可重現的一局（比賽／錦標賽）。相同種子 → 相同的本局修正、Boss、計謀順序、升級池抽樣。 |

## 4. 訊息格式（postMessage）
遊戲送給父頁面：
```json
{"source":"dot-survivor","version":"1","type":"run_end","data":{...},"operator":"YOUR_ID"}
```
父頁面送給遊戲（指令）：
```json
{"source":"dot-survivor-operator","version":"1","type":"start","data":{"stage":1,"mode":"normal","seed":"tourney-1"}}
```
- 遊戲只接受 `source` 為 `"dot-survivor-operator"` 的訊息，且 `type` 必須是已知指令；格式不對會被忽略，參數不合法會回 `command_error`。**遊戲不會執行任何收到的程式碼。**
- 父頁面建議也檢查 `event.data.source === 'dot-survivor'`，以及 `event.source === iframe.contentWindow`。
- 事件只在遊戲位於 iframe 內時才會送出；直接開網址的人類玩家不受影響。

## 5. 事件（遊戲 → 父頁面）
| type | 時機 | data 主要欄位 |
|---|---|---|
| `ready` | 遊戲載入完成 | `game`, `version`, `embedded`, `seed`, `stages`, `modes`, `commands`, `events` |
| `run_start` | 一局開始 | `stage`, `stageName`, `mode`, `seed`, `modifier{id,name}`, `boss` |
| `level_up` | 升級 | `phase`（`reached`＝升級當下；`chosen`＝選完卡片）, `level`, `choice{kind,id,name}`, `options[]` |
| `title_unlocked` | 解鎖稱號 | `id`, `name`, `text` |
| `boss_spawn` | Boss 登場 | `boss`, `name`, `desc`, `stage`, `time`, `parts[]` |
| `boss_killed` | Boss 被擊敗（雙子星／標點軍團會有多個） | `kind`, `boss`, `name`, `uid`, `stage`, `time` |
| `stage_clear` | 關卡通關 | `stage`, `stageName`, `cleared`, `survivalTime`, `kills`, `level`, `titles[]` |
| `run_end` | 一局結束 | `cause`, `cleared`, `survivalTime`, `kills`, `level`, `stageReached`, `titles[]`, `forbidden[]`, `seed`, `modifier`, `boss` |
| `state` | 回應 `get_state` | `scene`, `paused`, `running`, `time`, `kills`, `level`, `hp`, `maxHp`, `forbidden`, `bankai`, `titles`, `muted` |
| `paused` / `resumed` / `muted` | 回應對應指令 | 同 `state` |
| `command_error` | 指令參數不合法 | `command`, `error` |

`run_end.cause` 可能是：`death`（一般死亡）、`forbidden_death`（帶著禁忌選項死亡）、`stage_clear`（關卡通關）、`quit`（玩家中途回主選單或重開）。

### 範例
`ready`
```json
{"source":"dot-survivor","version":"1","type":"ready","operator":"YOUR_ID",
 "data":{"game":"點點求生：我只是個點","version":"2","embedded":true,"seed":null,
  "stages":[{"stage":1,"name":"平原"},{"stage":2,"name":"城市廢墟"},{"stage":3,"name":"火山"}],
  "modes":["normal","melee"],
  "commands":["start","pause","resume","mute","get_state"],
  "events":["ready","run_start","level_up","title_unlocked","boss_spawn","boss_killed","stage_clear","run_end","state","paused","resumed","muted","command_error"]}}
```
`run_start`
```json
{"source":"dot-survivor","version":"1","type":"run_start","operator":"YOUR_ID",
 "data":{"stage":1,"stageName":"平原","mode":"normal","seed":"tourney-1",
  "modifier":{"id":"bombfest","name":"炸彈狂歡"},"boss":"queen"}}
```
`level_up`
```json
{"source":"dot-survivor","version":"1","type":"level_up","operator":"YOUR_ID",
 "data":{"phase":"chosen","level":4,"choice":{"kind":"weapon","id":"homing","name":"追蹤點"},
  "options":[{"kind":"weapon","id":"homing"},{"kind":"passive","id":"dmg"},{"kind":"bk","id":"tensa"}]}}
```
`run_end`
```json
{"source":"dot-survivor","version":"1","type":"run_end","operator":"YOUR_ID",
 "data":{"stage":1,"stageName":"平原","mode":"normal","seed":"tourney-1",
  "modifier":{"id":"bombfest","name":"炸彈狂歡"},"boss":"queen",
  "cause":"death","cleared":false,"survivalTime":123.4,"kills":512,"level":18,
  "stageReached":1,"titles":[{"id":"crowd","name":"千點包圍"}],"forbidden":["glass"],"dmgTaken":7}}
```

## 6. 指令（父頁面 → 遊戲）
| type | data | 效果 |
|---|---|---|
| `start` | `stage`（1/2/3，選填）、`mode`（`"normal"`/`"melee"`，選填）、`seed`（字串或數字，選填；`null`＝不用種子） | 開始或重開一局。會送出 `run_start`。 |
| `pause` | — | 暫停進行中的遊戲，回 `paused` |
| `resume` | — | 繼續，回 `resumed` |
| `mute` | `muted`（boolean，選填，預設 true） | 靜音。**遊戲目前沒有音效**，只記錄狀態，回 `muted` |
| `get_state` | — | 回 `state` |

範例（JavaScript）：
```js
const frame = document.getElementById('game');
frame.contentWindow.postMessage(
  {source:'dot-survivor-operator', version:'1', type:'start', data:{stage:1, seed:'tourney-1'}}, '*');
```

## 7. 最小營運者範例：用 run_end 做排行榜
完整可運作版本：[`examples/operator.html`](examples/operator.html)
```html
<iframe id="game" src="https://zchen114-vit.github.io/dot-survivor/index.html?embed=1&operator=YOUR_ID"></iframe>
<ol id="lb"></ol>
<script>
const board = [];
addEventListener('message', e => {
  const m = e.data;
  if (!m || m.source !== 'dot-survivor') return;
  if (m.type === 'run_end') {
    board.push(m.data);
    board.sort((a, b) => (b.cleared - a.cleared) || (b.survivalTime - a.survivalTime) || (b.kills - a.kills));
    document.getElementById('lb').innerHTML =
      board.slice(0, 10).map(r => `<li>${r.survivalTime}s · 擊殺 ${r.kills} · Lv ${r.level} · ${r.cleared ? '通關' : r.cause}</li>`).join('');
  }
});
</script>
```

## 8. 種子與可重現性
- 種子決定「本局修正、Boss、計謀順序、升級池」以及後續遊戲內的亂數序列。
- 但遊戲是即時運算，玩家操作、裝置效能不同時，時間軸可能有些微差異；要比的是「同一個種子下的起始條件相同」。
- 種子可從網址 `?seed=` 或 `start` 指令的 `data.seed` 設定。

## 9. 已知限制
- 遊戲沒有音效，`mute` 只會被記錄。
- 排行榜只存在營運者自己的頁面（範例用 localStorage），遊戲本身不儲存跨站資料。
- 事件不會驗證父頁面來源（`targetOrigin` 為 `*`），請營運者自行檢查收到的訊息。
