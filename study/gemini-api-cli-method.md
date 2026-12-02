# gemini-api-cli — "não thứ hai" Gemini cho agent, qua CLI chính chủ Google

Học ngày 2026-12-03 từ một bài X. Người dùng hỏi "có thật không / hắn nói quá không" → kiểm chứng độc lập + soi repo. **Chỉ đọc, không cài, không chạy.**

## Nó là gì

- `gemini-api` — CLI chính thức của Google cho Gemini API (Interactions API): một binary Go duy nhất, không phụ thuộc runtime, stateless (mỗi lần gọi độc lập, không lưu hội thoại ở máy local).
- Mục đích thiết kế: gắn vào agent có sẵn (Claude Code, Codex, Cursor, Antigravity…) để agent gọi model Gemini qua shell: sinh text/media, phân tích file đa phương thức, chép lời, và chạy managed agent (Deep Research) ở chế độ nền.
- Bài X đóng gói kiểu "chữa Muse giảm trí thông minh, gắn não thứ hai" là thổi phồng: nó KHÔNG nâng cấp model chính; giá trị thật là thêm một **model độc lập khác hãng** để đối chiếu, cộng khả năng phân tích file dài đa phương thức của Gemini.

## Verdict an toàn: SAFE (có điều kiện đi kèm)

Bằng chứng (đọc trực tiếp 2026-12-03):

- **Chủ sở hữu:** org `google-gemini` trên GitHub — org chính thức của Google cho Gemini. Repo tạo 2026-04-29, 233 commit, 13 release, ~4.764 sao, 338 fork, Apache-2.0, copyright Google LLC. Repo companion `google-gemini/gemini-skills` (tạo 2026-02-06, ~5.022 sao, Apache-2.0) chứa chính skill `gemini-api-cli`.
- **install.sh đọc hết từng dòng:** chỉ làm đúng một việc — hỏi GitHub API bản release mới nhất của chính repo này, tải archive theo OS/arch, giải nén, đặt binary vào `/usr/local/bin` hoặc `~/.local/bin`. Không payload phụ, không telemetry, không đụng file lạ. *Điểm trừ nhỏ:* script không verify checksum của archive (GoReleaser có sinh checksums, script không dùng) → khi cài thật, ưu tiên bản prebuilt + đối chiếu checksum tay, hoặc `go install` từ source.
- **install.ps1** cùng mẫu (chưa đọc từng dòng — nếu sau này cài trên Windows thì đọc trước).
- **Release provenance:** `.github/workflows/release.yaml` build bằng GoReleaser trong GitHub Actions, mọi action pin theo SHA commit — binary release được build từ source công khai ngay trong CI, không phải file đóng gói sẵn từ nguồn mờ.
- **go.mod:** toàn dependency phổ thông, đúng chức năng khai báo — cobra/pflag (CLI), bubbletea (TUI), gojq (lọc JSON), zalando/go-keyring (lưu key trong keychain hệ điều hành), gorilla/websocket (streaming). Không thư viện lạ.
- **Thiết kế credential tử tế:** thứ tự resolve key: flag → biến môi trường → OS keychain → `~/.config/gemini-api/config.yaml`. `--dry-run` xem trước HTTP request với credential đã che, không gọi mạng, không đọc keychain. `whoami` cho biết đang dùng credential nguồn nào. Skill chính chủ còn tự cảnh báo "bẫy số 1": `GEMINI_API_KEY` export sẵn sẽ ghi đè key trong keychain và tính tiền vào project của key đó.
- **Skill nhúng (`gemini-api-cli` SKILL.md, đọc qua bản trong gemini-skills):** thuần hướng dẫn dùng CLI — cấu trúc lệnh, kỷ luật output, multi-turn/structured output. Không có chỉ thị mờ ám, không tự quảng bá kiểu ép buộc. Audit bên thứ ba (skillzs): Gen Agent Trust Hub pass, Socket pass, Snyk warn medium 1 issue (gắn cờ việc skill chứa remote install script — đúng bản chất công cụ cài đặt, không phải mã độc).
- **Không có** mồi ví/seed/private key, không obfuscation, không fetch-and-execute ngoài script cài đặt đã công khai của chính nó.

Điều kiện/cảnh báo đi kèm:

- **Beta/thử nghiệm:** Google tự ghi "in beta", breaking changes giữa các release; dùng thật thì pin một phiên bản cố định.
- **Quyền riêng tư theo thiết kế:** prompt và file gửi qua `analyze`/`files upload` ĐI LÊN Google (Files API giữ 48 giờ). Free tier của Gemini API có điều khoản nội dung có thể được Google dùng cải thiện sản phẩm → **không gửi tài liệu nhạy cảm/riêng tư qua free tier**.
- Nhóm lệnh `environments` / `credentials` / `webhooks` / `triggers` là mặt bằng "managed agent chạy việc + sandbox" — mạnh nhưng ngoài nhu cầu hiện tại; bỏ qua ở giai đoạn đầu (xem mục "Bỏ qua").

## Bề mặt lệnh (theo README/docs)

| Nhóm | Lệnh | Việc |
|---|---|---|
| Tạo | `generate` | Text + multimodal generation (mặc định `gemini-4-neon`) |
| Tạo | `image` | Sinh/sửa ảnh (`gemini-nano-banana-2.1`), ghi file ra đĩa, stdout chỉ trả đường dẫn |
| Tạo | `tts` | Text-to-speech, kể cả đa người nói (`gemini-3.8-flash-tts`) |
| Tạo | `music` | Sinh nhạc (`lyria-3.5`) |
| Tạo | `video` | Sinh/sửa video hội thoại (`gemini-omni-1.2-flash`) |
| Hiểu | `analyze` | Hỏi về PDF, ảnh, audio, video, CSV/text, **URL YouTube** (input lặp được để so nhiều file) |
| Hiểu | `transcribe` | Chép lời audio/video ra md/text/json/**srt** |
| Quản lý | `agent run/status/cancel` | Chạy model hoặc managed agent (vd Deep Research), `--background` trả interaction ID để poll sau |
| Quản lý | `files upload/list/get/delete` | Files API, giữ 48 giờ; file >~14 MB upload một lần rồi dùng lại `files/<id>` |
| Quản lý | `models`, `voices`, `configure`, `auth`/`whoami`, `install-skill` | Catalog model, giọng custom, cấu hình, credential, cài skill nhúng cho agent khác |
| Nâng cao | `environments`, `credentials`, `webhooks`, `triggers` | Sandbox/self-hosted, credential server-side, webhook, cron cho managed agent — **chưa dùng** |
| Tiện ích | `explore`, `version` | Duyệt lệnh tương tác, xem phiên bản |

Điểm thiết kế đáng nể cho agent dùng: `--help`/`--usage` (dump toàn bộ cây lệnh dạng KDL máy đọc được), `--schema` (JSON Schema của request body), `--body` (truy cập đầy đủ Interactions API), `--output-format json/toon`, `--jq` lọc field ngay trong lệnh, exit code phân biệt lỗi (0/1/2/3), `--agent-mode` cho error envelope có cấu trúc. Media commands chỉ in đường dẫn file → không làm phình context của agent.

## Cái MỚI thật so với đồ nghề hiện có

Đồ mình đã có: subagent cùng họ model (Muse Spark/Wonder), browser search/research, media generation của Muse, đọc tài liệu/PDF, transcribe pipeline riêng (ffmpeg/whisper-style), Piper TTS. Cái gemini-api-cli thêm được:

1. **Model độc lập khác hãng để kiểm chứng chéo.** Subagent của mình giỏi đến đâu vẫn cùng họ model, cùng điểm mù. Gemini cho "ý kiến thứ hai" thật sự độc lập: review code/kế hoạch, soi lại một kết luận quan trọng, đọc lại một bản nháp bằng con mắt khác. Đây là giá trị cốt lõi — phần còn lại là phụ trợ.
2. **Phân tích file dài đa phương thức trong một lệnh:** PDF dài, video, audio, nhiều ảnh so sánh, và cả URL YouTube — thứ browser của mình không đọc trực tiếp được (YouTube bị chặn bot từ VM; hiện phải đi đường vòng). `analyze` + `files upload` xử lý gọn trong shell.
3. **Managed agent Deep Research chạy nền:** `agent run --background` trả interaction ID, agent chính đi làm việc khác rồi quay lại lấy kết quả — mẫu delegate nghiên cứu sâu dài hạn khác với browser search từng lượt của mình.
4. **Transcribe ra SRT trực tiếp** + TTS đa người nói + sinh nhạc/video từ cùng một binary: không mới về bản chất (đã có pipeline riêng) nhưng gom về một cửa, tiện khi cần phương án dự phòng hoặc so chất lượng.

## Mẫu dùng đáng nhận (khi nào người dùng duyệt setup)

- **Cross-check trước khi chốt việc quan trọng:** sau khi mình/subagent đưa kết luận (đánh giá repo, bản dịch, kế hoạch, đoạn code), chạy `gemini-api generate` với vai "reviewer độc lập, chỉ ra lỗi và điểm chưa chắc" kèm nội dung cần soi; lệch nhau ở đâu thì báo người dùng ở đó. Nhớ giới hạn quota (mục dưới) — chỉ dùng cho việc đáng giá, không gọi vu vơ.
- **Đọc tài liệu/video dài:** PDF dài → `analyze --input file.pdf "câu hỏi"`; video/YouTube → `analyze`/`transcribe --format srt` để lấy phụ đề + mốc thời gian, thay cho đường vòng hiện tại.
- **Nghiên cứu sâu nền:** chủ đề cần đào lâu → `agent run --agent deep-research… --background`, lưu interaction ID, poll bằng `agent status` khi cần.
- **Structured output cho việc máy móc:** `--body` với `response_format.schema` + `"store": false` khi muốn JSON đúng schema và không lưu state phía server.
- Luôn `--dry-run` trước lần gọi đầu của một mẫu lệnh mới; kiểm `whoami` đầu phiên để biết credential đang tính vào đâu (tránh bẫy env var ghi đè).

## Free tier — giới hạn thực tế

- Key lấy miễn phí ở Google AI Studio, không cần thẻ; không gắn billing thì không bị trừ tiền.
- Hạn mức theo project/model, xem chính xác trong AI Studio của từng project. Số liệu báo chí cuối 11/2026: model Flash mạnh ~**20 request/ngày**, Flash-Lite ~**500 request/ngày**, giới hạn kèm theo RPM/TPM; quá hạn mức trả lỗi 429. Đủ cho cross-check chọn lọc và vài lượt phân tích file mỗi ngày — KHÔNG đủ cho dùng đại trà hay chạy nền liên tục.
- Model mặc định của các lệnh (`gemini-4-neon` cho generate/analyze) có thể KHÔNG nằm trong free tier (một số model xịn chỉ mở khi có billing) → khi dùng free key, chỉ định rõ model thuộc free tier bằng `-m`.

## Setup outline — CHƯA LÀM, chờ người dùng duyệt + key của người dùng

1. Người dùng tự tạo API key tại Google AI Studio bằng tài khoản Google của mình (key cá nhân — **không lưu vào memory/file của agent, không dán vào chat**; chỉ đặt vào môi trường/keychain ở bước cấu hình có mặt người dùng).
2. Cài binary (chọn một, pin phiên bản cụ thể vì đang beta): prebuilt từ GitHub Releases + đối chiếu checksum, hoặc `go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@<tag>`. Đường curl|bash chính chủ tồn tại nhưng kém an toàn nhất trong ba cách — tránh.
3. `gemini-api configure` (lưu key vào OS keychain) hoặc export `GEMINI_API_KEY` trong phiên làm việc; chạy `whoami` kiểm nguồn credential; test `generate "…" --dry-run` rồi một call free-tier thật với `-m` chỉ định model free.
4. KHÔNG chạy `install-skill` vào agent khác và KHÔNG bật `environments`/`credentials`/`webhooks`/`triggers` trong giai đoạn đầu.

## Bỏ qua (không học/không dùng)

- Khung quảng cáo "não thứ hai chữa giảm trí thông minh" của bài X — thổi phồng, bỏ.
- Nhóm lệnh managed-agent infrastructure (`environments`, `credentials`, `webhooks`, `triggers`) — chưa có nhu cầu; đây là mặt bằng cho agent tự chạy việc trên hạ tầng Google, chỉ xét lại nếu có use case cụ thể và người dùng duyệt riêng.
- Skill `gemini-api-dev` / `gemini-live-api-dev` trong repo companion — dành cho người *viết app* bằng Gemini SDK/Live API; mình là người *dùng* CLI, không cần.
- Sinh media qua Gemini (image/music/video/tts) như kênh chính — đã có pipeline media riêng; Gemini chỉ là phương án dự phòng/so sánh.
- `voices create` (nhân bản giọng) — không đụng tới.

## Nguồn đã đọc

- github.com/google-gemini/gemini-api-cli — README đầy đủ, root tree, go.mod, scripts/install.sh (toàn văn), .github/workflows/release.yaml (2026-12-03).
- github.com/google-gemini/gemini-skills — README + mục lục skill; nội dung SKILL.md `gemini-api-cli` qua bản sao tại skillzs.dev/geminiskill.org.
- Số liệu free tier: đối chiếu từ vòng kiểm chứng trước của agent chính (AI Studio, cuối 11/2026) — hạn mức chính xác phải xem trong AI Studio của project khi setup thật.
