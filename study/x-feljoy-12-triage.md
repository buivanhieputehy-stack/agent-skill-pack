# Triage: Bài X của @Feljoy_ix — "12 GitHub repos that teach your agent taste and art direction"

- Nguồn: https://x.com/Feljoy_ix/status/2123351196731858950 (Felix @Feljoy_ix, 2026-11-19)
- Ngày kiểm tra: 2026-11-20
- Khôi phục danh sách: API công khai của X cắt bài dài ở ~205 ký tự nên bản đầu chỉ thấy mục 1–2. Toàn văn lấy được qua fxtwitter API (đủ 12 mục kèm link GitHub), đối chiếu chéo với video đính kèm (tải về, trích 31 khung hình bằng ffmpeg): video là bảng ghim 12 thẻ polaroid — **đủ 12 tên khớp với toàn văn**, nhưng thứ tự đánh số trên video khác thứ tự trong bài viết (video: 01=HyperFrames, 04=Blender MCP, 05=Taste Skill, 06=unslop, 11=RAEA).
- Phương pháp: xác minh danh tính + danh tiếng qua GitHub API; 5 repo ứng viên được clone read-only (`--depth 1`) vào `~/workspace/study/repos/x-feljoy/`; quét tĩnh toàn bộ phần skill (install hooks, shell script, network call, env/secret access, eval/exec, base64 che giấu, từ khóa ví/seed). **Không cài, không chạy bất kỳ code nào.**
- Kết quả tổng: **5 ADOPT · 7 SKIP · 0 REJECT** (không mục nào độc hại, không link chết — sạch hơn hẳn danh sách lần trước)

## Bảng 12 mục (theo thứ tự bài viết gốc)

| # | Mục | Repo | Sao | Kết luận | Lý do |
|---|-----|------|-----|----------|-------|
| 1 | Taste Skill | Leonxlnx/taste-skill | 118,904 · MIT · tạo 2026-02 · push 2026-11-08 | **ADOPT** | Skill "anti-slop" cho frontend: art direction, ảnh thật từ kho mở, kiểm tra bằng browser thật — đúng mảnh "gu thẩm mỹ" còn thiếu cho các bài web/game make.fun |
| 2 | Logo Design | kaankiziltug/logo-design-skill | 7,357 · MIT · tạo 2026-09 · push 2026-11-13 | **ADOPT** | Skill thiết kế logo trọn quy trình (brief → concept → SVG → kiểm thử 16px/1 màu → bàn giao) + thư viện tham chiếu 1.400+ logo SVG thật |
| 3 | unslop | heydamir/unslop | 18,675 · CC-BY-4.0 · tạo 2026-10-29 · push 2026-11-15 | **ADOPT** | Skill sửa giao diện "vibe-coded" thành thiết kế có chủ đích: audit dấu hiệu AI → định hướng 5 dòng → 9 lượt sửa theo thứ tự. Bổ sung đúng khâu hậu kỳ cho taste-skill |
| 4 | pixelfx | patch-gg/pixelfx | 8,311 · MIT · tạo 2026-10-30 · push 2026-11-13 | **ADOPT** | 244 hiệu ứng pixel-art viết bằng code (lửa, nổ, phép, nhặt đồ…) + skill tự chế hiệu ứng mới theo vòng draft–render–nhìn–tinh chỉnh. "Game juice" có sẵn cho các bài game make.fun |
| 5 | teardown | elvarofficial/teardown | 3,841 · MIT · tạo 2026-10-30 · push 2026-10-31 | **ADOPT** | Skill biến một cỗ máy thật thành mô phỏng 3D tương tác tháo rời được (three.js, 1 file HTML offline) rồi quay thành phim 60 fps — trúng chuyên môn máy móc của người dùng; chạy thật cần npm + Playwright (để sau, cần người dùng duyệt như Remotion) |
| 6 | manimgx | academa-labs/manimgx | 2,819 · MIT · tạo 2026-10 · push 2026-11-16 | SKIP | Engine video toán học (lõi Rust GPU, repo 159 MB) — phải cài stack nặng, và video giải toán không thuộc hướng video sôi động/hài hước của người dùng (cùng lý do đã SKIP Manim lần trước) |
| 7 | RAEA | shinyobjectz/raea | 2,793 · **không rõ license (NOASSERTION)** · tạo 2026-10 · push hôm nay | SKIP | Engine render bằng GPU (Rust + Bevy, thiên macOS) — nặng, chưa rõ giấy phép, chồng lấn pipeline Remotion/HyperFrames đã có |
| 8 | OpenDesign | nexu-io/open-design | 108,518 · Apache-2.0 · tạo 2026-04 · push 2026-11-19 | SKIP | Ứng dụng workspace thiết kế nguyên khối (repo 3,66 GB) — không phải skill, phải cài app nặng; phần tri thức thiết kế đã được 3 skill adopt ở trên bao phủ |
| 9 | HyperFrames | heygen-com/hyperframes | 87,046 · Apache-2.0 · tạo 2026-03 · push hôm nay | SKIP | **Đã adopt từ danh sách lần trước** (6 skill doctrine HyperFrames đang nằm trong custom-skills) |
| 10 | Remotion | remotion-dev/remotion | 74,359 · license riêng của Remotion · từ 2020 · push 2026-11-19 | SKIP | Bản thân thư viện — phần đáng học là skills, **đã adopt lần trước** (remotion-best-practices). Cài runtime vẫn chờ người dùng duyệt |
| 11 | Three.js | mrdoob/three.js | 118,971 · MIT · từ 2010 · push hôm nay | SKIP | Thư viện 3D nền tảng — Amani đã nắm vững, không cần "học" qua danh sách này (giữ nguyên kết luận lần trước) |
| 12 | Blender MCP | ahujasid/mcp-for-blender | 35,055 · MIT · tạo 2025-03 · push 2026-11-18 | SKIP | Đây là BlenderMCP thật, nổi tiếng (khác hẳn mục "blender-agents" không tồn tại bị REJECT lần trước). Nhưng nó là **tool/server** chứ không phải skill tri thức: muốn dùng phải cài Blender + chạy MCP server, mà người dùng hiện không có pipeline Blender nào |

## Các skill đã adopt

Clone gốc (read-only) nằm ở `~/workspace/study/repos/x-feljoy/`; bản dùng được copy vào `~/workspace/custom-skills/` (không chạy installer/npm/pip nào).

### 1. taste-skill — từ Leonxlnx/taste-skill
- **Là gì:** Skill `design-taste-frontend` (tasteskill 2.5.1): quy trình dựng website công ty ở tầm figma.com/x.ai — phân loại trang theo loại hình kinh doanh (software/product/service/place) rồi áp luật riêng cho từng loại; 9 house rules (mỗi section một màn hình, cạnh trái/phải bằng nhau, ảnh thật có bản quyền rõ ràng, micro-interaction chuẩn…), thư viện tham chiếu + assets (nền, hiệu ứng, cảnh) và script kiểm tra/chốt chất lượng bằng Chrome headless thật.
- **Bằng chứng an toàn:** `install.sh` đã đọc toàn bộ — chỉ tạo symlink từ `skills/` vào thư mục skill của agent, không tải gì về. Script chỉ spawn Chrome headless cục bộ để chụp/kiểm tra trang; env chỉ đọc `CHROME_PATH`/đường temp; network gồm localhost + các kho ảnh mở (Unsplash, Wikimedia, Picsum — đúng chức năng lấy ảnh tham chiếu) + fonts/GitHub; không từ khóa ví/seed, không blob base64 che giấu trong scripts. Một điểm minh bạch cần ghi: SKILL.md có khai báo sẵn một **Stop hook** cho Claude Code (chạy `scripts/gate.mjs` của chính skill để chốt kiểm tra) — hook này khai báo công khai trong frontmatter, và bản adopt ở Muse chỉ là nội dung, không kích hoạt hook nào.
- **Cài tại:** `~/workspace/custom-skills/taste-skill/` (40 MB — gồm thư viện + assets của skill)
- **Giúp việc của người dùng:** Các bài make.fun dạng web/game/frontend hết "mùi AI làm sẵn" — yếu tố ăn điểm trực tiếp với giám khảo AI và người dùng thật; quy trình chọn ảnh tham chiếu + tự kiểm tra bằng browser cũng áp được cho trang giới thiệu sản phẩm.

### 2. logo-design — từ kaankiziltug/logo-design-skill
- **Là gì:** Skill thiết kế logo như một identity designer chuyên nghiệp: 5 chế độ (Design/Critique/Redesign/System/Assets), quy trình 7 phase từ discovery brief tới bàn giao, thư viện tra cứu 1.400+ logo SVG thật phân loại theo loại mark/kỹ thuật/hình học/ngành, và bộ script Python thuần (audit SVG, concept sheet, preview sheet kiểm thử 16 px/1 màu/đảo màu, presentation board, export variants + favicon).
- **Bằng chứng an toàn:** Script của skill chỉ gọi các renderer SVG cục bộ (rsvg-convert/Inkscape/Chrome) qua subprocess; không network ra ngoài (ngoài namespace w3.org trong file SVG). Lưu ý: thư mục `tools/traffic/` ở gốc repo có script thu thập traffic của chính maintainer (đọc `GITHUB_TOKEN` của họ, gọi api.github.com) — **không thuộc skill và không được adopt**.
- **Cài tại:** `~/workspace/custom-skills/logo-design/` (14 MB)
- **Giúp việc của người dùng:** Làm logo/nhận diện cho dự án, bài thi, kênh cá nhân (và cả poster/thẻ kết phim Kekius) theo đúng quy trình chuyên nghiệp thay vì vẽ mò; chế độ Critique dùng để soi lại avatar/mascot hiện có.

### 3. unslop — từ heydamir/unslop
- **Là gì:** Skill "giải AI" cho giao diện đã làm xong: nhận diện các dấu hiệu slop kinh điển (gradient tím, phát sáng, chữ gradient, nhãn emoji, badge "New ✨", khoảng cách lệch nhịp…), chốt định hướng bằng 5 dòng (Product/Character/World/Moments/Signature), rồi sửa theo 9 lượt đúng thứ tự — spacing trước, color, copy, type, layout… — kèm checklist chốt và script chụp lại trang để đối chiếu.
- **Bằng chứng an toàn:** Rất nhỏ và sạch: script chỉ định vị Chrome cục bộ (`CHROME_PATH`) và chụp trang; network chỉ localhost; không env nhạy cảm, không hook. License CC-BY-4.0 — dòng credit tác giả (Damir Sokolovsky) được giữ nguyên trong SKILL.md và kèm LICENSE khi copy.
- **Cài tại:** `~/workspace/custom-skills/unslop/` (1,5 MB)
- **Giúp việc của người dùng:** Cặp bài trùng với taste-skill: taste-skill để *dựng mới có gu*, unslop để *cứu các trang/game đã dựng* trước khi nộp bài — đúng tình huống các entry make.fun làm nhanh rồi cần "lên đời" ở vòng cuối.

### 4. pixelfx — từ patch-gg/pixelfx
- **Là gì:** Thư viện 244 hiệu ứng pixel-art viết hoàn toàn bằng code (mỗi hiệu ứng 1 file JS, vẽ vào 2 buffer color + light): lửa, nổ, băng, sét, phép thuật, chém, nhặt đồ, thời tiết, chuyển cảnh… — chơi trực tiếp trong game canvas/WebGL, đổi palette/seed, hoặc xuất sprite sheet (PNG + JSON chuẩn Aseprite) cho Godot/Unity/Phaser. SKILL.md dạy quy trình dùng thư viện và tự chế hiệu ứng mới theo vòng draft → render → nhìn contact sheet → tinh chỉnh.
- **Bằng chứng an toàn:** Không đọc env, không child_process trong code thư viện (các hit "spawn" là API hạt của chính engine); `package.json` chỉ có script render/check/serve — không install hook; chuỗi spritefusion.com trong file là credit nguồn phương pháp. Toàn bộ tools chạy bằng Node thuần, không dependency.
- **Cài tại:** `~/workspace/custom-skills/pixelfx/` (15 MB — SKILL.md + `src/` + `tools/` + `docs/` để skill vận hành được ngay trên bản checkout này)
- **Giúp việc của người dùng:** "Game juice" tức thì cho các bài game make.fun (hiệu ứng nổ/chém/nhặt xu làm game sống hẳn lên mà không tốn thời gian vẽ tay), và xuất sprite sheet cho bất kỳ engine nào.

### 5. teardown — từ elvarofficial/teardown
- **Là gì:** Skill biến một cỗ máy/cơ cấu thật (động cơ V8, càng đáp Cessna, Strandbeest…) thành **mô phỏng 3D tương tác trong 1 file HTML offline**: tháo rời từng bộ phận, cutaway, số liệu trực tiếp chạy cùng mô hình, tour tự động — và ghi lại thành phim 60 fps kèm nhạc nền thủ tục (procedural score) đồng bộ. Mỗi máy mẫu gồm 3 phần shared/film/live dùng chung một mô hình vật lý.
- **Bằng chứng an toàn:** **Không có bất kỳ host mạng ngoài nào trong code**; env chỉ để trỏ đường dẫn công cụ (FFMPEG/PYTHON/CHROMIUM/TEARDOWN_OUT); subprocess chỉ chạy ffmpeg/python cục bộ để render. `package.json` không có install hook (script `setup` chỉ chạy khi gọi tay).
- **Cài tại:** `~/workspace/custom-skills/teardown/` (16 MB, đủ 73 file như bản gốc)
- **Giúp việc của người dùng:** Đây là skill trúng nghề nhất trong cả danh sách: Người dùng lắp máy ép hai trục thật — một bản "tháo rời máy ép" tương tác là nội dung gần như không đối thủ nào bắt chước được, dùng cho bài thi dạng simulator/explainer lẫn video. **Chưa chạy được ngay:** lần dùng đầu cần `npm install` + cài Playwright Chromium — để sau, xin ý kiến người dùng như vụ Remotion runtime.

## Khuyết điểm của bài đăng gốc

1. **Thứ tự trên video không khớp thứ tự trong bài viết** — thẻ polaroid đánh số theo vị trí trên bảng ghim, không theo danh sách 1–12 của bài; ai chỉ xem video sẽ tưởng HyperFrames là mục số 1.
2. **Trộn khái niệm (nhẹ hơn danh sách lần trước):** gọi cả 12 là repo "dạy agent", nhưng chỉ 5 mục đầu thật sự là agent skill; còn lại là thư viện (three.js, remotion), engine (manimgx, raea), một app nguyên khối (open-design) và một tool server (Blender MCP).
3. **Nhiều repo mới vài tuần tuổi** (unslop, pixelfx, teardown đều tạo cuối tháng 10/2026) mà sao đã ở mức nghìn–chục nghìn: sao đang bị hype thổi, phải đọc nội dung thật như đã làm ở trên thay vì tin sao.
4. **Mục 7 (raea) không có license rõ ràng** (GitHub báo NOASSERTION) — dùng thương mại/tái phân phối sẽ rủi ro pháp lý.

## Kết luận

Danh sách này **chất lượng cao hơn hẳn danh sách 20 mục lần trước**: link nào cũng thật, không mục độc hại, và 5 mục đầu là skill thật sự hữu dụng — đã vet sạch và adopt cả 5 (taste-skill, logo-design, unslop, pixelfx, teardown). 7 mục còn lại SKIP vì đã có (HyperFrames, Remotion), là thư viện nền tảng (three.js), quá nặng/sai hướng (manimgx, raea, open-design) hoặc cần cài thêm cả phần mềm lớn (Blender MCP). Điểm sáng bất ngờ: **teardown** — skill mô phỏng tháo máy — khớp đúng chuyên môn cơ khí của người dùng.
