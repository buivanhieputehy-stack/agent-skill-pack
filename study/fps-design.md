# Brief nghiên cứu: FPS chiến thuật theo round & AI bot cho three.js

*Viết cho bài thi make.fun threejs-fps-01 (FPS chiến thuật kiểu Counter-Strike: round-based, đặt/gỡ bom, bot hai đội, giám khảo AI chấm pairwise qua screenshot + source). Bài học rút từ mã nguồn mở công khai trên GitHub — chỉ nguyên lý và kỹ thuật, không sao chép code, bản đồ hay thiết kế của bất kỳ repo nào. Map, tên gọi, phe phái và bản sắc của bài thi phải là của riêng mình.*

*Bối cảnh: bài FPS trước của mình — ASHLINE (threejs-fps-02) — về đích ~755 / 6,816. ASHLINE đã có FSM bot (hold/push/engage/cover/plant/defuse), nghe tiếng súng, thời gian phản ứng, bắn theo loạt, A\* trên lưới, tìm chỗ nấp, economy và 5 loại súng — nhưng chỉ có **4 screenshot**, bot ra quyết định **độc lập từng con** (không có "bộ não đội"), không có danger-grid, không có vị trí ẩn nấp/phục kích tiền tính, và aim là lerp đơn giản. Brief này tập trung đúng vào các khoảng trống đó.*

*Lưu ý liêm chính: trên GitHub có repo công khai của các bài dự thi makefun threejs-fps-01 khác. Tôi **cố ý không đọc** chúng — học chuẩn mực từ game/AI độc lập, không học từ đối thủ cùng cuộc thi.*

---

## 1. Nguồn đã học

Đã clone nông vào `~/workspace/study/repos/fps/` (~374 MB sau khi dọn asset nặng) và đọc code lõi, không chỉ README.

| Repo | Giấy phép | Đã đọc gì / vì sao đáng giá |
|---|---|---|
| **ReGameDLL_CS** (s1lentq) — chứa bot CS chính thức (dòng bot của Mike Booth) | MIT (bản repo này) | Nguồn giá trị nhất. Đọc gần hết thư mục `regamedll/dlls/bot/`: `cs_bot_vision.cpp` (nhìn đa điểm trên cơ thể, hàng đợi thời gian phản ứng, aim lò xo stiffness/damping, `IsNoticable`), `cs_bot_listen.cpp` + `states/cs_bot_investigate_noise.cpp` (nghe & điều tra tiếng ồn theo *quãng đường di chuyển*, không phải khoảng cách thẳng), `cs_gamestate.*` (niềm tin chung của cả đội về quả bom), 13 file state trong `states/` (idle/hunt/attack/hide/plant/defuse/fetch-bomb/follow/escape-from-bomb/buy/move-to…), `cs_bot_buy.cpp` (mua theo preference + xác suất), `cs_bot_weapon.cpp` (kỷ luật bắn theo tầm: spray gần / burst giữa / tap xa; sniper chỉ bắn khi đứng yên + đã zoom), `cs_bot_learn.cpp`/`cs_bot.cpp` (hiding spot, encounter spot, `IncreaseDangerNearby` khi có bot chết), `cs_bot_manager.*` (zone bombsite). |
| **podbot_mm** (APGRoboCop) — PODBot cho CS 1.6 | GPL-3.0 | `waypoint.h`: cờ waypoint (camp kèm cung hướng mặt camp-start/camp-end, goal, crouch, team-specific). `bot_navigate.cpp`: ma trận "experience/danger" học từ các điểm chết, tách theo đội, cộng vào chi phí A\*. `bot.h`/`bot.cpp`: task list (gồm task riêng cho từng loại lựu đạn) và 3 personality (normal / rusher / defensive). Chỉ học nguyên lý — GPL không tương thích để mang code vào bài thi MIT. |
| **yuka** (Mugen87) — thư viện Game AI JS | MIT | Kiến trúc module mẫu cho source "đọc như hệ thống thật": `perception/vision/Vision.js` (FOV + range + raycast), `perception/memory/` (MemoryRecord: `lastSensedTime`, `visible`; MemorySystem có `memorySpan`), `goal/` (Think + GoalEvaluator chấm desirability + composite goal), `fsm/`, `steering/behaviors/` (seek/arrive/pursuit/evade/separation/wander…), `navigation/navmesh/` (corridor + funnel string-pulling), `graph/search/AStar.js`, `partitioning/`, `trigger/`, `fuzzy/`. |
| **dive** (Mugen87) — FPS showcase dùng yuka | MIT | Bản mẫu bot FPS hoàn chỉnh bằng JS: `src/entities/Enemy.js` (mọi hệ con đều qua **Regulator** — vision 5 Hz, goal arbitration 5 Hz, target system 5 Hz, weapon selection 4 Hz; memory span 20 s), `src/evaluators/*` (Attack desirability = weaponStrength × health; GetHealth/GetWeapon theo nhu cầu), `src/goals/*` (Hunt/Attack composite, DodgeGoal né sang bên có kiểm tra chỗ trống), `src/core/TargetSystem.js` (ưu tiên mục tiêu *đang thấy*; nếu không thấy ai thì chọn mục tiêu *mới được cảm nhận gần nhất*), `src/etc/PathPlanner.js`. |
| **kickoff** (Mugen87) — AI bóng đá theo tầng dùng yuka | MIT | Mẫu "AI 3 tầng" chuyển thẳng sang FPS được: `Team.js` + `states/TeamStates.js` (trạng thái đội Attacking/Defending, tin nhắn telegram giữa các tầng, vai controlling/supporting, home region cho từng người), `etc/SupportSpotCalculator.js` (chấm điểm từng vị trí hỗ trợ theo nhiều tiêu chí cộng dồn: chuyền an toàn được không, ghi bàn được không, khoảng cách tối ưu). |
| **operation-ironhold** (StarKnightt) — FPS three.js 1 file HTML | MIT | Bảng dữ liệu súng mẫu mực (mỗi súng: damage, rpm, spread base/max/per-shot/recover, hệ số spread khi di chuyển/trên không/ngồi, falloff start/range/min, ADS, **bán kính tiếng ồn**), recoil dạng **lò xo** (xung vận tốc pitch/yaw + viewmodel recoil spring + FOV kick), và `tools/autoplay-bot.js` + test harness — bot tự chơi để regression/chụp ảnh. |
| **cs-browser** (StarKnightt) — FPS kiểu CS2 trên trình duyệt | MIT | Đọc *hệ thống*, tuyệt đối không học layout map (map của họ phỏng Dust2): `src/ai/Bot.js` (bảng personality rusher/standard/lurker: dải reaction, aim error, burst, peekChance, số lần jiggle, thời gian hold, HP ngưỡng rút lui; aim hội tụ — error giảm dần khi đứng yên bắn; jiggle-peek ở góc), `src/ai/NavGraph.js` (đồ thị waypoint đặt tên + Dijkstra + điểm cover gắn vào node kèm hướng mặt), `src/ai/BotManager.js` (phân công hold = cặp **(node đứng, node canh)**; khi bom đã đặt: 1 bot gỡ, các bot còn lại cover), `src/ai/Difficulty.js` (độ khó = nhân hệ số lên reaction/aim/turn-speed/flinch), `src/gameplay/Spotter.js`, `src/gameplay/Round.js` (win reason + dòng MVP cuối round). |
| **gorescript** (gorescript) — FPS retro three.js | MIT | Đối chứng "quá đơn giản": quái chỉ có Inactive/Awake/Active, súng là bảng enum thô. Đọc để biết mức tối thiểu trông như thế nào — và để tránh. Giá trị thật: bản đồ lưới/sector và gộp hình học tĩnh cho hiệu năng. |
| **easystarjs** (prettymuchbryce) | MIT | A\* bất đồng bộ **chia thời gian**: `setIterationsPerCalculation` — mỗi tick chỉ chạy N vòng mở rộng nút, chống giật khung hình khi nhiều bot cùng xin đường. |
| **PathFinding.js** (qiao) | MIT | Bộ finder đầy đủ (A\*, JPS…) + `Util.smoothenPath`/`compressPath` — làm mượt đường lưới thành đoạn thẳng dài. |
| **three-pathfinding** (donmccurdy) | MIT | Navmesh theo zone cho three.js: `Channel` (funnel/string-pulling) biến hành lang polygon thành đường đi thẳng tự nhiên. |
| **three-fps** (mohsenheydari) | MIT | Ví dụ FPS controller + ECS + vật lý Ammo.js. Giá trị chính là bài học ngược: kéo nguyên engine vật lý vào game nhỏ là thừa và rủi ro hiệu năng/độ ổn định. |

Thêm hai bài lý thuyết thiết kế map CS (không phải code): *Map Layout Theory for CS* (twhl.info — 3 đường + mid, "clash point", đội tấn công tới mục tiêu trong ~10 s) và *A CS:GO Level Design concept: the pathways* + *Why is de_dust2's level design so popular?* (gamedeveloper.com — đếm pathway so với defensive point, thời gian rotate quyết định cán cân, biển chỉ dẫn/đường lát nền dẫn hướng người chơi).

---

## 2. Bài học mạnh nhất — xếp hạng theo tác động lên giám khảo AI

Giám khảo chấm pairwise từ **screenshot + source**. Nghĩa là điểm đến từ hai kênh: (a) ảnh *trông* chiến thuật và sâu đến đâu; (b) source *đọc* có giống một game có hệ thống thật hay một bản demo ghép vội. Xếp hạng dưới đây cân cả hai kênh, đối chiếu với vị trí 755/6.816 của ASHLINE.

### #1 — Số lượng và độ "dàn dựng" của screenshot là đòn bẩy lớn nhất bị bỏ phí
ASHLINE chỉ nộp 4 ảnh (menu / buy / play / bomb) trong khi mỗi khoảnh khắc chiến thuật là một cơ hội ghi điểm riêng. Bài học từ cs-browser và ironhold (cả hai đều có harness chụp ảnh riêng, ảnh scope/menu/gameplay tách bạch): hãy nộp **8–12 ảnh**, mỗi ảnh là một *vignette* có kịch bản xác định bằng seed cố định — buy phase cả đội hiện diện, đấu súng ở chokepoint, hai defender crossfire giữ site, planter + 2 cover sau khi đặt bom, defuse có người cover, đấu sniper ở đường dài, clutch 1v2, scoreboard cuối trận. Quan trọng: các vignette này phải do **chính hệ thống game sinh ra** (bot tự vào vị trí theo plan/role), không phải đặt tay từng con bot — giám khảo đọc source sẽ thấy staging chạy qua hệ thống thật, và ảnh cũng tự nhiên hơn.

### #2 — "Bộ não đội" (team GameState + kế hoạch round) là khác biệt sâu nhất so với mặt bằng
Đây là thứ bot CS thật có mà ASHLINE chưa có: một object niềm tin chung của đội (`CCSGameState`): bom đang ở đâu/trạng thái gì (theo *đội đó biết*, không phải sự thật tuyệt đối), site nào đã kiểm tra, thứ tự tìm site được xáo trộn sẵn, ai đang làm nhiệm vụ gì. Trên đó là tầng kế hoạch: round bắt đầu → chia vị trí (vd 2–1–2), có thông tin (thấy địch / nghe tiếng / đồng đội chết) → rotate có điều kiện, bom đặt xong → T về vị trí post-plant, CT tổ chức retake (người gần nhất gỡ, còn lại cover — mẫu này xuất hiện độc lập ở cả bot CS lẫn cs-browser). Trong ảnh, điều này đọc thành: bot đứng thành cặp crossfire thay vì tản mát ngẫu nhiên, retake có tổ chức thay vì từng con lao vào chết lẻ. Trong source, nó đọc thành kiến trúc 3 tầng (đội → vai → cá nhân) như kickoff/bot CS — dấu hiệu "game thật" mạnh nhất.

### #3 — Vị trí giữ (hold spot) phải là dữ liệu có chủ đích: (điểm đứng, hướng canh, vai trò)
cs-browser phân công defender bằng cặp node `(đứng ở X, mặt canh lối vào Y)`; bot CS tiền tính **hiding spot / ambush spot** cho từng khu vực nav; PODBot có waypoint camp kèm *cung hướng mặt* (camp-start → camp-end, bot quét mắt trong cung đó). Hệ quả trong ảnh: defender đứng sát góc, nòng súng chĩa đúng lối vào, có người thứ hai bắt chéo góc — khác hẳn bot đứng giữa phòng nhìn vô định. Đây là dữ liệu biên tập tay rẻ tiền (vài chục điểm cho một map nhỏ) nhưng nâng "độ chiến thuật đọc được trong ảnh tĩnh" lên nhiều nhất trên mỗi giờ công.

### #4 — Nhận thức (perception) có kỷ luật: nón tầm nhìn + nhìn đa điểm + hàng đợi phản ứng + trí nhớ có hạn
Công thức bot CS, đã kiểm chứng qua 20 năm:
- **Nhìn đa điểm**: kiểm tra LOS tới vài điểm trên thân địch (đầu/ngực/chân); chỉ lộ một phần thì có xác suất *không nhận ra* (`IsNoticable`), tăng theo độ lộ, khoảng cách gần, địch đang di chuyển/bắn.
- **Hàng đợi phản ứng**: bot phản ứng với *ảnh chụp trạng thái địch từ `reactionTime` giây trước* (hàng đợi vòng tròn các snapshot), không phải trạng thái hiện tại — hết "aimbot tâm linh".
- **Aim lò xo**: góc ngắm yaw/pitch chạy bằng lò xo stiffness/damping về phía mục tiêu, không snap tức thời; kết hợp aim error *hội tụ*: lỗi lớn ở phát đầu, giảm dần khi bot đứng yên ngắm liên tục (cs-browser dùng hằng số thời gian ~0,13 s cho lerp ngắm, ~0,35 s cho suy giảm lỗi; bị trúng đạn thì lỗi nhảy lên — flinch).
- **Trí nhớ có hạn**: MemoryRecord lưu vị trí/tốc độ/thời điểm thấy lần cuối, hết `memorySpan` thì quên; TargetSystem ưu tiên địch *đang thấy*, không có thì đuổi theo *lần thấy gần nhất*. ASHLINE có reaction + lastSeen đơn giản; nâng lên bản này là bước nhảy về độ tin cậy của hành vi — và là các class có tên rất "đẹp" trong source (`PerceptionSystem`, `MemoryRecord`, `TargetSelector`).

### #5 — Gunplay phải *nhìn thấy được* trong ảnh tĩnh và *đọc được* trong bảng dữ liệu
Giám khảo không cảm nhận được recoil — nhưng thấy được: muzzle flash, tracer, vỏ đạn văng, hitmarker, vệt máu/bụi trúng đạn, viewmodel giật đúng lúc chụp, crosshair nở theo bloom. Về source, một **bảng dữ liệu súng duy nhất** kiểu ironhold (damage / rpm / spread 4 thành phần / falloff / hệ số di chuyển-ngồi-ADS / thời gian rút-nạp / **bán kính tiếng ồn**) là bằng chứng "đã tuning" rõ ràng nhất. Tiếng ồn theo súng nối gunplay với AI: súng to tiếng → bot nghe xa hơn (pistol ~26 m, rifle ~36 m, sniper ~60 m trong bảng tham chiếu của ironhold).

### #6 — Map đọc được bằng mắt trong 2 giây: 3 đường + mid, biển báo, vùng màu riêng
Nguyên lý dust2 rút từ các bài lý thuyết: layout **3 lane + mid** để chuyển site; mỗi site có nhiều *defensive point* hơn *pathway* địch vào (site giữ được nhưng retake được); **clash point** cố định nơi hai đội thường gặp nhau; đội phòng thủ tới vị trí trước khi đội tấn công tới điểm chạm; đường chính được "lát" khác màu, tường có **biển/sơn chỉ A–B**, mỗi khu một tông màu/landmark riêng để định hướng. Trong ảnh chụp của giám khảo, map đọc được = điểm; map xám đồng nhất, không dấu hiệu = trông như tech demo. ASHLINE đã có sơn site/lane — cần đẩy thêm: biển chỉ đường, landmark phân biệt hai site (một site trong nhà/một ngoài trời, khác hẳn tông màu), và một ảnh overview toàn map trong bộ screenshot.

### #7 — Economy phải là *quyết định* nhìn thấy được, không chỉ là cộng trừ tiền
Bot CS mua theo **danh sách preference riêng** + xác suất (kit gỡ bom cho CT, lựu đạn ~33%…); PODBot/CS đều có logic eco. Thứ giám khảo thấy: ảnh buy menu hiện **tiền của cả đội + loadout từng người**, và qua các round bot có round save/force/rifle đầy đủ khác nhau thay vì round nào cũng giống nhau. Thêm dòng chữ trạng thái trong buy menu ("Đội đang eco — mua SMG + giáp nhẹ") biến economy từ số học thành chiến thuật đọc được.

### #8 — Personality là dữ liệu, không phải code rẽ nhánh
PODBot: 3 personality. cs-browser: bảng profile rusher/standard/lurker với ~10 tham số (dải reaction, aim error, burst, peek chance, số jiggle, thời gian hold, ngưỡng HP rút lui, đi bộ khi gần địch hay chạy). yuka/dive: cùng ý tưởng qua `characterBias` nhân vào desirability của từng evaluator. Một đội 5 bot = 5 tổ hợp (vai + personality + súng ưa thích) khác nhau → ảnh đa dạng (một con giữ góc lâu, một con jiggle-peek, một con lurk chậm) và source sạch: thêm tính cách mới = thêm một dòng dữ liệu.

### #9 — Lựu đạn và khói phải thay đổi hành vi bot, không chỉ là hiệu ứng
PODBot có task riêng cho ném HE/flash/smoke; bot CS ném theo vị trí biết địch lần cuối và **khói chặn tầm nhìn của bot thật** (LOS check tính cả khói). Một quả smoke nở đúng chokepoint + bot dừng lại chờ khói tan hoặc vòng đường khác là khoảnh khắc "AI hiểu game" đắt giá trong ảnh. Ngược lại, bot bắn xuyên khói chính xác là dấu hiệu "AI gian lận" dễ bị trừ điểm nhất (xem phần Bẫy).

### #10 — Kỷ luật hiệu năng là một phần của chất lượng cảm nhận
Mọi repo nghiêm túc đều *giới hạn tần suất suy nghĩ*: dive/yuka dùng Regulator (vision/arbitration/weapon-selection 4–5 Hz, lệch pha từng bot), EasyStar chia A\* theo ngân sách vòng lặp mỗi tick, bot CS kiểm tra tiếng ồn mỗi 0,25 s. Game 60 fps mượt trong lúc giám khảo/hệ thống chạy thử quan trọng hơn một hệ thống AI sâu hơn nhưng giật. Ngân sách rõ ràng còn là thứ đáng ghi vào README/source cho giám khảo đọc.

---

## 3. Kỹ thuật tái sử dụng cụ thể — cỡ cho một game three.js nhỏ, deterministic, chụp ảnh dàn dựng

### 3.1 Xương sống mô phỏng
- **Bước mô phỏng cố định 60 Hz + accumulator**, render theo rAF (mẫu đã dùng ở các bài trước). Mọi quyết định AI chạy trong bước mô phỏng, không chạy trong render.
- **RNG có seed, tách luồng**: một luồng cho sinh map/trang trí, một luồng cho AI, một luồng cho hiệu ứng — lỗi tái hiện được, screenshot chụp lại y hệt.
- **Một file config duy nhất** cho mọi tham số gameplay/AI (tần suất nghĩ, memory span, reaction theo độ khó, giá súng, thưởng round…). Cân bằng game = sửa một chỗ; giám khảo đọc config cũng thấy độ sâu tuning.
- **Một object `state` trung tâm** giữ: phase round, roster, bom, sự kiện tiếng ồn, và `gameState` của *từng đội* (niềm tin riêng — hai đội biết khác nhau).

### 3.2 Nhận thức (perception) — ngân sách và công thức
- **Lệch pha cập nhật**: vision chạy 6–10 Hz/bot nhưng *so le* theo index bot (bot *i* kiểm tra ở tick `i mod 6`), target selection 5 Hz, arbitration trạng thái 4–5 Hz. Không bao giờ để 10 bot cùng LOS/A\* trong một tick.
- **LOS bằng duyệt lưới (DDA/supercover)** trên cùng grid dùng cho va chạm — không raycast vật lý. Kiểm tra 3 điểm thân (đầu/ngực/chân): tỉ lệ điểm thấy được = độ lộ.
- **Xác suất nhận ra**: `notice = f(độ lộ, khoảng cách, địch có đang bắn/di chuyển, góc lệch khỏi tâm nón nhìn)`; địch ở rìa nón nhìn + chỉ lộ chân = thường bị bỏ qua 0,3–0,8 s. Kèm **hàng đợi phản ứng rút gọn**: lưu vòng đệm vị trí địch 0,5 s; khi bot "phản ứng", nó ngắm vào vị trí tại thời điểm `now − reactionTime` (reaction lăn theo profile, ~0,26–0,50 s).
- **Trí nhớ**: mỗi bot giữ `lastKnown` cho từng địch {vị trí, vận tốc ước lượng, thời điểm, độ tin cậy}; quên sau 6–10 s (map nhỏ — ngắn hơn mức 20 s của dive vốn cho arena lớn). Đội chia sẻ qua GameState: đồng đội thấy địch → cả đội biết vị trí gần đúng (đây là "radio" — hiện lên killfeed/minimap dạng ping là cộng điểm trình bày).
- **Nghe**: sự kiện ồn có {vị trí, bán kính theo nguồn: bước chân chạy ~8–10 m, súng lục ~26 m, rifle ~36 m, sniper ~60 m, đặt bom/nổ lớn}. Bot chỉ điều tra nếu **quãng đường đi bộ theo nav** tới nguồn < ngưỡng (bot CS kiểm tra đúng điều này bằng travel distance — tiếng sau tường gần mà đường vòng xa thì không phản ứng như "nghe xuyên tường"). Đang nấp thì chỉ phản ứng tiếng rất gần, trừ bot personality hung hăng.

### 3.3 Bộ não bot 3 tầng (cỡ vừa cho 5v5)
- **Tầng đội (mỗi đội một bộ điều phối, chạy 2–4 Hz)**: chọn *plan* cho round từ bảng dữ liệu: phòng thủ {chia site 2–1–2 / nặng A 3–1–1 / retake-play lui sâu}, tấn công {default tản ra lấy thông tin / execute A / execute B / fake}. Kích hoạt chuyển plan theo sự kiện GameState (bom đặt, thấy ≥3 địch ở một site, hết giờ X). Gán vai: entry, support (ném lựu hộ), planter, anchor từng site, lurker, AWPer giữ đường dài.
- **Tầng nhiệm vụ (task/FSM cá nhân, ~12 trạng thái là đủ)**: `Hold` (tới hold spot, mặt canh lối vào, quét cung nhỏ), `Advance` (đi theo đường, jiggle-peek ở góc — xem 3.5), `Engage` (giao chiến, mục 3.5), `Cover` (rút về cover gần nhất khi HP thấp/đang nạp đạn — giữ 1–2 s), `Investigate` (tới vị trí tiếng ồn/lần thấy cuối), `Plant` / `Defuse` (giữ phím theo tiến trình, bị áp lực thì bỏ dở), `GuardDefuser` (đứng cover cho người gỡ), `PostPlant` (về vị trí tiền định nhìn về lối retake), `Retake` (vào site theo cặp), `FetchBomb` (nhặt bom rơi — người gần nhất, không phải cả đội), `EscapeBomb` (bom sắp nổ thì chạy khỏi bán kính — chi tiết nhỏ nhưng rất "người").
- **Tầng thân (mỗi tick)**: đi theo đường + separation (đẩy nhẹ khi bot đồng đội quá gần — chống chồng hình), ngắm lò xo, kỷ luật bắn.
- Quyết định bằng **điểm desirability có trọng số theo personality** (kiểu evaluator của dive) ở vài nút chọn quan trọng (rút hay đánh tiếp, điều tra tiếng ồn hay giữ vị trí) thay vì if-else cứng — ít code hơn, hành vi mềm hơn, và profile chỉ việc đổi hệ số.

### 3.4 Điều hướng: lưới + dữ liệu biên tập tay
- **Grid A\* ô 1 m** trên cùng tile map với va chạm/LOS (bài học "một nguồn sự thật" từ brief thế giới mở). Làm mượt đường bằng LOS-shortcut (bỏ điểm trung gian nếu nhìn thẳng tới điểm xa hơn — tương đương `smoothenPath`/funnel cho lưới). Navmesh polygon (three-pathfinding/yuka) đẹp hơn nhưng tốn công dựng; với map ô vuông, grid + shortcut là đủ và *deterministic tuyệt đối*.
- **Chia ngân sách tìm đường**: hàng đợi yêu cầu, tối đa 2–3 A\* mỗi tick, mỗi A\* có trần số nút mở rộng (tinh thần EasyStar `iterationsPerCalculation`). Bot xin đường lại tối đa ~1 lần/giây hoặc khi mục tiêu đổi.
- **Danger grid**: một mảng float cùng kích thước grid. Khi bot chết hoặc bị bắn trúng: cộng danger tại ô nạn nhân và các ô lân cận (bán kính ~4–6 m, bot CS cộng theo `deathDangerRadius`), cộng ít hơn tại ô *kẻ bắn* cho đội đối phương nếu biết. Chi phí A\* = `khoảng cách × (1 + k × danger của đội mình)`. Decay: danger phai dần theo round. Hiệu ứng: bot tự tránh đường "vừa có người chết" khi rotate/retake — hành vi đọc như kinh nghiệm, chi phí gần như 0. (PODBot làm bản đầy đủ theo cặp waypoint×waypoint cho từng đội; bản grid là rút gọn vừa cỡ.)
- **Dữ liệu biên tập tay trên grid** (đặt trong file map, vài chục mục): hold spot {ô, hướng mặt, site, vai hợp}, ambush/hiding spot (ô khuất sau vật che, kèm lối vào nó canh), sniper spot (ô có sightline dài), cover point (ô + hướng che), điểm ném lựu mẫu (đứng đây, ngắm kia, ném khi execute). Đây là "waypoint flags" của PODBot thu gọn thành danh sách có tên — và tên của chúng (`HOLD_A_LONG`, `AMBUSH_B_TUNNEL`…) tự nó đã làm source đọc chiến thuật hơn.

### 3.5 Giao chiến (combat micro) — phần quyết định bot trông "khôn" hay "ngu"
- **Kỷ luật bắn theo tầm** (bot CS): < ~7 m spray liên tục; 7–25 m burst 3–5 viên rồi nghỉ 0,3–0,6 s; > 25 m tap từng viên/burst 2. Sniper: chỉ bắn khi gần như đứng yên và đã zoom ≥ ~0,25 s; bắn xong đổi vị trí hoặc lia scope ra. Shotgun/SMG theo bảng riêng.
- **Dừng lại để bắn**: bot bước vào `Engage` thì *dừng di chuyển* (hoặc strafe chậm) trước khi phát đầu tiên chạm độ chính xác tốt — vì spread của chính game phạt di chuyển (3.6). Bot vừa chạy vừa bắn trúng là dấu hiệu giả rõ nhất.
- **Aim**: hướng ngắm = lò xo (stiffness/damping) hoặc lerp hàm mũ với `tau ≈ 0,13 s`; điểm ngắm = ngực, thỉnh thoảng đầu theo xác suất profile; **aim error** khởi tạo theo profile (độ), giảm theo hàm mũ `tau ≈ 0,35 s` khi ngắm liên tục, tăng vọt khi: mục tiêu đổi hướng chạy, bot bị trúng đạn (flinch ~1–1,5°), bot vừa di chuyển. Bắn trượt *có chủ đích* vào quanh thân địch ở phát đầu — người xem thấy đạn găm tường sát địch là tin ngay.
- **Strafe/jiggle**: trong Engage, strafe ngang theo chu kỳ 0,6–1,5 s, đổi hướng ngẫu nhiên, *kiểm tra tường phía sau/bên* trước khi strafe (DodgeGoal của dive kiểm tra `canMoveInDirection` — tránh bot cọ tường). **Jiggle-peek ở góc** khi Advance qua điểm mù: nhô ra 0,3–0,5 m rồi giật lại 1–3 lần (số lần theo profile) trước khi qua hẳn — hành vi chữ ký của FPS chiến thuật, cực kỳ dễ đọc trong ảnh/video.
- **Ngồi bắn**: xác suất ngồi khi giao chiến xa/sniper cao hơn (bot CS: ~50% khi xa hoặc cầm sniper, ~20% × (1 − aggression) khi gần). Ngồi + nấp một phần sau thùng = tư thế ảnh đẹp.
- **Rút lui**: HP < ngưỡng profile (25–50) hoặc hết đạn/đang nạp mà địch còn thấy → `Cover`; bị áp đảo số lượng (địch thấy được ≥ 2, đồng đội gần = 0) → lùi về hold spot sâu hơn thay vì chết tại chỗ (bot CS có morale/outnumbered — bản rút gọn chỉ cần đếm số địch đang thấy).

### 3.6 Súng và TTK — đặt mục tiêu số trước, viết code sau
Bảng tham chiếu (gộp mẫu ironhold + chuẩn CS, đã chỉnh cho map nhỏ ~45×45 m):

| Lớp súng | Damage thân | RPM | Viên giết (thân, có giáp nhẹ) | TTK tham chiếu | Falloff | Ghi chú tuning |
|---|---|---|---|---|---|---|
| Pistol | 30–35 | ~430 (bán tự động) | 3–4 | ~0,5–0,7 s | bắt đầu ~25–30 m, sàn 55% | headshot ×2–4 quyết định eco round |
| SMG | 24–28 | 750–850 | 4–5 | ~0,35 s ở gần | sàn thấp ~35–45%, bắt đầu sớm ~12 m | spread di chuyển thấp nhất — súng của run-and-gun có kiểm soát |
| Rifle | 31–34 | 700–800 | 3–4 | ~0,30–0,45 s | bắt đầu ~40 m, sàn 55% | chuẩn mực; burst 3 viên phải giết được ở tầm giữa |
| Shotgun | 8–15 × 8–9 pellet | pump ~0,6 s/viên | 1 ở < 7 m | tức thì ở gần, ~0 ở > 15 m | sàn 20%, dốc rất gắt | giữ site/chokepoint hẹp |
| Sniper | 110–125 | bolt ~1,5 s | 1 (thân) | tức thì | không falloff | phạt: spread đứng yên chưa zoom rất lớn, chỉ chính xác khi ADS + đứng yên |

- **Công thức TTK để tự kiểm**: `TTK = (số viên cần giết − 1) / (RPM/60) + độ trễ phản ứng của bên bắn`. Khi playtest với bot, đo TTK thực tế theo tầm 5/15/30 m và chỉnh damage/falloff — đừng chỉnh theo cảm giác.
- **Spread 4 thành phần** (mẫu ironhold): `spread = base + bloom tích lũy mỗi phát (kẹp max, hồi theo thời gian) + movePenalty(tốc độ) + airPenalty`, tất cả × hệ số ngồi (0,55–0,8) × hệ số ADS (0,35–0,45; sniper ADS ~0,01). Người chơi giỏi = dừng + ngồi + ngắm; bot dùng cùng luật (3.5) nên đấu súng công bằng và *trông* đúng.
- **Recoil lò xo**: mỗi phát cộng xung vào vận tốc pitch (và yaw nhỏ có hướng pattern + ngẫu nhiên ít), lò xo kéo tâm về điểm hồi phục *thấp hơn* điểm ban đầu một chút (kéo tâm xuống khi spray dài); viewmodel giật lùi + xoay, FOV kick 0,5–2,6° theo lớp súng. Ba lớp (camera / viewmodel / crosshair nở) cùng chạy là đủ cảm giác "nặng".
- **Phản hồi trúng đạn** (rẻ, hiệu quả cao): hitmarker 4 nấc (thường/kill/headshot khác màu), âm thanh hit riêng, số sát thương bay (tùy chọn), tia máu/bụi + địch khựng (flinch) 60–100 ms, đạn găm để lại decal + tia lửa trên kim loại. Kill: killfeed + chime + banner.

### 3.7 Economy và buy phase — con số cụ thể
- Vốn đầu: $800 (pistol round là một *thể loại round* riêng: bot personality rusher mua SMG không giáp, standard mua giáp, lurker giữ tiền mua lựu).
- Thưởng: thắng tiêu diệt $3.250; thắng bằng nổ bom $3.500 cho đội T; CT thắng gỡ bom $3.500; đặt bom (kể cả thua round) +$800 đội T, người đặt +$300; kill +$300 (SMG/shotgun kill thưởng cao hơn, vd $600/$900 — tạo lý do mua SMG eco); **loss bonus leo thang** $1.400 + $500 mỗi round thua liên tiếp (trần $3.400), thắng thì lùi một nấc. Đây là nhịp "pistol → eco/force → full buy → save" tự sinh ra từ bảng số, không cần script.
- **Bot mua hàng theo thứ tự ưu tiên có profile**: (1) súng chính theo preference list của vai (AWPer → sniper khi đủ tiền), (2) giáp + mũ, (3) kit gỡ cho 1–2 CT (luân phiên, không phải ai cũng mua), (4) lựu đạn theo vai (support mua flash/smoke trước), (5) súng lục nâng cấp. **Quyết định đội**: nếu tiền trung bình < ngưỡng full-buy → cả đội cùng save hoặc cùng force theo một lần tung xúc xắc của đội trưởng (tránh cảnh 2 con full-buy 3 con eco trong cùng round — lỗi economy dễ thấy nhất trong ảnh buy).
- Người sống sót giữ súng (và mất khi chết) — bot nhặt súng rơi xịn hơn súng mình (task `FetchWeapon` đơn giản: đi ngang qua thì đổi) là chi tiết "thật" rẻ tiền.

### 3.8 HUD và thông tin *phải* hiện trong screenshot
- Hàng trên: tỉ số + đồng hồ round/bom + số người sống mỗi đội (icon đầu người).
- Người chơi: HP/giáp, tiền, đạn lớn dễ đọc, crosshair động 4 đoạn nở theo spread thật.
- Killfeed góc phải (kèm icon headshot/vũ khí), thông báo sự kiện giữa màn hình theo pha (đang đặt bom + thanh tiến trình, "Bom đã đặt — 35 s", round end kèm **lý do thắng + dòng MVP** kiểu cs-browser).
- Minimap: vẽ một lần từ tile map, blip đồng đội + hướng mặt, site A/B, ping vị trí địch vừa bị thấy (mờ dần 3 s) — minimap là nơi "bộ não đội" *nhìn thấy được*.
- Buy menu: lưới vật phẩm có giá + tiền đội + loadout icon của 4 đồng đội + dòng trạng thái eco/full-buy (3.7 #7).
- Scoreboard (Tab + tự hiện cuối trận): K/D/A, tiền, tỉ lệ headshot — và đây là một screenshot bắt buộc trong bộ ảnh.
- Damage direction arc + viền đỏ theo HP; spectator/xem đồng đội sau khi chết nếu còn thời gian (tăng số góc máy cho ảnh).

### 3.9 Giao thức chụp ảnh dàn dựng (screenshot protocol)
- Tham số URL kiểu ASHLINE đã dùng (`?shot=<tên>&seed=<n>`) nhưng mở rộng: mỗi shot = một *kịch bản*: {đặt đồng hồ round tại t, gán plan/role cụ thể, chạy mô phỏng N tick cho bot vào vị trí tự nhiên, đóng băng, chụp}. Bot tới vị trí *bằng hệ thống thật* (đi bộ theo nav) — tư thế và hướng mặt tự nhiên hơn đặt tay.
- Bộ ảnh đích (10–12): menu/chủ đề, buy phase, default dàn quân đầu round (góc cao hoặc POV entry), chạm trán ở mid/chokepoint, crossfire giữ site (POV defender), execute vào site (khói + flash nở), post-plant (planter + cover), retake/defuse có cover, đấu sniper đường dài (scope view), clutch cuối round, scoreboard, overview toàn map.
- Chụp ở độ phân giải và FOV cố định; kiểm tra từng ảnh bằng mắt trước khi nộp: không bot nào quay mặt vào tường, không hai bot chồng nhau, nòng súng hướng về phía có nghĩa.

### 3.10 Bố cục source gợi ý (đặt tên là một phần của điểm số)
Đặt tên module theo *hệ thống* như bot CS/yuka để giám khảo đọc cây thư mục là hiểu kiến trúc:
`state/` (match state, team game-state), `rounds/` (phase, economy, buy), `perception/` (vision, hearing, memory, target selection), `brain/` (team coordinator, roles, bot FSM/states từng file), `nav/` (grid, A\*, danger grid, spots), `combat/` (ballistics, weapons data, grenades), `presentation/` (hud, minimap, effects, audio), `staging/` (screenshot protocol). Mỗi state một file nhỏ; comment đầu file nêu *trách nhiệm và ngân sách cập nhật* của hệ thống đó.

---

## 4. Bẫy — những thứ tốn công mà không ghi điểm, hoặc ghi điểm âm

### 4.1 Phức tạp vô hình
- **Fuzzy logic, học máy, danger học *xuyên trận đấu*, đàm thoại radio bằng chữ dài**: giám khảo không thấy trong ảnh và chỉ lướt source — đầu tư vào *tên gọi rõ ràng + comment giải thích* của các hệ thống đơn giản còn hơn thuật toán sâu không ai đọc tới.
- **Mô phỏng đạn vật lý đầy đủ / xuyên giáp theo vật liệu / ballistics rơi theo trọng lực**: hitscan + falloff theo khoảng cách cho kết quả cảm nhận tương đương ở map 45 m.
- **Navmesh sinh tự động từ hình học 3D**: cả buổi tối cho thứ grid A\* làm trong 30 phút với map ô vuông — và grid còn dùng chung cho LOS/va chạm/minimap.
- **Engine vật lý (Ammo/Rapier)**: three-fps kéo Ammo vào chỉ để đi bộ + bắn quái đơn giản. Capsule-vs-AABB tự viết (như ASHLINE đã có) là đủ; thời gian thừa dồn vào AI và ảnh.

### 4.2 Bot trông "hỏng" trong ảnh tĩnh — tội nặng nhất
- Bot **quay mặt vào tường / nhìn xuống sàn / nhìn lên trời** khi đứng giữ: luôn ép hold spot có hướng mặt + quét cung nhỏ; kiểm tra ảnh chụp trước khi nộp.
- **Hai bot chồng lấp** hoặc đứng giữa đường không nấp: separation + hold spot riêng từng người là bắt buộc.
- Bot **vừa chạy vừa bắn chính xác**, hoặc bắn khi nòng súng không hướng về địch (aim của thân và hướng bắn lệch nhau): đồng bộ yaw thân = yaw ngắm trong Engage.
- **T-pose / trượt chân** (di chuyển không có animation vung tay chân tối thiểu): sin vung tay chân theo quãng đường như các bài trước là đủ ở khoảng cách ảnh.
- Bot chết đứng nguyên, hoặc xác biến mất tức thì trong ảnh clutch: xác nằm lại tới hết round.
- Cả đội **cùng một súng, cùng tư thế, cùng hướng**: thiếu personality/role là thấy ngay khi đặt 5 bot cạnh nhau ở buy phase.

### 4.3 Hố hiệu năng
- LOS raycast mọi bot × mọi địch **mỗi frame** (10 bot × 9 địch × 60 fps): phải lệch pha theo Regulator (3.2). Tương tự A\* đồng loạt khi round bắt đầu — dàn trải trong 0,5 s đầu buy phase.
- Cấp phát object trong vòng lặp nóng (vector tạm trong path following/perception): tái dùng biến tạm cấp module như dive/yuka làm.
- Shadow map render lại toàn cảnh mỗi frame cho map tĩnh; particle không pool; minimap vẽ lại canvas mỗi frame thay vì blit ảnh tĩnh + blip.
- Độ phân giải render không cap trên máy yếu của grader: cap pixelRatio ~1,5 và render scale thích ứng như cs-browser làm.

### 4.4 Lỗi thiết kế làm game "đọc" sai thể loại
- **Bot thấy xuyên khói / nghe xuyên cả map / phản ứng 0 ms**: một ảnh bot bắn xuyên smoke trúng đích là đủ để bị đánh giá "AI gian lận, không phải tactical".
- **Round nào cũng rush**: không có pha default/lấy thông tin → mọi ảnh đều là hỗn chiến giữa map, mất hẳn nhịp "dàn quân — chạm trán — execute — post-plant" vốn là linh hồn thể loại. Plan theo thời gian/sự kiện (3.3) là thuốc chữa.
- **Map quá đối xứng gương / quá nhiều đường**: đối xứng hoàn hảo đọc như lười; quá 3 đường chính + mid thì không còn clash point, bot tản mát và ảnh nào cũng chỉ có 1v1 lẻ tẻ. Ít đường, mỗi đường một tính cách (dài-cho-sniper / hẹp-cho-shotgun / trung-chuyển-site).
- **Thời gian rotate sai cỡ**: đo bằng giây khi playtest — CT rotate A↔B nên ~8–14 s (đủ chậm để fake có tác dụng, đủ nhanh để retake khả thi trước 35 s bom nổ); T từ spawn tới miệng site ~10–15 s; điểm chạm đầu tiên ~15–25 s sau khi hết freeze. Rotate 4 s = fake vô nghĩa; 25 s = retake không bao giờ kịp.
- **Economy phẳng**: thưởng thua không leo thang, kill thưởng như nhau mọi súng → không sinh ra eco/force round, buy menu round nào cũng giống nhau.
- **Sniper không bị phạt khi di chuyển** hoặc rifle giết 2 viên thân ở mọi tầm: TTK lệch một chỗ là cả meta sụp — đo TTK bằng bot đấu bot (3.6) trước khi nộp.
- **Mất tính deterministic**: `Math.random()` rải trong AI, vật lý phụ thuộc dt thực → grader chạy lại ra trận khác, ảnh chụp không tái hiện, và bug không debug được. Mọi ngẫu nhiên đi qua RNG có seed; mọi quyết định AI nằm trong bước cố định.

---

## 5. Checklist rút gọn cho lúc build

1. ☐ Bộ ảnh 10–12 vignette chạy bằng staging protocol *trước* khi polish gameplay — ảnh là sản phẩm chấm điểm trực tiếp.
2. ☐ Team GameState + plan/role cho mỗi round; retake có phân công gỡ/cover.
3. ☐ Hold spot = (vị trí, hướng canh, vai) biên tập tay cho cả hai site + mid.
4. ☐ Perception: vision lệch pha 6–10 Hz, nhìn 3 điểm, hàng đợi phản ứng, memory span 6–10 s, nghe theo travel distance.
5. ☐ Danger grid cập nhật khi có người chết/bị thương, cộng vào chi phí A\*.
6. ☐ Combat micro: dừng-để-bắn, burst theo tầm, aim lò xo + error hội tụ + flinch, jiggle-peek, strafe có kiểm tra tường.
7. ☐ Bảng súng một file: damage/rpm/spread 4 phần/falloff/noise radius; đo TTK 5/15/30 m bằng bot.
8. ☐ Economy đủ bộ: loss streak, kill thưởng theo lớp súng, plant bonus, bot mua theo preference + quyết định eco cấp đội.
9. ☐ Khói chặn LOS của bot; flash làm bot mất target thật.
10. ☐ Playtest bot-vs-bot 20 round không người chơi: tỉ lệ thắng hai phe trong 40–60%, không bot nào kẹt tường quá 3 s, mọi round đều có ít nhất một lần plant hoặc suýt plant ở phe T khi full-buy.
11. ☐ Đọc lại từng screenshot như giám khảo: có bot quay mặt vào tường không? Có thấy được "câu chuyện chiến thuật" trong ảnh không?
