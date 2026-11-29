# Nghiên cứu Jellyfish (Forget-C/Jellyfish) — học cho phim ngắn Kekius

- **Repo:** https://github.com/Forget-C/Jellyfish
- **Ngày học:** 2026-11-20 · **Cách học:** chỉ đọc mã và tài liệu (clone read-only vào `~/workspace/study/repos/Jellyfish`), **không cài đặt, không chạy bất kỳ đoạn mã nào**.
- **Hai dự án anh em trong cùng bài X** (Pixelle-Video, waoowaoo): Người dùng đã cho để sau — không học trong đợt này.

---

## 1. Kết luận an toàn: ✅ SẠCH — đạt chuẩn để đọc và học phương pháp

### Uy tín dự án
| Hạng mục | Kết quả |
|---|---|
| Sao / fork | 7.236 sao · 1.250 fork |
| Giấy phép | Apache-2.0 |
| Tuổi dự án | Tạo 2026-03-06; có commit đều tới 2026-04, lần đẩy mã gần nhất 2026-07-30 |
| Người đóng góp | 2 tài khoản (Forget-C + 1 tài khoản chính đã ẩn danh) |
| Công nghệ | Backend Python/FastAPI + frontend React — đúng như mô tả |
| Trạng thái | Không bị lưu trữ (archived), có trang tài liệu riêng |

### Quét tĩnh tìm mã độc / lừa đảo — không phát hiện
- **Không có** `eval`/`exec`, không `pickle`/`marshal` nạp dữ liệu lạ, không khối mã hóa base64 dài bất thường, không `subprocess`/`os.system` trong backend.
- **Không có** bất kỳ thứ gì liên quan ví tiền mã hóa: không seed phrase, không private key, không wallet/metamask/web3 — quét toàn repo bằng từ khóa cho kết quả trống.
- **Không có** telemetry/analytics lén gửi dữ liệu ra ngoài.
- Các máy chủ mà mã nguồn liên lạc chỉ gồm đúng các hãng AI phục vụ chức năng chính: `api.openai.com` (OpenAI), `ark.cn-beijing.volces.com` (Volcengine Ark), `dashscope.aliyuncs.com` (Alibaba DashScope) — cộng localhost. Không có máy chủ lạ.
- Hai file shell duy nhất đều lành: một file tạo cấu hình cho frontend khi chạy Docker (chỉ ghi địa chỉ backend vào file JS), một git hook kiểm tra định dạng câu commit.
- Script trong `package.json` toàn lệnh chuẩn (vite, tsc, hugo); lệnh `curl` duy nhất là tải file OpenAPI từ **chính localhost của người dùng**. Cấu hình build Python dùng hatchling chuẩn, không hook cài đặt tùy biến. Workflow CI chuẩn, không tải-chạy mã lạ.
- Điểm duy nhất cần ghi chú: README của backend hướng dẫn cài công cụ `uv` bằng lệnh `curl | sh` trỏ tới `astral.sh` — đây là trang chính thức của uv (công cụ phổ biến của Astral), là bước người dùng tự chạy tay khi cài đặt, **không phải** mã tự thực thi lén. Đợt này ta không cài gì nên không liên quan.

### Lưu ý trung thực
Repo còn trẻ và chỉ có 2 người đóng góp, số sao cao so với tuổi đời — vì vậy kết luận "sạch" ở đây nghĩa là **an toàn để đọc và học cách làm**, không phải lời khuyên cài về dùng. Người dùng cũng đã quyết định chưa cài.

---

## 2. Jellyfish là gì

Một "xưởng sản xuất" trọn gói cho phim ngắn AI: đưa kịch bản vào → hệ thống bóc tách thành từng cảnh quay → quản lý tập trung nhân vật/bối cảnh/đạo cụ/trang phục để **giữ nhất quán** → chuẩn bị từng cảnh → sinh video → xuất bản. Điểm họ tự nhấn mạnh nhất: *"Coi nhất quán là bài toán hạng nhất"* — đúng khâu khó nhất của phim Kekius.

### Dây chuyền 6 công đoạn (và sản phẩm của từng công đoạn)
1. **Nhập kịch bản** theo chương (chapter): bản gốc → bản rút gọn. *Sản phẩm: văn bản kịch bản đã sẵn sàng để bóc tách.*
2. **AI bóc tách**: chia kịch bản thành các cảnh (shot); trích xuất danh sách "ứng viên" gồm nhân vật, bối cảnh, đạo cụ, trang phục, lời thoại; chạy kiểm tra nhất quán kịch bản; phân tích chân dung nhân vật. *Sản phẩm: danh sách cảnh + các ứng viên chờ duyệt.*
3. **Chuẩn bị cảnh (người duyệt)**: từng ứng viên phải được xử lý dứt điểm — liên kết vào tài sản có sẵn / chấp nhận / bỏ qua; chỉnh thông số máy quay, thời lượng, nhịp hành động. Đủ điều kiện thì cảnh chuyển trạng thái `ready`. *Sản phẩm: cảnh đã "chốt hồ sơ".*
4. **Sinh khung hình**: mỗi cảnh có 3 prompt riêng cho 3 loại khung — khung đầu, khung then chốt, khung cuối — rồi sinh ảnh khung, dùng ảnh tham chiếu của các tài sản theo thứ tự cố định. *Sản phẩm: ảnh khung đầu/then chốt/cuối.*
5. **Sinh video**: qua cổng kiểm tra sẵn sàng 7 điểm (xem mục 3.5) thì mới sinh; prompt video = prompt nền + tối đa 3 chỉ dẫn đạo diễn về tính liên tục. *Sản phẩm: file video gắn ngược vào đúng cảnh.*
6. **Trung tâm tác vụ + xuất bản**: mọi job chữ/ảnh/video chạy bất đồng bộ, theo dõi được trạng thái, hủy được, bấm quay lại đúng dự án/cảnh. *Sản phẩm: phim hoàn chỉnh + lịch sử tác vụ.*

---

## 3. Cách họ giữ nhân vật nhất quán — 5 lớp chồng nhau

### 3.1. Tài sản dùng chung, mỗi cảnh chỉ "liên kết" chứ không mô tả lại
Nhân vật được định nghĩa **một lần duy nhất** theo công thức: **Nhân vật = Khuôn mặt (Actor) + Trang phục (Costume) + Đạo cụ (Props)**. Bối cảnh, đạo cụ, trang phục cũng là tài sản riêng có tên duy nhất trong hệ thống. Khi làm một cảnh, người ta chỉ *gắn liên kết* tới các tài sản đó — không ai viết lại mô tả nhân vật từ đầu.
Quy tắc cứng đi kèm: **tên của thực thể đã xác nhận phải xuất hiện nguyên văn trong mọi prompt** — cấm viết lại, cấm dịch, cấm thay từ đồng nghĩa. Đây chính là phiên bản "hệ thống hóa" của đoạn mô tả chuẩn dán nguyên văn mà người dùng đang dùng.

### 3.2. Bộ ảnh tham chiếu nhiều góc cho từng tài sản
Mỗi tài sản (nhân vật, khuôn mặt, bối cảnh, đạo cụ, trang phục) có một bộ ảnh theo **góc nhìn**: trước (FRONT), trái, phải, sau, góc 3/4, từ trên xuống, cận chi tiết (DETAIL) — nhân với **mức độ chi tiết** tăng dần (LOW → ULTRA). Mỗi nhân vật có **đúng một ảnh chính (primary)**. Tài sản còn có trường "số góc dự định sinh" để lên kế hoạch bổ sung ảnh dần. Nhờ vậy, khi cảnh cần góc nào, hệ thống lấy đúng ảnh góc đó làm tham chiếu thay vì ép một ảnh duy nhất cho mọi tình huống.

### 3.3. Khóa phong cách ở cấp dự án
Mỗi dự án có: thể loại (`style`), phong cách hình ảnh (`visual_style`), cờ "thống nhất phong cách" (`unify_style`, mặc định bật) và **một seed ngẫu nhiên chung cho cả dự án**. Mọi prompt sinh ra đều bắt buộc kế thừa các khóa này; khi thông tin của một cảnh còn thiếu, hệ thống phải *hội tụ về phong cách chung của dự án* chứ không được tự do phát tán sang phong cách khác. Chuỗi khóa chạy xuyên suốt: phong cách dự án → prompt nền → prompt cuối → ảnh/video.

### 3.4. Mô tả nhân vật được "chuẩn hóa" trước khi dùng
Có một agent chuyên trách *phân tích chân dung*: nhận mô tả nhân vật thô, nó kiểm tra xem đã đủ **7 chiều** chưa — tuổi, giới tính,傾向 tính cách, ngoại hình (mặt, dáng, da, tóc), trang phục, khí chất, dấu hiệu nhận biết đặc trưng. Thiếu chiều nào nó liệt kê thành "vấn đề", đồng thời viết lại thành **một đoạn mô tả hoàn chỉnh, khẳng định, giàu hình ảnh** để dùng thẳng cho sinh ảnh. Đặc biệt: đoạn mô tả chuẩn **bị cấm tuyệt đối các từ mơ hồ** kiểu "không rõ", "chưa được nói rõ", "có lẽ", "đại khái"... — hệ thống còn có đoạn mã tự động cắt bỏ câu nào lỡ chứa các từ này. Lý do: từ mơ hồ làm mô hình sinh ảnh "hiểu mỗi lần một kiểu", gây lệch nhân vật.

### 3.5. Kiểm tra nhất quán ở cả hai đầu + cổng sẵn sàng 7 điểm
- **Đầu vào (kịch bản):** một agent "kiểm tra viên nhất quán" đọc toàn bộ kịch bản chỉ để tìm lỗi *cùng một nhân vật bị gán nhầm thân phận/hành động giữa các đoạn*, đại từ chỉ người bị lẫn, hành động bị gán sai chủ thể — trả về danh sách lỗi kèm đoạn bị ảnh hưởng và gợi ý sửa, trước khi tốn công sinh hình.
- **Đầu ra (trước khi sinh video):** cổng "sẵn sàng" gồm 7 điều kiện phải đạt **đồng thời**: (1) mọi ứng viên trích xuất đã được duyệt hết, không còn mục chờ; (2) thời lượng cảnh đã chốt > 0; (3) prompt video dựng thử phải ra nội dung thật (không rỗng); (4) đủ ảnh khung theo chế độ tham chiếu đã chọn (đầu / cuối / then chốt...); (5) đã cấu hình mô hình video; (6) nhà cung cấp có API key; (7) không có job video nào của cảnh đang chạy dở. Thiếu một điều kiện là không sinh.
- **Cổng chất lượng cho chính prompt:** nếu prompt sinh ra bị thiếu tên nhân vật chính (hoặc lẫn ký hiệu nội bộ), hệ thống tự động sinh lại một lần kèm yêu cầu sửa, rồi mới chốt.

---

## 4. Cách họ làm phân cảnh (storyboard)

Mỗi cảnh là một "hồ sơ" có cấu trúc cố định, không phải một đoạn văn tự do:

- **Ngôn ngữ máy quay dùng từ vựng mã hóa cố định:** cỡ cảnh ECU/CU/MCU/MS/MLS/LS/ELS; góc máy ngang tầm mắt / từ trên cao / từ dưới thấp / chim bay / nghiêng kiểu Hà Lan / qua vai; chuyển động máy: đứng yên, lia ngang, lia dọc, tiến, lùi, bám theo, cần cẩu, cầm tay, zoom...
- **Thời lượng của cảnh chỉ có một nguồn duy nhất** (một trường dữ liệu), tránh mỗi nơi ghi một kiểu.
- **Nhịp hành động (`action_beats`)**: danh sách các nhịp theo thứ tự thời gian trong cảnh — đây là "xương sống" để sinh cả khung hình lẫn video.
- **Ba loại khung, ba vai trò khác nhau**, ăn khớp với 3 pha của nhịp hành động:
  - *Khung đầu* ← pha **kích hoạt**: dựng không gian, vị trí ban đầu; cố ý chọn khoảnh khắc "vừa bắt đầu / chưa hoàn thành / bị ngắt" — không vẽ trạng thái đã xong.
  - *Khung then chốt* ← pha **đỉnh**: khoảnh khắc hành động đạt đỉnh, cảm xúc bùng nổ, mật độ thông tin cao nhất.
  - *Khung cuối* ← pha **kết**: trạng thái lắng xuống mà cảnh tiếp theo có thể bắt nối tự nhiên.
- **Thứ tự mô tả cố định trong mọi prompt** (chống "trôi" prompt giữa các cảnh): 1) ngôn ngữ máy quay → 2) môi trường bối cảnh → 3) chủ thể chính → 4) hành động & trạng thái → 5) không khí & cảm xúc → 6) chốt phong cách.
- **Tính liên tục giữa các cảnh được viết thẳng vào prompt:** mỗi cảnh mang theo "cảnh trước kết thúc ở trạng thái nào" và "cảnh sau cần bắt đầu ra sao"; giữ ổn định trục màn hình (nhân vật đang ở phía trái/phải, mặt hướng nào thì các cảnh liên tiếp trong cùng bối cảnh phải giữ nguyên, tránh "nhảy trục" gây rối mắt); giữ liên tục ánh mắt trong cảnh đối thoại. Chỉ dẫn đạo diễn được nén lại còn **tối đa 3 điều quan trọng nhất** trong prompt cuối để tránh prompt phình to.
- **"Xem trước = bản nộp":** hệ thống tách 4 lớp — bản nháp gốc (sự thật để sửa) → ngữ cảnh lần sinh → bản xem trước dựng từ đúng hai thứ đó → gói nộp cho mô hình. Xem trước và bản nộp dùng chung một nguồn, nên không xảy ra chuyện "bản xem thì đẹp, bản nộp thì khác".

---

## 5. Áp dụng cho phim Kekius — kỹ thuật nào dùng được ngay

Quy trình hiện tại của người dùng: khóa nhân vật bằng ảnh neo + đoạn mô tả chuẩn nguyên văn → tạo từng cảnh bằng cách resume từ snapshot ảnh neo → đối chiếu 3 khung hình → ghép bằng FFmpeg. Các mục dưới đây gắn trực tiếp vào quy trình đó, **không cần cài Jellyfish, không cần API trả phí**.

| # | Kỹ thuật của Jellyfish | Cách áp dụng vào quy trình hiện tại của mình |
|---|---|---|
| 1 | Hồ sơ cảnh có cấu trúc + từ vựng máy quay mã hóa | Lập **bảng phân cảnh chuẩn** cho cả 5 cảnh (đã tạo trong file phương pháp sản xuất): mỗi cảnh ghi rõ cỡ cảnh, góc máy, chuyển động, thời lượng, tài sản xuất hiện. Viết prompt từ bảng này thay vì nghĩ tự do từng cảnh. |
| 2 | Nhịp hành động 3 pha (kích hoạt → đỉnh → kết) | Trước khi tạo mỗi cảnh 10 giây, viết sẵn 3 nhịp: mở đầu ở trạng thái *chưa hoàn thành*, đỉnh ở giữa, kết ở trạng thái *treo* để cảnh sau nối vào. Ví dụ cảnh 2: tay vừa khựng bên ly trà khi UFO ló (kích hoạt) → giật mình đổ trà (đỉnh) → bật dậy ngước nhìn (kết treo). |
| 3 | Bộ ảnh tham chiếu nhiều góc, 1 ảnh chính | Mở rộng bộ nhân vật Kekius khi cần: thêm **ảnh góc 3/4** và **ảnh cận chi tiết** (đại bàng ở ngực, chuôi kiếm ngọc đỏ) vào character pack. Ảnh kiếm riêng mà người dùng đã chốt chính là "đạo cụ" theo đúng mô hình của họ — giữ nguyên cách tách này. |
| 4 | Nhân vật = mặt + trang phục + đạo cụ; tên/mô tả giữ nguyên văn | Khi viết prompt cảnh, liệt kê tài sản xuất hiện (Kekius / kiếm vàng / sàn tàu vũ trụ) và dùng **nguyên văn** mô tả của từng tài sản — mở rộng nguyên tắc "đoạn mô tả chuẩn" từ nhân vật sang cả kiếm và bối cảnh, không diễn đạt lại bằng từ khác. |
| 5 | Cổng sẵn sàng trước khi sinh (bản rút gọn 5 điểm) | Chỉ bấm tạo cảnh khi đủ: (1) đoạn mô tả chuẩn đã dán nguyên văn; (2) resume từ snapshot ảnh neo, không phải khung hình video trước; (3) đã ghi 3 nhịp + trạng thái kết của cảnh; (4) thời lượng + tỉ lệ khung hình đã chốt; (5) đọc lại prompt — không rỗng, có đủ tên/mô tả Kekius. (Chi tiết trong file phương pháp.) |
| 6 | Liên tục trục màn hình + trạng thái nối giữa cảnh | Thêm 2 mục vào bước đối chiếu khung hình hiện có: **trục trái–phải** (Kekius/quân đoàn không bị lật phía so với cảnh trước) và **trạng thái nối** (khung cuối cảnh trước khớp điểm bắt đầu cảnh này). Ghi kết quả đối chiếu vào dàn ý cùng file + snapshot như đang làm. |
| 7 | Kiểm tra kịch bản tìm lẫn lộn chủ thể (agent kiểm tra viên) | Trước khi làm các cảnh còn lại, rà soát dàn ý 5 cảnh một lượt chỉ để tìm lẫn chủ thể. Việc cụ thể: trò "chảo đỡ laser" ở cảnh 3 và "được phong anh hùng" ở cảnh 5 phải là **cùng một chú ếch lính** — ghi rõ danh tính này vào dàn ý để khi tạo cảnh 5 không bị lẫn sang chú khác. |
| 8 | Chuẩn hóa mô tả: đủ chiều + cấm từ mơ hồ | Rà lại đoạn mô tả chuẩn của Kekius theo checklist 7 chiều của họ (ngoại hình, trang phục, dấu hiệu nhận biết...). Bản hiện tại đã khá đủ và toàn câu khẳng định — giữ nguyên; chỉ áp dụng checklist này khi viết mô tả cho nhân vật phụ mới (chú ếch cầm chảo, người ngoài hành tinh). |
| 9 | "Xem trước = bản nộp" | Soạn prompt đầy đủ của cảnh vào file phương pháp/bảng phân cảnh và chốt trên giấy trước; khi tạo thì dùng đúng bản đã chốt, không sửa miệng lúc tạo. |
| 10 | Khóa phong cách cấp dự án (`unify_style` + seed chung) | Ghi một dòng "khóa phong cách dự án" ở đầu file phương pháp (Pepe 2D phẳng, 720p, cùng tỉ lệ khung hình) — mọi cảnh kế thừa dòng này, tương đương cờ thống nhất phong cách của họ. Phần seed: công cụ tạo video hiện tại không cho khóa seed, nên thay bằng kỷ luật resume từ cùng snapshot neo (đang làm). |

### Ba kỹ thuật giá trị nhất (tóm tắt)
1. **Nhịp hành động 3 pha cho từng cảnh** — biến mỗi clip 10 giây từ "một cảnh tĩnh có chuyển động" thành một nhịp truyện có mở–đỉnh–kết treo, giúp 5 cảnh nối nhau thành phim thay vì 5 clip rời.
2. **Cổng kiểm tra 2 đầu** — rà lẫn chủ thể ở kịch bản *trước khi* tạo, và checklist sẵn sàng *trước khi* bấm tạo: rẻ hơn nhiều so với tạo xong mới phát hiện lệch.
3. **Mở rộng ảnh neo theo góc + tách tài sản nguyên văn** — nâng cấp trực tiếp file khóa nhân vật hiện có mà không đổi quy trình.

---

## 6. Tài liệu liên quan đã tạo
- Phương pháp sản xuất áp dụng cho phim: `~/workspace/goals/lively-ai-images-and-videos/files/kekius-production-method.md`
- File khóa nhân vật (giữ nguyên, không sửa): `~/workspace/goals/lively-ai-images-and-videos/files/kekius-character-lock.md`
