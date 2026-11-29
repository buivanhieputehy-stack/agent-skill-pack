# Triage: Bài X của @HeLi8866 — "20 GitHub projects that turn an AI agent into a motion-design/video studio"

- Ngày kiểm tra: 2026-11-18
- Phương pháp: xác minh danh tính + danh tiếng qua GitHub API; clone read-only (`--depth 1`, riêng hyperframes dùng sparse checkout vì repo ~547 MB) vào `~/workspace/study/repos/x-video-list/`; quét tĩnh toàn bộ (install hooks, shell script, network call, eval/exec, base64/obfuscation, từ khóa ví/seed, đọc env/file nhạy cảm). **Không cài, không chạy bất kỳ code nào.**
- Kết quả tổng: **4 KEEP (đã adopt 9 thư mục skill) · 14 SKIP · 2 REJECT**

## Bảng 20 mục

| # | Mục | Định danh | Sao | Kết luận | Lý do |
|---|-----|-----------|-----|----------|-------|
| 1 | LottieFiles/motion-design-skill | ✔ repo thật, MIT, tạo 2026-03, cập nhật 2026-11-17 | 3,296 | **KEEP — adopt** | Skill markdown thuần về nguyên lý motion design (timing, easing, 12 nguyên lý Disney) của chính LottieFiles |
| 2 | motiondivision/ai-kit | ✔ repo thật, tạo 2026-07, cập nhật 2026-11-04 | 123 | **KEEP — adopt (phần skill)** | Skill "motion" cho thư viện Motion (kế nhiệm Framer Motion) của đội Motion chính chủ; sao còn ít vì mới |
| 3 | remotion-dev/skills | ✔ repo thật, tạo 2026-01, cập nhật 2026-11-16 | 7,453 | **KEEP — adopt** | Bộ Agent Skills chính thức của Remotion — đường ngắn nhất để agent dựng video bằng code |
| 4 | hairline (hairline.lucasmarkes.com/skills) | ✔ website sống (HTTP 200) | — | SKIP | Không phải repo: trang giới thiệu 2 skill vẽ hình minh họa SVG/HTML (hairline-create, hairline-adopt; repo nguồn lucasmarkes/hairline) — vẽ sơ đồ, không phải video |
| 5 | anatomy (skills.wheresryan.sh/anatomy) | ✔ website sống (HTTP 200) | — | SKIP | Không phải repo: skill Claude Code vẽ "cỗ máy" minh họa ý tưởng (sơ đồ), không liên quan video |
| 6 | anatomy-reveal (typingmind.com/skills/annnguy) | ✘ link chết | — | **REJECT** | HTTP 404 — link hỏng, không có gì để học |
| 7 | scenario-labs/blender-agents | ✘ repo không tồn tại | — | **REJECT** | GitHub API trả "Not Found". Org scenario-labs có thật (28 repo) nhưng không có repo tên này; repo Blender thật của họ là `scenario-labs/blender-plugin` (1,045★) — bài đăng ghi sai tên/không kiểm chứng |
| 8 | mrdoob/three.js | ✔ MIT, từ 2010, cập nhật hôm nay | 118,793 | SKIP | Thư viện 3D nền tảng — Amani đã nắm vững, không cần "học" qua danh sách này |
| 9 | Theatre.js | ✔ repo thật là theatre-js/theatre, Apache-2.0, từ 2013 | 13,040 | SKIP | **Link trong bài (theatre-js/theatr) 404 — gõ sai tên.** Repo thật gần như ngừng phát triển (push cuối 2024-08); là editor/library, không phải agent skill |
| 10 | pmndrs/react-postprocessing | ✔ MIT, từ 2020, còn hoạt động | 1,651 | SKIP | Thư viện hậu kỳ cho react-three-fiber — ngách hẹp, chỉ cần khi làm 3D React |
| 11 | Alchemist0823/three.quarks | ✔ MIT, từ 2019, cập nhật hôm nay | 1,226 | SKIP | Engine hạt/VFX cho three.js — thư viện, không phải skill; ghi chú để dùng khi cần hiệu ứng hạt |
| 12 | fand/vfx-js | ✔ MIT, từ 2019, cập nhật hôm nay | 1,195 | SKIP | Thư viện hiệu ứng WebGL — không phải skill |
| 13 | greensock/GSAP | ✔ từ 2012, cập nhật 2026-11 | 30,866 | SKIP | Thư viện animation nền tảng — Amani đã nắm vững (và nó xuất hiện bên trong tài liệu của hyperframes/remotion) |
| 14 | heygen-com/hyperframes | ✔ Apache-2.0, tạo 2026-03, cập nhật hôm nay | 86,176 | **KEEP — adopt (phần skills)** | Framework "viết HTML → render video, built for agents" của HeyGen, kèm 6 skill doctrine về motion/captions/transitions chất lượng rất cao |
| 15 | remotion-dev/remotion | ✔ từ 2020, cập nhật 2026-11-17 | 73,989 | SKIP | Bản thân thư viện — phần đáng adopt là skills ở mục 3. Lưu ý: Remotion dùng license riêng (không phải OSS thuần), có skill remotion-license đi kèm để tra |
| 16 | ManimCommunity/manim | ✔ MIT, từ 2020 | 42,656 | SKIP | Framework animation toán học (Python) — nặng (kéo theo LaTeX), hợp video giải thích công thức hơn là video sôi động/hài hước |
| 17 | facebookresearch/audiocraft | ✔ MIT (Meta), từ 2023 | 23,906 | SKIP | Stack ML nặng để sinh nhạc/audio (MusicGen) — chưa cần; sinh audio bằng dịch vụ ngoài thực tế hơn |
| 18 | librosa/librosa | ✔ ISC, từ 2012 | 9,004 | SKIP | Thư viện phân tích audio — Amani đã biết; chỉ cần khi phân tích beat/nhạc chuyên sâu |
| 19 | m-bain/whisperX | ✔ BSD-2-Clause, từ 2022 | 25,444 | SKIP | ASR căn timestamp từng từ — rất mạnh cho karaoke captions, nhưng là stack ML nặng; ffmpeg-skill đã có đường ASR nhẹ hơn. Ghi chú: ứng viên số 1 nếu sau này cần captions khớp từng từ |
| 20 | FFmpeg/FFmpeg | ✔ từ 2011, cập nhật hôm nay | 67,525 | SKIP | Chính là FFmpeg — máy đã cài 8.1.2 và đã có ffmpeg-skill bọc sẵn 42 công cụ |

## Các skill đã adopt

Clone gốc (read-only) nằm ở `~/workspace/study/repos/x-video-list/`; bản dùng được copy bằng `cp` vào `~/workspace/custom-skills/` (không chạy installer/npm/pip nào).

### 1. motion-design — từ LottieFiles/motion-design-skill
- **Là gì:** Skill tri thức thuần markdown (18 file, 0 dòng code): hệ thống nguyên lý motion design hoàn chỉnh — 3 trụ cột (ý đồ cảm xúc / câu chuyện hình ảnh / kỹ thuật), 4 nguyên mẫu tính cách chuyển động (Playful, Premium, Corporate, Energetic), bảng thời lượng theo loại phần tử, bảng easing theo "chất liệu", bản đồ cảm xúc → chuyển động, quy tắc 1/3, choreography/stagger, checklist chất lượng và bảng tra cứu sửa lỗi ("looks robotic", "feels cheap"...).
- **Bằng chứng an toàn:** repo chỉ gồm file .md + LICENSE; không code, không script, không hook — không có bề mặt tấn công. Một lưu ý nhỏ: tài liệu có gợi ý "Creator MCP" của LottieFiles khi user đòi xuất file — chỉ là gợi ý trong văn bản, không phải code tự chạy.
- **Cài tại:** `~/workspace/custom-skills/motion-design/`
- **Giúp dự án video AI sắp tới:** Đây là "gu thẩm mỹ" còn thiếu: video sôi động/hài hước cần đúng archetype **Playful** (150–300 ms, ease-out-back, overshoot 10–20%) và bản đồ cảm xúc → chuyển động (Joy/Surprise/Playfulness). Áp dụng được cho mọi pipeline (Remotion, Hyperframes, HTML) vì nó là nguyên lý, không phụ thuộc công cụ.

### 2. motion — từ motiondivision/ai-kit
- **Là gì:** Skill cho thư viện Motion (bản kế nhiệm Framer Motion) + CSS animation: best practices theo nền tảng (vanilla JS, React, Vue, Base UI, Radix), sinh CSS spring/bounce bằng `linear()`, tra cứu tài liệu/ví dụ, và quy trình audit hiệu năng animation (Performance Doctor).
- **Bằng chứng an toàn:** Quét toàn repo: không install hook (chỉ có `prepublishOnly` chạy khi maintainer publish npm), không shell script, không eval/exec trong phần skill; `execSync` chỉ xuất hiện ở `scripts/release.mjs` — script phát hành của maintainer, **không** adopt. File `install.ts` có ghi URL MCP chính thức `https://mcp.motion.dev` (cấu hình cho plugin Cursor) — phần adopt chỉ là thư mục markdown của skill, không kèm installer. Repo không khai license (ghi nhận; nội dung là tài liệu hướng dẫn sử dụng thư viện của chính họ).
- **Cài tại:** `~/workspace/custom-skills/motion/` (chỉ thư mục `plugins/motion/skills/motion/`, 12 file)
- **Giúp dự án:** Khi dựng video bằng HTML/React (đường Remotion/Hyperframes), animation chạy bằng chính Motion/GSAP/CSS — skill này cho công thức spring/bounce và chuẩn hiệu năng để chuyển động mượt, không giật.

### 3. remotion-best-practices — từ remotion-dev/skills
- **Là gì:** Skill router chính thức của Remotion (v4.0.544) + 12 sub-skill: create (tạo video/project), markup, captions (hiển thị, import SRT, transcribe), maps (bản đồ/tuyến đường bay 3D), multimedia (trim/crop/metadata trong browser), interactivity, render, studio, saas, docs, upgrade, license.
- **Bằng chứng an toàn:** `package.json` chỉ có script `dev`; các script `.ts` ở gốc repo là công cụ đồng bộ tài liệu của maintainer (chỉ đọc env `SKILLS_REPO_ROOT`/`SKILLS_ROOT` của chính nó); không hook cài đặt, không network call lạ, không từ khóa ví/seed, không đọc file nhạy cảm. Phần adopt là thư mục skill (markdown + vài component .tsx mẫu).
- **Cài tại:** `~/workspace/custom-skills/remotion-best-practices/` (131 file)
- **Giúp dự án:** Đây là "xưởng sản xuất": khi dự án video AI bắt đầu, Amani có thể dựng video lập trình bằng Remotion (React → MP4) theo đúng chuẩn chính chủ — đặc biệt mạnh cho video có chữ động (kinetic typography), captions, ghép cảnh hàng loạt từ dữ liệu. **Điều kiện để chạy thật:** cần cài Remotion (npm) khi bắt đầu dự án — việc cài đặt sẽ xin ý kiến người dùng lúc đó.

### 4. Bộ 6 skill Hyperframes — từ heygen-com/hyperframes
- **Là gì:** 6 skill "doctrine" nội bộ của đội HeyGen cho pipeline HTML → video:
  - `hyperframes-motion-doctrine` — luật chuyển động tổng thể: cả video phải như MỘT cú máy liên tục (vector ra quyết định vector vào), cấm chuyển động "thở" vô nghĩa, tĩnh trước cao trào.
  - `hyperframes-cut-the-curve` — catalog kỹ thuật nối cảnh: zoom-through, waterfall cut, rack-focus blur-cut, waterfall entry cho title card, nudge curve...
  - `hyperframes-seam-craft` — kỹ thuật render ở mối nối cảnh (chống vệt trắng khi cắt cảnh trên nền tối...).
  - `hyperframes-captions-overlay` — học thuyết captions: captions là lớp phủ trên phim, không chừa "vùng cấm" ở đáy khung.
  - `hyperframes-changelog-video` — quy trình trọn gói biến changelog .md thành video thương hiệu ~45–60 s (kèm fonts, nhạc nền, script căn captions).
  - `hyperframes-oversized-cursor` — kỹ thuật con trỏ macOS phóng đại để dẫn mắt người xem trong video giới thiệu sản phẩm.
- **Bằng chứng an toàn:** Chỉ sparse-checkout phần `.agents/skills` + file gốc để kiểm tra. `package.json` gốc chỉ có script build/dev bằng bun, không install hook; `.env.example` ghi rõ "không cần biến môi trường", GEMINI_API_KEY chỉ là placeholder tùy chọn. Ba script .mjs đi kèm skill (align-captions, seam-gate, seam-stamp) đã đọc kỹ: seam-gate chỉ fetch `http://localhost:<port>` tới studio server chạy local và spawn tiến trình local đó — không gửi dữ liệu ra ngoài; không eval, không base64 che giấu, không đọc env ngoài cấu hình của chính nó.
- **Cài tại:** `~/workspace/custom-skills/hyperframes-{captions-overlay, changelog-video, cut-the-curve, motion-doctrine, oversized-cursor, seam-craft}/`
- **Giúp dự án:** Đây là bí quyết "làm video trông đắt tiền" của một đội chuyên nghiệp: nối cảnh liền mạch, captions đúng cách, title card có nhịp. Áp dụng được cả khi render bằng Hyperframes lẫn khi mượn kỹ thuật cho Remotion/thuê ngoài. **Chưa cài:** bản thân engine Hyperframes (cần bun/npm install) — chỉ adopt khi dự án thật bắt đầu và người dùng duyệt.

## Khuyết điểm của bài đăng gốc

1. **Mục 6 link chết** (404) — đăng mà không kiểm tra.
2. **Mục 7 ghi tên repo không tồn tại** (`scenario-labs/blender-agents`); repo Blender thật của org đó tên khác hẳn (`blender-plugin`).
3. **Mục 9 link gõ sai** (`theatre-js/theatr` → 404; repo thật là `theatre-js/theatre`).
4. **Ảnh thumbnail liệt kê công cụ khác với nội dung bài** — hai danh sách không khớp nhau.
5. **Trộn lẫn khái niệm:** gọi là "20 GitHub projects" nhưng mục 4–5 là website (không phải repo), và phần lớn danh sách (three.js, GSAP, FFmpeg, manim, librosa...) là thư viện thông thường chứ không phải skill cho agent — chỉ ~5/20 mục thật sự là "agent skill" (1, 2, 3, 14 và hai website 4–5).

## Kết luận

Danh sách **đáng đọc nhưng phải lọc mạnh**: lõi giá trị thật nằm ở 4 repo skill (đã vet + adopt xong). Phần còn lại là thư viện nền tảng Amani đã nắm hoặc stack ML nặng chưa cần. Không có mục nào độc hại; 2 mục REJECT đều vì link/tên sai, không phải malware.
