# Phân loại 47 repo từ bài X của @Shyan0p ("50 GitHub repos")

Ngày kiểm duyệt: 2026-11-17. Phương pháp: đối chiếu owner/name qua GitHub chính thức (API tìm kiếm), chỉ clone 6 repo được chọn (bản nông `--depth 1`), quét dấu hiệu độc hại bằng cách đọc code — **không cài đặt, không chạy bất kỳ code nào**.

**Kết quả tổng:** 6 repo "Lưu học" (đã kiểm chứng + clone + quét an toàn, tổng 165MB tại `~/workspace/study/repos/x-list/`), 39 repo "Bỏ qua", 2 mục "Loại".

## Nhóm Lưu học (đã kiểm chứng, đã clone, đã quét)

| # | Repo | Sao | Dung lượng clone | Học được gì phục vụ việc của người dùng |
|---|------|-----|------------------|----------------------------------|
| 32 | TauricResearch/TradingAgents | 122.927 | 9,0MB | Framework đa agent phân tích/đánh giá giao dịch tài chính — tham chiếu trực tiếp cho các bài đua bot BTC và bài dự đoán trên make.fun (cách tổ chức agent phân tích, tranh luận, ra quyết định). |
| 24 | browser-use/browser-use | 121.292 | 4,6MB | Thư viện agent điều khiển trình duyệt bằng LLM — học kỹ thuật agent trình duyệt: cách agent "nhìn" trang web, chọn phần tử, thực thi tác vụ web. |
| 33 | browserbase/stagehand | 26.078 | 103MB | SDK trích xuất dữ liệu và tương tác web bằng ngôn ngữ tự nhiên — bổ sung cho browser-use về kỹ thuật agent trình duyệt ổn định, ít vỡ khi trang thay đổi. |
| 42 | ComposioHQ/awesome-claude-skills | 79.703 | 17MB | Danh mục tuyển chọn các Claude Skills và cách tổ chức skill — học cách xây skill chuẩn để áp dụng khi viết skill riêng. |
| 2 | public-apis/public-apis | 499.757 | 868KB | Danh mục API miễn phí lớn nhất — nguồn dữ liệu miễn phí cho các bài cần dữ liệu ngoài (giá, thời tiết, thể thao, tài chính...). |
| 29 | microsoft/markitdown | 195.985 | 32MB | Công cụ của Microsoft chuyển PDF/Office/tài liệu sang Markdown — phục vụ khâu nghiên cứu: biến tài liệu tải về thành markdown sạch cho agent đọc. |

Cả 6 repo đều khớp chính xác owner/name trên GitHub, còn hoạt động (cập nhật trong ngày 2026-11-17).

**Kết quả quét an toàn (chỉ đọc) trên 6 bản clone:**
- Không có script `preinstall`/`postinstall` lạ trong bất kỳ package.json nào.
- Không có `eval`/`exec` trên nội dung tải từ xa; không có blob base64 dài bất thường trong file script; không có chuỗi thu thập seed phrase/mnemonic; không có gửi dữ liệu ra webhook lạ (Discord/Slack/Telegram/webhook.site...).
- Mẫu `curl | sh` chỉ xuất hiện trong tài liệu/hướng dẫn cài đặt chính thức của chính dự án (trình cài uv của astral.sh trong browser-use và stagehand; profile.sh của browser-use cloud) — dạng phổ biến ở dự án mã nguồn mở lớn; đội mình không chạy các lệnh này, chỉ đọc code.
- File nhị phân duy nhất là `random.bin` — file mẫu kiểm thử của markitdown, vô hại.
- Kết luận: không phát hiện dấu hiệu độc hại nghiêm trọng ở cả 6 repo.

## Bảng phân loại toàn bộ 47 mục

| # | Repo (theo bài đăng) | Sao | Phân loại | Lý do ngắn |
|---|----------------------|-----|-----------|------------|
| 1 | iFixAi | — | **Loại** | Không xác định được owner/name; link trong bài đăng trả 404 — không kiểm chứng được danh tính. |
| 2 | public-apis/public-apis | 499.757 | **Lưu học** | Nguồn dữ liệu miễn phí cho các bài cần API ngoài (xem nhóm Lưu học). |
| 3 | codecrafters-io/build-your-own-x | — | Bỏ qua | Tài liệu học tổng quát (tự xây mọi thứ từ đầu) — nổi tiếng nhưng không phục vụ mục tiêu hiện tại. |
| 4 | kamranahmedse/developer-roadmap | — | Bỏ qua | Lộ trình học nghề lập trình tổng quát. |
| 5 | EbookFoundation/free-programming-books | — | Bỏ qua | Danh mục sách/tài liệu miễn phí tổng quát. |
| 6 | donnemartin/system-design-primer | — | Bỏ qua | System design phục vụ phỏng vấn, tổng quát. |
| 7 | jwasham/coding-interview-university | — | Bỏ qua | Tài liệu ôn phỏng vấn lập trình. |
| 8 | jlevy/the-art-of-command-line | — | Bỏ qua | Tài liệu dòng lệnh tổng quát. |
| 9 | practical-tutorials/project-based-learning | — | Bỏ qua | Danh sách tutorial theo dự án, tổng quát. |
| 10 | getify/You-Dont-Know-JS | — | Bỏ qua | Bộ sách JavaScript chuyên sâu — tốt nhưng là kiến thức nền tổng quát, chưa cần cho các bài hiện tại. |
| 11 | trimstray/the-book-of-secret-knowledge | — | Bỏ qua | Tổng hợp công cụ/kiến thức sysadmin-bảo mật tổng quát. |
| 12 | yangshun/tech-interview-handbook | — | Bỏ qua | Cẩm nang phỏng vấn kỹ thuật. |
| 13 | awesome-selfhosted/awesome-selfhosted | — | Bỏ qua | Danh sách phần mềm tự host — không liên quan mục tiêu hiện tại. |
| 14 | trekhleb/javascript-algorithms | — | Bỏ qua | Thuật toán bằng JavaScript — phục vụ học/phỏng vấn tổng quát. |
| 15 | Chalarangelo/30-seconds-of-code | — | Bỏ qua | Tập snippet code ngắn tổng quát. |
| 16 | github/gitignore | — | Bỏ qua | Bộ mẫu .gitignore — tiện ích nhỏ, cần thì lấy trực tiếp, không cần lưu học. |
| 17 | ollama/ollama | — | Bỏ qua | Runtime chạy LLM cục bộ tổng quát — nổi tiếng nhưng không phục vụ mục tiêu hiện tại. |
| 18 | langchain-ai/langchain | — | Bỏ qua | Framework xây ứng dụng LLM tổng quát. |
| 19 | n8n-io/n8n | — | Bỏ qua | Nền tảng tự động hoá workflow tổng quát. |
| 20 | openclaw/openclaw | — | Bỏ qua | Framework agent tổng quát theo bài đăng — không phục vụ trực tiếp các bài hiện tại. |
| 21 | langgenius/dify | — | Bỏ qua | Nền tảng xây ứng dụng LLM tổng quát. |
| 22 | langflow-ai/langflow | — | Bỏ qua | Framework agent trực quan tổng quát. |
| 23 | mem0ai/mem0 | — | Bỏ qua | Lớp bộ nhớ cho agent — hướng tổng quát, hiện chưa cần. |
| 24 | browser-use/browser-use | 121.292 | **Lưu học** | Kỹ thuật agent trình duyệt (xem nhóm Lưu học). |
| 25 | crewAIInc/crewAI | — | Bỏ qua | Framework đa agent tổng quát. |
| 26 | geekan/MetaGPT | — | Bỏ qua | Framework đa agent tổng quát. |
| 27 | microsoft/autogen | — | Bỏ qua | Framework đa agent tổng quát của Microsoft. |
| 28 | Aider-AI/aider | — | Bỏ qua | Trợ lý lập trình CLI tổng quát. |
| 29 | microsoft/markitdown | 195.985 | **Lưu học** | Chuyển tài liệu sang Markdown cho nghiên cứu (xem nhóm Lưu học). |
| 30 | open-webui/open-webui | — | Bỏ qua | Giao diện chat LLM tự host, tổng quát. |
| 31 | soxoj/maigret | — | Bỏ qua | Công cụ OSINT tra cứu username của người khác — nhạy cảm về riêng tư và không liên quan mục tiêu hiện tại. |
| 32 | TauricResearch/TradingAgents | 122.927 | **Lưu học** | Đa agent giao dịch/dự đoán tài chính (xem nhóm Lưu học). |
| 33 | browserbase/stagehand | 26.078 | **Lưu học** | SDK agent trình duyệt/trích xuất web (xem nhóm Lưu học). |
| 34 | mendableai/firecrawl → nay là firecrawl/firecrawl | 202.522 | Bỏ qua | Đã xác minh dự án đã chuyển sang org `firecrawl` (repo chính chủ hiện tại: firecrawl/firecrawl). Vẫn bỏ qua: framework crawl web tổng quát; nhu cầu chuyển đổi tài liệu đã có markitdown bao phủ. |
| 35 | huggingface/transformers | — | Bỏ qua | Thư viện ML/LLM tổng quát, rất lớn — không phục vụ mục tiêu hiện tại. |
| 36 | vllm-project/vllm | — | Bỏ qua | Server suy luận LLM tổng quát. |
| 37 | ggml-org/llama.cpp | — | Bỏ qua | Suy luận LLM bằng C++ — tổng quát, không liên quan các bài hiện tại. |
| 38 | run-llama/llama_index | — | Bỏ qua | Framework RAG tổng quát. |
| 39 | karpathy/nanoGPT | — | Bỏ qua | Repo học thuật huấn luyện GPT tối giản — giá trị học thuật, không phục vụ mục tiêu hiện tại. |
| 40 | infiniflow/ragflow | — | Bỏ qua | Nền tảng RAG tổng quát. |
| 41 | supermemoryai/supermemory | — | Bỏ qua | Sản phẩm bộ nhớ cho AI, hướng tổng quát. |
| 42 | ComposioHQ/awesome-claude-skills | 79.703 | **Lưu học** | Học cách xây/tổ chức skill (xem nhóm Lưu học). |
| 43 | perplexityai/bumblebee | — | Bỏ qua | Công cụ của Perplexity theo bài đăng — không phục vụ mục tiêu hiện tại. |
| 44 | Comfy-Org/ComfyUI | — | Bỏ qua | Tạo ảnh bằng node — tổng quát, không liên quan các bài hiện tại. |
| 45 | deepseek-ai | — | **Loại** | Chỉ là trang tổ chức trên GitHub, không phải một repo cụ thể — không có gì để lưu/học theo mục này. |
| 46 | lobehub/lobe-chat | — | Bỏ qua | Giao diện chat LLM tổng quát. |
| 47 | freeCodeCamp/freeCodeCamp | — | Bỏ qua | Nền tảng học lập trình tổng quát. |

## Ghi chú

- Nhóm "Bỏ qua" phần lớn là repo rất nổi tiếng và chất lượng — lý do bỏ qua chỉ là **không phục vụ mục tiêu hiện tại** (make.fun: game three.js, cờ vua, markdown, token Solana, dự đoán; và kỹ thuật agent), không phải vì chất lượng kém. Khi mục tiêu thay đổi, có thể quay lại lấy sau — link GitHub luôn còn đó.
- Toàn bộ quá trình chỉ đọc và clone nông; không repo nào được cài đặt hay thực thi trên máy.
