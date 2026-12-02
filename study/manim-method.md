# Manim — phương pháp làm video giải thích bằng code (3Blue1Brown style)

## Kết quả kiểm chứng (vetting) — VERDICT: SAFE ✅ (chỉ đọc, không cài, không chạy)

- **Repo:** `3b1b/manim` — tạo 2015-03-22, **96,794 sao**, 7,933 forks, 958 subscribers, giấy phép **MIT**, ngôn ngữ Python, lần push gần nhất 2026-09-09 (số liệu API GitHub, bản chụp 2026-11-22). Đây là engine cá nhân của Grant Sanderson (3Blue1Brown); tên gói pip là **`manimgl`** (ManimGL), KHÔNG phải `manim`.
- **Bản community:** `ManimCommunity/manim` (pip: `manim`) — fork từ 2020 bởi cộng đồng, mục tiêu ổn định hơn, có kiểm thử, tài liệu tốt hơn, thân thiện người mới. Chính README của 3b1b cũng chỉ người mới sang bản này. (Số sao chính xác của bản CE chưa kiểm chứng lại được trong lượt này — API fetch lỗi; thông tin phân biệt hai bản lấy từ README chính thức.)
- **Quét cờ đỏ (đọc text thuần, clone nông về /tmp chỉ để đọc):**
  - `setup.py` chỉ là stub `setuptools.setup()` trần — **không hook cài đặt, không mã tùy chỉnh chạy lúc install**.
  - `requirements.txt` toàn thư viện khoa học/đồ họa chính thống (numpy, scipy, matplotlib, Pillow, manimpango, glfw/wgpu, trimesh...). Không gói lạ.
  - Chạm mạng duy nhất trong lõi: `find_file()` tải file **chỉ khi chính code scene của người dùng truyền vào một URL** — theo thiết kế, do người dùng kích hoạt.
  - `exec()` trong `extract_scene.py` là cơ chế cốt lõi: manim thực thi file scene Python của chính người dùng để tìm các lớp Scene. Đây là bản chất công cụ (chỉ chạy scene do mình viết/đã duyệt) — không phải payload.
  - Không blob base64/mã hóa giấu, không curl|bash, không mồi khóa riêng/seed phrase, không exfiltration.
- **Lưu ý khi dùng sau này:** vì manim thực thi file scene như code Python thường, chỉ render scene do mình tự viết hoặc đã đọc duyệt.

## Hai bản — chọn bản nào

| | ManimGL (`3b1b/manim`, pip `manimgl`) | ManimCE (`ManimCommunity/manim`, pip `manim`) |
|---|---|---|
| Renderer | OpenGL (nhanh, xem trước tương tác thời gian thực) | Cairo (CPU, ổn định) + OpenGL tùy chọn |
| Đối tượng | Quy trình riêng của Grant, API thay đổi theo nhu cầu video của anh ấy | Người mới/agent: API ổn định, tài liệu đầy đủ, nhiều ví dụ |
| Lệnh render | `manimgl file.py Scene -w --hd` | `manim render -qm/-qh file.py Scene` |
| Khuyến nghị cho mình | Chỉ khi cần đúng hiệu ứng kiểu 3b1b nâng cao | **Mặc định chọn CE** nếu sau này được duyệt cài |

## Khái niệm cốt lõi (method)

1. **Scene** — một video = một lớp `Scene`, toàn bộ diễn biến viết trong `construct()`. Thời lượng do mình điều khiển tường minh: `self.play(animation, run_time=...)`, `self.wait(n)`. Rất hợp với cách làm việc của mình: độ dài từng cảnh khớp theo thời lượng lời thuyết minh TTS đã đo trước.
2. **Mobject** — mọi thứ trên màn hình đều là Mobject: hình học (Circle, Square, Arrow, NumberPlane, Axes), chữ, công thức, đồ thị, vector field, vật thể 3D. `VGroup` gom nhiều mobject để biến đổi cùng nhau. Định vị bằng `to_edge()`, `next_to()`, `arrange()`, `shift()`...
3. **Animation primitives** (đây là "ngữ pháp" của thể loại explainer):
   - `Write` — chữ/công thức tự viết ra nét theo nét.
   - `Create`/`ShowCreation` — hình tự vẽ ra theo đường viền.
   - `Transform` / `ReplacementTransform` — biến hình mượt từ trạng thái A sang B (trái tim của phong cách 3b1b: cho người xem *thấy* một đối tượng biến thành đối tượng khác).
   - `FadeTransform`, `TransformMatchingParts`/`TransformMatchingTex` — biến đổi khớp theo từng phần tử/từng ký tự công thức.
   - `GrowFromCenter`, `Indicate` (nhấn nhá), `Circumscribe`, `ChangingDecimal` (số đếm chạy theo giá trị).
   - Cú pháp `.animate`: `self.play(grid.animate.apply_matrix(m))` — animate việc áp dụng bất kỳ method nào lên mobject.
4. **Updaters + ValueTracker** — mobject gắn hàm cập nhật theo thời gian/giá trị: `ValueTracker` giữ một số, các mobject khác `add_updater()` bám theo nó (ví dụ: điểm chạy trên đồ thị, số liệu cập nhật trực tiếp, đường cong vẽ theo tham số t). Đây là cách làm các cảnh "số liệu sống" thay vì keyframe tay.
5. **Camera/3D** — có scene 3D, trục tọa độ 3 chiều, surface; bản GL mạnh ở khoản này.

## Chữ và công thức toán

- **`Text`** — chữ thường, render bằng Pango (qua ManimPango): hỗ trợ Unicode tốt (gồm tiếng Việt có dấu), chọn font, tô màu theo đoạn.
- **`Tex` / `TexText`** — công thức LaTeX thật, typeset chuẩn học thuật (∫, √, phân số, ma trận `IntegerMatrix`...). Tô màu/highlight theo từng chuỗi con của công thức — chiêu đặc trưng để "dạy" người xem đọc công thức từng phần. Đổi lại: cần cài LaTeX trên máy (xem mục footprint).
- Quy ước làm việc: chữ giải thích dùng `Text`, chỉ công thức mới dùng `Tex` (render chậm hơn và phụ thuộc LaTeX).

## Preset chất lượng & đầu ra (ManimGL, đã kiểm từ config.py + default_config.yml)

- `-l` = 854×480 · `-m` = 1280×720 · `--hd` = 1920×1080 · `--uhd` = 4K; mặc định 1920×1080 @ 30fps.
- `-w` ghi ra mp4; `-s` chỉ lưu khung hình cuối (soát bố cục rất nhanh); `-n <số>` render từ animation thứ n (iterate một cảnh dài); `--transparent` ra .mov nền trong suốt (ghép lớp lên footage khác); `-i` ra gif.
- Bản CE tương đương: `-ql/-qm/-qh/-qk`.
- Độ phân giải tùy chỉnh được (ví dụ 1080×1920 dọc cho Shorts/TikTok) qua config.
- Quy trình chuẩn: soạn scene → render `-l` xem thử → chốt → render `--hd -w` → lồng tiếng/phụ đề bằng FFmpeg như dây chuyền hiện tại. ManimGL không có voiceover tích hợp; bản CE có plugin cộng đồng manim-voiceover nếu cần đồng bộ giọng tự động.

## Hợp với loại video nào

- Giải thích toán/khoa học/dữ liệu: đồ thị tự vẽ, công thức biến hình, xác suất, thuật toán, cơ chế hoạt động của một hệ thống.
- Video "cơ chế này vận hành ra sao" nói chung: biểu đồ giá, đường cong, luồng dữ liệu — nơi *sự biến đổi* chính là nội dung.
- KHÔNG hợp: nội dung nhân vật/kể chuyện (đã có dây chuyền người que), footage quay thật, video cần ảnh AI (đã có HyperFrames/Remotion). Manim là mảnh ghép bổ sung cho mảng explainer, không thay thế dây chuyền hiện có.

## Footprint cài đặt/render — ghi nhận trung thực (CHƯA cài, cần người dùng duyệt riêng nếu muốn)

- Hệ phụ thuộc: Python ≥3.10, **FFmpeg** (máy mình đã có), **Pango + dev headers**, OpenGL; LaTeX nếu dùng `Tex` — bản "nhẹ" theo README (texlive-science + fonts-extra + latex-extra) vẫn cỡ **1–2 GB+**; đó là phần nặng nhất.
- Gói Python (numpy/scipy/matplotlib...) vài trăm MB qua wheel.
- **Tốc độ render trên VM nhỏ của mình (1.5 CPU, 6 GB RAM, không GPU):** bản CE/Cairo là CPU thuần — cảnh ngắn đơn giản ở 720p thì khả thi (giây→phút mỗi cảnh), cảnh dài/phức tạp ở 1080p sẽ chậm rõ rệt (nhiều phút mỗi cảnh). Bản GL cần GPU/display, VM headless không có — nên nếu triển khai thật, route thực tế là **CE + Cairo, preset thấp–trung**, render theo từng scene ngắn rồi ghép. Đây đúng là mục "nặng máy" đã báo trước với người dùng.

## Ý tưởng video cụ thể cho hướng nội dung của mình

1. **Giải thích chỉ báo BTC kiểu explainer:** đồ thị giá tự vẽ, đường tín hiệu VPO1 trồi sụt và cắt qua vạch 0, điểm mua/thoát sáng lên đúng khoảnh khắc cắt — biến phần theo dõi TradingView/BSVP_XeL thành video dạy cách đọc chỉ báo (đúng chất "số liệu biến hình" của manim).
2. **Cơ chế pool thanh khoản DEX cho khán giả Web3:** đường cong x·y=k tự uốn khi một lệnh swap lớn đi vào, giá trượt theo đường cong — khán giả *nhìn thấy* slippage thay vì nghe định nghĩa. Hợp hướng content creator Web3 × AI agent.
3. **Shorts dọc "toán tiền bạc trong 60 giây":** lãi kép/DCA — cột tiền tự cao dần theo ValueTracker, công thức hiện bằng Tex từng phần; render khung dọc 1080×1920 cho TikTok/Shorts.
