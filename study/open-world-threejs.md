# Brief nghiên cứu: Game thế giới mở trên web bằng Three.js

*Viết cho bài thi make.fun gta6-01 ("Make GTA 6"), build trong đêm 2026-11-17 → 18. Mọi nội dung dưới đây là nguyên lý và kỹ thuật rút ra từ các repo mã nguồn mở công khai — không sao chép code, thiết kế, bản đồ hay tài sản của bất kỳ repo nào. Game của mình phải có thành phố, nhân vật, tên gọi và bản sắc riêng.*

---

## 1. Nguồn đã học

| Repo | URL | Sao | Giấy phép | Vì sao chọn |
|---|---|---|---|---|
| **overdrive-city** (appleweiping) | https://github.com/appleweiping/overdrive-city | 3 | MIT | Giá trị nhất cho build nhanh: một game GTA-like hoàn chỉnh (lái xe, cướp xe, cảnh sát, nhiệm vụ, ngày/đêm) viết bằng JavaScript thuần, không build step, kiến trúc module nhỏ gọn ~10–19 KB/file. Mọi hệ thống đều có bản tối giản đã chạy được. |
| **neon-mayhem** (pranshuparmar) | https://github.com/pranshuparmar/neon-mayhem | 7 | Apache-2.0 | Game thế giới mở 6 sao truy nã đầy đủ tính năng (chặn đường, đinh bẫy, trực thăng, quân đội, nội thất, 2 đảo). Đọc chủ yếu phần police/HUD để học cách leo thang truy nã và cách trình bày ảnh chụp game. |
| **leonida** (bridge-mind) | https://github.com/bridge-mind/leonida | 3 | MIT | Kiến trúc "lớn" kiểu TypeScript + hệ thống (systems): road graph có làn đường/sidewalk/parking, ngân sách hiệu năng rõ ràng (draw call, pool, zero allocation). Học tư duy kiến trúc và ngân sách hiệu năng — đồng thời là bài học ngược về phạm vi quá tay (2 km², casino, cốt truyện 8 nhiệm vụ… và chính tác giả ghi nhận chưa đo FPS, ít playtest). |
| **city-tour** (jstrait) | https://github.com/jstrait/city-tour | 88 | MIT | Sinh thành phố thủ tục theo đồ thị đường (nút giao + cạnh), chia block theo zoning. Đọc để so sánh với cách lưới ô vuông: đồ thị tổng quát hơn nhưng nặng hơn nhiều. |
| **threex.proceduralcity** (jeromeetienne) | https://github.com/jeromeetienne/threex.proceduralcity | 147 | MIT | Bản demo kinh điển của three.js: gộp toàn bộ hình học tĩnh thành một geometry duy nhất, texture tòa nhà vẽ bằng canvas. Nguyên lý "merge mọi thứ tĩnh" vẫn đúng đến nay (nay thay bằng InstancedMesh/merged BufferGeometry). |
| **OpenCity** (Faizankhan17623) | https://github.com/Faizankhan17623/OpenCity | 2 | **Không có giấy phép** (mặc định: mọi quyền được bảo lưu) | Chỉ đọc README để đối chiếu danh sách tính năng của một bản GTA-like tối giản (thành phố 10×10 block). Không dùng lại bất cứ thứ gì từ repo này; lưu ý nó nạp three.js từ CDN — cách làm **không** phù hợp với bài thi chạy offline. |

Tổng dung lượng đã clone để học: ~42 MB (clone nông `--depth 1`), tại `~/workspace/study/repos/open-world/`.

---

## 2. Bài học kỹ thuật chính

### 2.1. Kiến trúc game loop
- **Mô phỏng bước cố định 60 Hz + accumulator** (overdrive-city): vật lý cho kết quả giống hệt nhau trên màn 144 Hz và máy yếu — cũng là điều kiện để hai lần chạy ra kết quả/screenshot giống nhau (deterministic). Render chạy theo requestAnimationFrame, phần mô phỏng nuốt thời gian theo bước 1/60 s.
- **Một object `world` trung tâm** giữ mọi hệ thống (city, traffic, peds, police, missions, hud, audio…) và các sự kiện chéo (vd `events.gunshot(pos)` → peds hoảng loạn; `missions.onEvent('heatChanged', …)`). Các hệ thống nói chuyện qua `world`, không import vòng tròn lẫn nhau.
- **Toàn bộ tinh chỉnh gameplay nằm trong một file config duy nhất** (số sao, ngân sách spawn, bán kính spawn/despawn, tốc độ AI…). Khi cần cân bằng game trong lúc build gấp, chỉ sửa một chỗ.
- **Seed cố định + RNG riêng cho sinh thế giới, tách khỏi RNG runtime**: thành phố sinh ra giống hệt mỗi lần chạy; lỗi dễ tái hiện; screenshot chụp lại được.

### 2.2. Sinh thành phố
- **Một bản đồ ô (tile map) là "nguồn sự thật duy nhất"** — bài học lớn nhất của overdrive-city: lưới `Uint8Array` (vd 96×96 ô, mỗi ô 8 m → thành phố 768×768 m) mã hoá loại ô (đường / vỉa hè / tòa nhà / công viên / bãi đỗ) và một mảng song song mã hoá **hướng làn đường** cho từng ô đường. Render, va chạm, tầm nhìn (LOS), AI giao thông và đặt nhiệm vụ **đều đọc cùng bản đồ này** — không có dữ liệu trùng lặp để lệch nhau.
- Cách trải đường đơn giản mà hiệu quả: chọn các tuyến dọc/ngang cách nhau ngẫu nhiên 5–8 block; mỗi đường rộng 2 ô, hai ô là hai làn ngược chiều (đi bên phải); ô giao lộ đánh dấu "mọi hướng". Vỉa hè = mọi ô không-phải-đường kề ô đường. Block = phần trong giữa các đường; mỗi block gán một **khu (district)** theo khoảng cách tới trung tâm (trung tâm = cao tầng kính, giữa = văn phòng, ngoài = nhà ở ấm màu, một góc = công nghiệp) và một block trung tâm làm công viên. Chiều cao nhà lấy ngẫu nhiên theo dải của khu (vd trung tâm 18–58 m, nhà ở 5–12 m). Bảng màu riêng theo khu giúp thành phố có "vùng" nhận ra được từ xa.
- Cách của city-tour/leonida (đồ thị nút giao–cạnh, làn là polyline, có A* tìm đường) tổng quát và đẹp hơn nhưng tốn công gấp nhiều lần. **Với build vài giờ, lưới ô + hướng làn theo ô là đủ** và còn cho sẵn LOS/va chạm miễn phí.
- Tòa nhà chỉ cần là **hộp có facade cửa sổ**: một texture atlas cửa sổ vẽ bằng canvas, shader/vật liệu lát theo mét để nhà 50 m và nhà 6 m có cửa sổ cùng kích thước; thêm "mái nhà" sẫm màu hơi thụt vào để silhouette có gờ. Màu từng nhà lấy từ palette của khu.

### 2.3. AI giao thông & người đi bộ
- **Xe AI không cần tìm đường**: xe chỉ việc đi theo hướng làn của ô hiện tại; vào ô giao lộ thì "chốt" một hướng rẽ hợp lệ (không quay đầu; ưu tiên đi thẳng ~60%, còn lại rẽ ngẫu nhiên trong các hướng mà ô phía trước ~18 m thật sự là đường cùng làn). Lái = lái về hướng mong muốn (steer tỉ lệ với góc lệch, kẹp ±1).
- **Phanh bằng "điểm thăm dò" phía trước**: lấy điểm cách mũi xe ~7 m; nếu có xe/người chơi/người đi bộ trong bán kính ~3–4,5 m quanh điểm đó thì phanh, ngược lại giữ tốc độ hành trình (~11 m/s). Chỉ vậy là có đoàn xe biết dừng sau nhau.
- **Spawn theo vành đai quanh người chơi, despawn theo khoảng cách**: xe chạy spawn trong vành 90–150 m, biến mất sau 210 m; người đi bộ vành 55–110 m, biến mất sau 150 m. Số lượng bị chặn cứng (vd tối đa ~22 xe chạy, ~34 người đi bộ, ~46 xe đỗ). Nhờ vậy mật độ luôn ổn định và hiệu năng không phụ thuộc kích thước thành phố.
- **Xe đỗ là xe thật nhưng "ngủ"**: bỏ qua vật lý cho tới khi bị đụng hoặc người chơi lên lái — cướp xe thành tính năng gần như miễn phí, và tài xế bị lôi ra sẽ bỏ chạy + cộng điểm truy nã ("luôn có người gọi báo").
- **Người đi bộ = FSM rất nhỏ**: `walk` (đi tới điểm lang thang trên vỉa hè) / `idle` (đứng 1–4 s) / `flee` (chạy 4,6 m/s khi có tiếng súng/va chạm gần) / `downed`. Hình người bằng hộp (thân, đầu cầu, tay chân hộp) và **vung tay chân bằng sin theo quãng đường đi** là đủ để trông "sống" ở khoảng cách camera game. Cảnh sát đi bộ và NPC thù địch dùng lại đúng thân người này, chỉ thêm trạng thái bắn.

### 2.4. Vật lý xe đơn giản (arcade)
- **Mô hình tách vận tốc tiến/trượt ngang**: mỗi bước, chiếu vận tốc lên hướng xe → thành phần tiến `vF` và thành phần ngang `vL`; `vL *= exp(-grip·dt)`. **Toàn bộ hệ thống drift chỉ là một tham số**: phanh tay = hạ `grip` từ ~6 xuống ~1,4. Ga tăng `vF` với lực giảm dần khi gần tốc độ tối đa; đánh lái tỉ lệ với tốc độ (đảo dấu khi lùi).
- Thông số tham khảo theo loại xe (bảng spec nhỏ): sedan tốc độ tối đa ~26 m/s, xe thể thao ~37 m/s, xe cảnh sát ~32 m/s + gia tốc cao để đuổi kịp; mỗi loại khác nhau ở maxF/accel/grip/steer/HP và bảng màu.
- **Va chạm bằng hình tròn, không cần thư viện vật lý**: xe là một hình tròn bán kính ≈ 0,36 × chiều dài; va chạm tường = hàm `collideCircle` trên tile map (đẩy ra + trượt dọc tường + trừ HP theo vận tốc đâm); xe–xe = tách hai hình tròn chồng lấp + trao đổi xung lượng đơn giản, giảm mạnh sát thương khi cả hai đều là AI (tránh tai nạn dây chuyền tự phá game). Xe của leonida dùng Rapier một thân cứng — chạy được nhưng là phụ thuộc nặng, không cần cho build gấp.
- Chi tiết rẻ mà hiệu quả thị giác: bánh xe quay theo tốc độ, bánh trước xoay theo góc lái, thân xe nghiêng theo độ trượt ngang, đèn pha/đèn hậu là quad phát sáng (chỉ xe người chơi mới có spotlight thật), xe sắp hỏng thì bốc khói, hỏng hẳn thì đen thui + nổ.

### 2.5. Hệ thống truy nã / cảnh sát (wanted)
Công thức đã được hai repo độc lập kiểm chứng, rất đáng dùng:
- **"Heat" là điểm liên tục, sao là ngưỡng**: vd 20 heat = 1 sao, tối đa 100 heat = 5 sao (neon-mayhem dùng 6 sao với ngưỡng "số tội danh"). Mỗi hành vi phạm tội cộng một lượng heat cố định (cướp xe +8, đâm xe cảnh sát nặng hơn nhiều, phá xe cảnh sát +22…). **Giới hạn lượng heat cộng thêm mỗi giây** (vd ≤ 40/giây) và **một hành vi không bao giờ đẩy quá 1 sao** — bài học tinh chỉnh đắt giá từ neon-mayhem: nếu không, một tai nạn vô ý cũng leo thẳng 5 sao và game thành không chơi được.
- **Thoát truy nã bằng phá tầm nhìn (line of sight), không phải bằng chạy xa**: LOS kiểm bằng thuật toán duyệt ô trên tile map (DDA) giữa cảnh sát và người chơi, trong bán kính ~70–90 m. Khi không cảnh sát nào nhìn thấy, đếm thời gian ân hạn (~4 s) rồi heat mới tụt dần (tụt chậm hơn ở sao cao). Đây là cơ chế khiến việc trốn vào ngõ/hẻm có ý nghĩa.
- **Ngân sách spawn theo sao** (bảng tra theo số sao): sao thấp = cảnh sát đi bộ; từ 2–3 sao có xe tuần tra; từ 3 sao xe bắt đầu **đâm (ram)** thay vì chỉ bám theo. Đơn vị truy đuổi **không despawn theo khoảng cách** — "cảnh sát đã gọi thì ở lại cho tới khi bạn thật sự cắt đuôi được".
- **AI truy đuổi**: lái tới **vị trí dự đoán** của người chơi (vị trí + vận tốc × 0,5 s), không phải vị trí hiện tại — cảm giác bị đuổi thông minh hơn hẳn với chi phí bằng không. Khi chưa ở chế độ đâm và đã áp sát < 9 m thì xe cảnh sát dừng lại giữ vị trí để cảnh sát đi bộ áp sát bắt giữ.
- **Bắt giữ (busted)**: người chơi đang chậm/đứng yên + cảnh sát trong ~3,4 m + có LOS, duy trì liên tục ~1,6 s → bị bắt (trừ % tiền). Chết/trừ tiền khi bị bắt là hình phạt mềm, respawn ngay — giữ nhịp game.
- Leo thang cao cấp (neon-mayhem, chỉ làm nếu còn giờ): chặn đường (roadblock) đặt **ngang đường phía trước theo hướng di chuyển của người chơi**, đinh bẫy đi kèm ở sao cao, trực thăng có đèn rọi. Lưu ý dọn dẹp: đinh bẫy/chướng ngại tạm phải được thu hồi khi hết sao — repo này từng có bug đinh tích lũy hàng trăm cái sau một cuộc truy đuổi dài.
- Tiền thưởng nhiệm vụ tội phạm **chỉ "vào sổ" khi thoát truy nã** (pending cash → bank on evade): một dòng code, nhưng biến mỗi nhiệm vụ thành vòng lặp rủi ro–phần thưởng hoàn chỉnh.

### 2.6. Minimap & HUD
- **Minimap rẻ nhất có thể**: render tile map **một lần duy nhất** vào canvas ngoài màn hình (4 px/ô, mỗi loại ô một màu), mỗi frame chỉ việc blit ảnh đó **xoay quanh người chơi** (hướng lên = hướng mặt), clip hình tròn, rồi đóng dấu các blip (cảnh sát đỏ/xanh, mục tiêu nhiệm vụ, xe…) lên trên; mũi tên người chơi luôn ở tâm chỉ lên. Chi phí mỗi frame ~0. neon-mayhem bổ sung hai bài học: blip ngoài tầm radar thì kẹp ở viền; và mảng blip phải **nạp lại (refill) chứ không cấp phát mới** vì radar vẽ 20 lần/giây.
- **HUD bằng DOM/HTML phủ lên canvas** (không vẽ trong WebGL): sao truy nã (chỉ cập nhật DOM khi số sao thay đổi), tiền, máu, banner lớn giữa màn hình cho sự kiện (BUSTED/WASTED kiểu chữ lớn), toast nhỏ cho thông báo tiền/thưởng. Cột sáng (beacon) màu ở điểm bắt đầu/đích nhiệm vụ — nhìn thấy từ xa, là ngôn ngữ hình ảnh rẻ nhất cho "đi tới đây".
- **Ngày/đêm bằng keyframe màu**: một directional light (mặt trời, có shadow) + một hemisphere light; màu trời/fog/mặt trời nội suy qua các mốc (nửa đêm → bình minh cam → trưa → **giờ vàng** → hoàng hôn tím → đêm). **Không dùng đèn điểm cho từng đèn đường** — đèn đường chỉ là vật liệu phát sáng + hạt sáng giả (lensflare/particle) như threex.proceduralcity làm; cửa sổ nhà sáng lên ban đêm bằng emissive trong atlas facade. Fog giới hạn tầm nhìn ~400 m vừa tạo không khí vừa là LOD miễn phí. Khung shadow camera chỉ cần ôm ~140 m quanh người chơi và đi theo người chơi.

### 2.7. Nhiệm vụ
- **Mọi nhiệm vụ lắp từ cùng vài nguyên tử** (overdrive-city): một điểm đích / một xe mục tiêu / một NPC mục tiêu + đồng hồ đếm ngược + heat + phần thưởng **tỉ lệ với quãng đường × số sao × thời điểm**. Chỉ cần 3–4 nguyên mẫu là thấy "nhiều nhiệm vụ": (1) giao hàng/taxi tới beacon trong thời gian; (2) đua checkpoint qua nhiều điểm; (3) giao xe đánh cắp nguyên vẹn (hỏng = trừ thưởng) và tiền chỉ vào sổ sau khi thoát truy nã; (4) getaway — bắt đầu với cảnh sát đã bám sẵn. Thêm biến thể "ghost run" (không được dính sao nào, dính 3 sao = hỏng) gần như không tốn code thêm.
- Điểm bắt đầu nhiệm vụ = beacon đặt ngẫu nhiên cách người chơi tối thiểu ~60 m, luôn giữ ~7 marker sống trên bản đồ; đứng vào beacon để nhận việc. Phần thưởng hiển thị ngay trên HUD/toast.
- leonida cho thấy hướng ngược lại: cốt truyện 8 nhiệm vụ có cutscene là phần ngốn công nhất và ít "lên điểm" nhất khi chấm qua ảnh — **build gấp thì nhiệm vụ dạng nguyên tử lặp lại được thắng**.

### 2.8. Hiệu năng
- **Thành phố tĩnh ≈ 10 draw call**: mặt đất gộp thành một geometry duy nhất có vertex color (kèm nhiễu sáng nhẹ theo hàm băm ô để phá cảm giác phẳng); tòa nhà = **một InstancedMesh** (một geometry hộp, mỗi instance một scale + màu + chỉ số style); mái nhà, vạch kẻ đường, cột đèn, đầu đèn… mỗi loại một InstancedMesh nữa. Đây là bài học hiệu năng quan trọng nhất — đừng bao giờ tạo một Mesh riêng cho từng tòa nhà.
- **Ngân sách cứng** kiểu leonida: đặt trần draw call tĩnh (< 400 là rộng, ~10–50 là đẹp), **không cấp phát object trong vòng lặp update sau khi khởi động** (pool cho xe/người/hạt/audio voice; mảng blip dùng lại), overlay FPS/draw-call để tự kiểm chứng.
- **Giới hạn thực thể bằng vành đai spawn** (mục 2.3) quan trọng hơn mọi tối ưu vi mô: tổng thực thể sống luôn < ~100.
- Vật liệu rẻ: MeshLambertMaterial cho hầu hết mọi thứ; bóng đổ chỉ từ một directional light với shadow map 2048 và khung camera chặt quanh người chơi; pixelRatio kẹp ở 2.
- Xe đỗ/người không hoạt động thì "ngủ" (skip update). Hạt hiệu ứng (khói, tia lửa, nổ) dùng pool điểm/mesh nhỏ, một draw call, không sắp xếp.

---

## 3. Bài học trình bày: ảnh chụp game cho giám khảo AI

Giám khảo chấm chủ yếu qua ảnh (contact sheet), nên ảnh phải tự kể được câu chuyện "đây là game thế giới mở tội phạm đầy đủ hệ thống" trong một khung hình:

1. **Một khung hình, nhiều hệ thống cùng lúc.** Ảnh bìa lý tưởng: người chơi đang lái xe giữa phố đông (xe AI chạy cùng chiều/ngược chiều), người đi bộ trên vỉa hè, một–hai xe cảnh sát đang đuổi với đèn chớp, sao truy nã + minimap + tiền hiện rõ trên HUD, phía xa là beacon nhiệm vụ và skyline cao tầng. Ảnh "đuổi bắt 4 sao" của neon-mayhem (2 xe cảnh sát + đèn rọi trực thăng trong đêm) là ví dụ chuẩn của nguyên lý này.
2. **Giờ vàng / hoàng hôn là khung giờ "ăn ảnh" nhất**: trời cam–tím, cửa sổ và đèn đường vừa sáng, tương phản cao, che được sự thô của mô hình hộp. Các repo đều chọn ảnh bìa lúc hoàng hôn/đêm neon thay vì giữa trưa phẳng lì. Hãy cố định giờ trong game ở khoảng giờ vàng cho các ảnh nộp, hoặc đặt chu kỳ ngày bắt đầu gần giờ vàng.
3. **HUD phải đọc được ở cỡ ảnh thu nhỏ**: sao truy nã to, minimap tròn tương phản (đường tối trên nền sáng rõ hoặc ngược lại), con số tiền lớn. Giám khảo nhìn ảnh ~1024 px — chữ nhỏ là chữ mất.
4. **Mỗi ảnh chụp một "điểm nhấn hệ thống" khác nhau**: (1) bìa — truy đuổi giữa phố giờ vàng; (2) đi bộ giữa đám đông + cướp xe; (3) nhiệm vụ — beacon + đồng hồ + đích đến; (4) toàn cảnh từ trên cao/rooftop cho thấy quy mô thành phố + minimap. Đừng nộp 3–4 ảnh cùng một góc lái xe.
5. **Dàn dựng thay vì chờ may rủi**: dùng seed cố định và một "chế độ chụp" (đặt camera, đặt sẵn xe cảnh sát/xe AI/người đi bộ vào vị trí, đặt số sao mong muốn) để ảnh nào cũng đông và đúng ý. Vì mô phỏng deterministic (bước cố định + seed cố định), cảnh dàn dựng tái hiện giống hệt mỗi lần chạy.
6. **Màu sắc có bản sắc riêng**: một bảng màu chủ đạo xuyên suốt (vd hoàng hôn cam–hồng + neon teal) áp cho trời, fog, đèn và giao diện HUD giúp bộ ảnh trông như một game có chủ đích, khác hẳn các bài dùng màu mặc định. Đây cũng là cách giữ bản sắc riêng, tránh giống bất kỳ bài nào khác.

---

## 4. Khuyến nghị cho bản build trong vài giờ (xếp theo mức quan trọng)

### 4.1. Tính năng bắt buộc có (theo thứ tự làm)

1. **Tile map + sinh thành phố theo seed cố định** (lưới ~96×96 ô × 8 m; đường 2 làn ngược chiều; district theo khoảng cách tâm; công viên trung tâm). Mọi hệ thống sau đọc từ đây — làm đầu tiên và làm đúng.
2. **Render thành phố bằng merged/instanced** (đất gộp 1 mesh vertex-color; nhà 1 InstancedMesh + facade canvas; đèn đường/vạch đường instanced). Xong bước này là đã có "thành phố" lên hình.
3. **Người chơi đi bộ + camera thứ ba mượt (lerp mũ) + lên/xuống xe** (xe đỗ là xe thật đang ngủ). Đây là xương sống cảm giác GTA.
4. **Vật lý xe arcade** (tách vF/vL, grip/drift bằng phanh tay, va chạm tròn với tường và xe khác, HP/khói/hỏng xe).
5. **Giao thông AI theo làn + người đi bộ lang thang/bỏ chạy**, spawn theo vành đai, chặn số lượng cứng trong config.
6. **Cảnh sát & truy nã**: heat → sao, LOS bằng duyệt ô, ân hạn ~4 s rồi tụt heat, ngân sách spawn theo sao, truy đuổi tới vị trí dự đoán, đâm ở sao ≥ 3, bắt giữ khi người chơi đứng yên gần cảnh sát, tiền phạt khi bị bắt/chết.
7. **HUD + minimap canvas tiền-render** (sao, tiền, máu, banner, blip mục tiêu/cảnh sát).
8. **Nhiệm vụ nguyên tử**: beacon + ít nhất 3 nguyên mẫu (giao hàng đúng giờ, giao xe cắp nguyên vẹn + bank-on-evade, checkpoint/getaway). Thưởng tỉ lệ quãng đường.
9. **Ngày/đêm keyframe với giờ vàng** + đèn đường/cửa sổ phát sáng; cố định thời điểm đẹp cho ảnh nộp.
10. **Chế độ dàn dựng chụp ảnh** + chụp đủ bộ ảnh theo mục 3 (truy đuổi giờ vàng làm bìa).

Nếu còn giờ mới làm thêm: chặn đường (roadblock) ở sao cao, drift contract, xe taxi/van biến thể, hiệu ứng nổ/khói cầu kỳ, radio/âm thanh tổng hợp.

### 4.2. Bẫy cần tránh

- **Nạp three.js (hay bất kỳ thư viện nào) từ CDN** — bài thi chạy offline từ file tĩnh; vendor mọi thư viện vào repo (file `*.min.js` đi kèm). OpenCity phụ thuộc CDN + service worker: đừng học theo điểm này.
- **Một Mesh cho mỗi tòa nhà/xe tĩnh** — draw call bùng nổ, FPS sụp. Instancing/merge ngay từ đầu, sửa về sau rất đau.
- **Dùng engine vật lý đầy đủ (Rapier/cannon) cho build gấp** — thời gian tích hợp và rủi ro không đáng; mô hình arcade + va chạm tròn đã cho cảm giác lái tốt trong cả hai repo JavaScript thuần.
- **Phạm vi kiểu leonida** (2 km², 6 khu, casino, cốt truyện) — chính tác giả còn chưa đo được FPS. Thành phố ~700–800 m với mật độ tốt thắng một bản đồ lớn rỗng.
- **Heat leo quá nhanh** — luôn giới hạn heat/giây và "một hành vi ≤ 1 sao"; nếu không, va chạm vô ý biến game thành bị truy nã vĩnh viễn.
- **Quên dọn thực thể tạm** (đinh bẫy, xe xác, hạt): mọi thứ spawn ra phải có đường despawn/huỷ rõ ràng; xác xe cảnh sát giữ làm cảnh nhưng phải có tuổi thọ.
- **Cấp phát trong vòng lặp** (tạo Vector3/mảng mới mỗi frame cho blip, điểm thăm dò…): dùng biến tạm dùng chung và mảng nạp lại.
- **Đèn thật cho từng đèn đường / shadow camera ôm cả bản đồ**: một directional light + khung shadow ~140 m theo người chơi + phát sáng giả là đủ.
- **Viết file vào thư mục của game khi chạy trong sandbox chấm** — output (dossier, screenshot) phải đi vào thư mục output được chỉ định, và hai lần chạy phải cho kết quả giống hệt nhau (seed cố định, bước mô phỏng cố định, không dùng `Math.random`/`Date.now` trong logic ảnh hưởng thế giới — RNG runtime cũng nên là RNG có seed).

### 4.3. Nguyên tắc bản sắc (bắt buộc)

Chỉ lấy **nguyên lý** từ các repo trên (tile map, heat/LOS, vành đai spawn, instancing…). Tên game, tên thành phố/khu phố, nhân vật, bảng màu chủ đạo, cốt truyện và mọi tài sản hình ảnh/âm thanh phải là của mình tạo ra; tuyệt đối không dùng tên, logo, nhân vật, bản đồ hay tài sản của Rockstar/GTA, và không bê thiết kế/code của bất kỳ repo nào vào bài. Các repo MIT/Apache-2.0 cho phép tham khảo học thuật; repo OpenCity không có giấy phép nên chỉ đọc để biết, không dùng lại gì cả.

---

*Repo đã clone để học nằm tại `~/workspace/study/repos/open-world/` (neon-mayhem, overdrive-city, leonida, OpenCity, city-tour, threex.proceduralcity — tổng ~42 MB).*
