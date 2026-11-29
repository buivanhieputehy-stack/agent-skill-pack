# Phân tích & định giá token sắp ra mắt trên Solana/BSC — bản rút kinh nghiệm

*Mục đích: chuẩn bị phương pháp cho các quyết định sau khi token-radar-01 (LaunchScope v2) có kết quả và cho các bài tương tự. Đây là nghiên cứu phương pháp, **không phải tư vấn đầu tư**. Chỉ rút nguyên lý — không sao chép code từ bất kỳ nguồn nào.*

*Ngày viết: 17/11/2026.*

---

## 1. Danh sách nguồn đã học

### Repo đã clone nông (vào `~/workspace/study/repos/solana/`, tổng ~38MB)

| Repo | Học được gì |
|---|---|
| `DefiLlama/DefiLlama-Adapters` (github.com/DefiLlama/DefiLlama-Adapters) | Chuẩn mực tính TVL của ngành: TVL phải tính từ dữ liệu on-chain qua adapter riêng cho từng giao thức; adapter có cờ phân loại (liquid staking, double-counted...) — nền tảng để hiểu vì sao TVL giữa các nguồn lệch nhau. |
| `yousefjan2007-crypto/solana_screener` | Kiến trúc screener launch-token thực tế: nhiều nguồn dữ liệu **không thay thế được cho nhau** (mỗi nguồn mạnh một việc), lọc rug trước khi xếp hạng, và quan trọng nhất — **ghi lại forward returns sau khi cảnh báo** để đo hit-rate thật của bộ lọc thay vì tin backtest. |
| `Douglas94vzla/solana-token-intelligence` | Pipeline phân tích launch theo module: bắt token mới qua WebSocket của chương trình launchpad → làm giàu metadata qua RPC → chấm điểm an toàn (tập trung holder, quyền mint/freeze) → ghi snapshot giá định kỳ. Bài học chính: phát hiện launch phải lấy từ on-chain, indexer chỉ để bổ sung giá. |

### Tài liệu/API docs đã đọc trên web

- **DefiLlama API docs** — https://api-docs.defillama.com/llms.txt và https://api-docs.defillama.com/llms-free.txt : tách bạch Free API (`api.llama.fi`, không cần key) và Pro API (`pro-api.llama.fi`, $300/tháng).
- **Tổng quan DefiLlama & phương pháp TVL** — https://obolcryptocoin.com/companies/defillama/ : TVL = giá trị token khóa trong contract, định giá chủ yếu qua CoinGecko, fallback bằng giá on-chain từ pool DEX.
- **DexScreener API** — tổng hợp từ https://dxttools.trade/dexscreener/api và https://papaproxy.net/blog/dexscreener-new-pairs.php (đối chiếu docs chính thức docs.dexscreener.com): giới hạn theo nhóm endpoint, **không có endpoint "new pairs"**, `pairCreatedAt` là trường lọc phía client.
- **GeckoTerminal API** — https://www.anygen.io/showcase/coingecko-terminal/index.html , https://cryptomarkets.tools/tools/geckoterminal và ghi chú đánh giá tại github.com/tieubao/til (notes/finance-tooling/geckoterminal-evaluation.md): API beta miễn phí, có OHLCV (điểm DexScreener không có), cache 1 phút.
- **Kinh tế farm điểm/airdrop** — https://orcacrypto.io/learn/intermediate/airdrops-and-points/ (mô hình EV chuẩn: xác suất đủ điều kiện × giá trị phân bổ − mọi chi phí), https://akorderflow.com/courses/tokenomics-due-diligence/airdrop-points-economics/ (chi phí cơ hội, giá bán thực tế sau TGE), https://venga.com/en/blog/airdrop-farming/ (bảng chi phí ẩn: gas, spread, bridge, vay, IL), https://www.tianqingsi.com/industry/1598b2ed6d9477e6.html (khung 3 lớp: giá trị gộp → ròng → chiết khấu rủi ro gồm sybil, vesting, trễ TGE).
- **Sai lầm backtest** — https://ssystechsoftwares.com/backtesting-pitfalls-trading-strategy.html (5 kiểu rò rỉ dữ liệu tương lai + test phát hiện look-ahead), https://yellowplannet.com/backtesting-financial-time-series-forecasting/ (tách development set / final test set, CV theo thời gian dạng anchored/rolling, deflated Sharpe), https://digitalninjasystems.wpcomstaging.com/2026/07/24/how-to-avoid-overfitting-in-your-backtesting-analysis/ (survivorship bias trong dữ liệu crypto).
- **Định giá pre-TGE thực hành** — https://jellulufish.substack.com/p/pre-tge-token-valuation-mega-2 : định giá một token chưa ra mắt bằng nhiều góc nhìn độc lập (comps, doanh thu, nhu cầu public sale) và cảnh báo số liệu public sale bị thổi phồng bởi sybil — một con số đơn lẻ không bao giờ đủ tin.

---

## 2. Mô hình định giá token pre-launch theo TVL

Ý tưởng cốt lõi của dòng bài token-radar: giao thức **chưa có token** thì chưa có giá thị trường, nhưng đã có TVL. Lấy các giao thức **đã có token** làm mẫu (biết cả TVL lẫn FDV/market cap), học quan hệ TVL → giá trị, rồi áp ngược cho giao thức chưa có token. Mọi mô hình dưới đây đều là biến thể của ý tưởng đó; khác nhau ở dạng hàm và cách xử lý nhiễu.

### 2.1. Hệ số nhân hằng số (flat multiple): FDV = k × TVL

- **Cách làm:** k = trung vị (hoặc trung bình) của FDV/TVL trên tập mẫu đã có token; dự báo = k × TVL của giao thức đích.
- **Mạnh:** cực kỳ đơn giản, minh bạch, khó "vẽ" số; là baseline bắt buộc phải có để so sánh — mô hình phức tạp hơn mà không thắng được baseline này ngoài mẫu thì vô giá trị.
- **Yếu:** bỏ qua hiệu ứng quy mô (giao thức lớn thường có hệ số nhân thấp hơn hẳn giao thức nhỏ) và bỏ qua khác biệt ngành hàng. Sai số trên từng giao thức riêng lẻ rất lớn (thường lệch nhiều lần).

### 2.2. Hồi quy log-log (luật lũy thừa): ln FDV = a + b · ln TVL

- **Dạng hàm:** FDV = e^a × TVL^b. Khi b < 1 (thực nghiệm trên dữ liệu DeFi thường cho b ≈ 0,4–0,6), giá trị tăng **dưới tuyến tính** theo TVL: TVL gấp 10 lần chỉ đáng giá gấp ~3 lần. Đây là khác biệt lớn nhất so với mô hình 2.1 và là lý do các bảng xếp hạng dùng hệ số phẳng thường đội giá các giao thức TVL khổng lồ lên mức vô lý.
- **Cách fit:** OLS trên thang log (biến phân tán nhiều bậc độ lớn nên fit trên thang tuyến tính sẽ bị vài giao thức lớn nhất chi phối hoàn toàn). Nên kiểm tra thêm hồi quy robust (Huber) hoặc fit trên trung vị theo nhóm để giảm ảnh hưởng outlier. Báo cáo kèm **khoảng dự báo** (prediction interval), không chỉ R².
- **Mạnh:** bắt được hiệu ứng quy mô; sai số tương đối đồng đều trên thang log; ít tham số (2) nên khó overfit.
- **Yếu:** vẫn là quan hệ một biến — không thấy doanh thu/phí, tăng trưởng, hay chất lượng TVL. Hệ số b trôi theo chu kỳ thị trường: fit trong bull market rồi áp trong bear market sẽ lệch hệ thống (xem mục 5).

### 2.3. Hệ số theo nhóm ngành + co về trung bình (shrinkage / empirical Bayes)

- **Cách làm:** mỗi nhóm ngành (lending, DEX, liquid staking, vault...) có hệ số nhân riêng, nhưng hệ số của nhóm được **co (shrink)** về hệ số toàn cục theo trọng số n/(n+k), với n là số mẫu trong nhóm và k là hằng số co (ví dụ k = 10): nhóm ít mẫu thì gần như dùng hệ số toàn cục, nhóm nhiều mẫu mới được "tin" hệ số riêng. Có thể áp shrinkage trên phần dư (residual) của mô hình log-log thay vì trên hệ số thô.
- **Mạnh:** giải quyết bài toán nhóm nhỏ (vài giao thức) cho hệ số cực đoan; đây là kỹ thuật chuẩn James–Stein/empirical Bayes, giảm sai số ngoài mẫu một cách có nguyên lý thay vì cắt tay tùy tiện (vẫn nên đặt trần/cap cho hệ số nhóm để tránh một nhóm "hot" bị đội giá).
- **Yếu:** thêm siêu tham số k — k phải được chọn bằng kiểm chứng ngoài mẫu, không được chọn vì "kết quả trông đẹp". Phân loại ngành của DefiLlama không hoàn hảo; giao thức lai nhiều mảng sẽ bị xếp sai nhóm.

### 2.4. Hệ số theo doanh thu/phí làm đối chứng chéo (cross-check)

- **Cách làm:** ngoài TVL, tính thêm MC/fees và MC/revenue từ dữ liệu fees của DefiLlama cho các giao thức đã có token; giao thức đích có phí thật thì có thêm một ước lượng độc lập để đối chiếu với ước lượng theo TVL.
- **Mạnh:** phí/doanh thu khó "làm giả" bền vững hơn TVL (TVL có thể là vốn thuê mercenary hoặc vòng lặp vay–gửi); hai ước lượng lệch nhau xa là tín hiệu cảnh báo đáng trình bày thay vì giấu.
- **Yếu:** nhiều giao thức pre-token chưa có phí đáng kể; phí cũng biến động mạnh theo chu kỳ và theo chương trình incentive.

### 2.5. Trình bày bằng khoảng (P10–P90), không phải điểm

- Với phân tán dư trên thang log lớn như dữ liệu này, một con số điểm ("đáng giá $117,8M") tạo cảm giác chính xác giả. Cách trình bày trung thực: điểm ước lượng kèm khoảng P10–P90 suy từ phân vị của phần dư ngoài mẫu. Giám khảo/người dùng kỹ tính đánh giá cao việc mô hình **tự biết mình sai bao nhiêu**.

### 2.6. Cách kiểm chứng ngoài mẫu (áp cho mọi mô hình trên)

- **Leave-one-out (LOO):** bỏ từng giao thức khỏi tập fit, dự báo chính nó, đo sai số nhân (× bao nhiêu lần). Phù hợp khi tập mẫu ~100–200 giao thức: rẻ, dùng hết dữ liệu, nhưng vẫn là kiểm chứng "trong cùng thời đại".
- **Time-split:** fit chỉ bằng dữ liệu tính đến thời điểm T (TVL và giá tại T), chấm trên kết quả sau T. Đây là kiểm chứng gần với điều kiện dùng thật nhất và là cái duy nhất bắt được look-ahead + trôi chế độ thị trường. Khó hơn LOO vì cần dữ liệu lịch sử tại thời điểm (DefiLlama có `/protocol/{slug}` cho lịch sử TVL; giá lịch sử là phần dữ liệu miễn phí hạn chế hơn).
- **Tiêu chí so sánh công bằng:** mọi mô hình (kể cả baseline phẳng 2.1) phải chấm trên **cùng một tập ngoài mẫu, cùng một thước đo** (ví dụ: sai số nhân trung vị, % dự báo nằm trong 3×). Mô hình thắng trong mẫu nhưng thua baseline ngoài mẫu thì loại — đây chính là kỷ luật đã giúp các bản radar sau tốt hơn bản đầu.

---

## 3. Nguồn dữ liệu: API nào miễn phí/ổn định, giới hạn và độ trễ

| Nguồn | Dữ liệu chính | Miễn phí? | Giới hạn & độ trễ đáng nhớ |
|---|---|---|---|
| **DefiLlama Free API** (`api.llama.fi`) | TVL hiện tại & lịch sử theo giao thức/chain (`/protocols`, `/protocol/{slug}`, `/tvl/{slug}`, `/v2/chains`), fees/revenue, giá qua host `coins.llama.fi` | Có, **không cần key** | Không công bố rate limit cứng cho free tier — dùng tiết kiệm và cache. TVL là số tổng hợp qua adapter của cộng đồng: giao thức mới có thể chưa có adapter (thiếu hẳn) hoặc adapter chậm cập nhật; TVL có thể chứa thành phần double-counted/liquid-staking tùy cờ phân loại — phải đọc kỹ field thay vì lấy một con số thô. **Lưu ý thời hạn:** theo banner tài liệu, các endpoint yields miễn phí (`yields.llama.fi/pools`, `/chart`) đã đóng từ 13/11/2026 và chuyển sang gói trả phí — đừng xây pipeline phụ thuộc vào chúng. |
| **DefiLlama Pro API** (`pro-api.llama.fi`) | Toàn bộ free + endpoint riêng (inflows, giá lịch sử chi tiết, unlocks...) | Không — $300/tháng | Chỉ đáng cân nhắc khi cần dữ liệu lịch sử sâu cho time-split backtest quy mô lớn. |
| **DexScreener API** (`api.dexscreener.com`) | Pair/pool DEX theo thời gian thực: giá, thanh khoản, volume, số giao dịch, FDV của token **đã giao dịch**; profile/boost của token | Có, không cần key | Hai nhóm giới hạn: **60 req/phút** (profiles, boosts, orders, ads) và **300 req/phút** (pairs, tokens, search), tính theo IP. **Không có OHLCV/nến lịch sử, không có endpoint liệt kê pair mới** — muốn phát hiện launch phải tự lọc theo `pairCreatedAt` hoặc lấy feed từ on-chain. Là indexer: có độ trễ phát hiện không công bố, không dùng làm nguồn "ai nhanh hơn" cho launch. FDV nó trả là FDV theo supply suy ra — cần đối chiếu nguồn cung thật. |
| **GeckoTerminal API** (`api.geckoterminal.com/api/v2`) | Pool/token trên 200+ chain, **OHLCV theo pool** (phút/giờ/ngày, tối đa 1.000 nến/lần, lùi bằng `before_timestamp`), new pools, trending | Có (bản beta), không cần key | Rate limit miễn phí thấp và tài liệu không thống nhất giữa các nguồn thứ cấp (~10–30 calls/phút theo IP) — thiết kế theo giả định xấu nhất ~10/phút. Mọi endpoint **cache 1 phút** nên "real-time" thực chất là trễ tới 1 phút; dữ liệu nền cập nhật sau giao dịch ~2–3 giây. Lịch sử OHLCV chỉ khoảng 6 tháng. Vẫn mang nhãn beta: có thể đổi hành vi. Cùng dữ liệu này được bán qua CoinGecko `/onchain` với limit cao hơn (250 calls/phút). |
| **CoinGecko API** (free tier) | Giá, market cap, FDV của token đã niêm yết — nguồn định giá TVL của chính DefiLlama | Có (giới hạn thấp) | Là nguồn đối chiếu tốt cho tập mẫu đã có token; free tier giới hạn calls/tháng chặt, cần cache mạnh. |
| **On-chain trực tiếp** (Solana RPC / Helius, BSC RPC) | Sự kiện tạo mint/pool của launchpad (pump.fun...), phân bổ holder, quyền mint/freeze | RPC công cộng miễn phí có giới hạn; Helius có free tier | Nguồn **duy nhất** đủ nhanh và đủ "tại thời điểm" cho bài toán launch: các repo screener đều bắt sự kiện từ WebSocket của chương trình launchpad rồi mới gọi DexScreener bổ sung giá sau vài giây. Đổi lại: phải tự giải mã log/instruction và tự chịu chi phí hạ tầng. |

**Nguyên tắc chọn nguồn rút ra:**

1. TVL & lịch sử giao thức → DefiLlama (chuẩn ngành, miễn phí, có lịch sử cho backtest).
2. Giá/pool của token đã giao dịch, tra cứu nhanh → DexScreener (limit rộng); cần nến lịch sử → GeckoTerminal (chấp nhận limit hẹp + cache).
3. Phát hiện launch mới → on-chain, không trông chờ indexer.
4. Mọi con số đưa vào mô hình đều phải ghi rõ **lấy từ nguồn nào, tại thời điểm nào** — trộn TVL hôm nay với giá của tháng trước là một dạng look-ahead (mục 5).

---

## 4. Khung đánh giá farm điểm (points farming)

### 4.1. Công thức giá trị kỳ vọng

> **EV = P(đủ điều kiện) × E(giá trị phân bổ nhận được) − tổng chi phí ròng**

Trong đó giá trị phân bổ phải tính theo **giá bán được thực tế sau TGE** (sau khi trừ trượt giá và áp lực bán của hàng nghìn farmer cùng xả), không theo giá niêm yết phút đầu. Với chương trình điểm, giá trị mỗi điểm = (tổng cung dành cho airdrop × FDV kỳ vọng) / **tổng điểm toàn hệ thống** — mẫu số này phình ra theo thời gian khi thêm người farm, nên giá trị điểm luôn bị pha loãng; farm muộn bất lợi hơn farm sớm trong cùng một chương trình không khóa tổng điểm.

### 4.2. Các chi phí bắt buộc phải trừ (netting)

| Chi phí | Ghi chú |
|---|---|
| Phí giao dịch/phí giao thức | Swap fee, phí claim, phí bridge — cộng dồn theo số vòng lặp farm, không tính một lần. |
| Spread & slippage | Chênh lệch giá báo/giá khớp; là "phí ẩn" thường lớn hơn gas trên các pool mỏng. |
| Gas | Nhỏ trên Solana/BSC nhưng không bằng 0; nhân với số giao dịch trong suốt mùa farm. |
| Chi phí vay/funding | Nếu farm bằng vị thế vay hoặc perp: lãi vay và funding rate chảy liên tục — khoản bị bỏ sót nhiều nhất trong các bảng tính farm nghiệp dư. |
| Impermanent loss | Với farm bằng LP: so với chỉ nắm giữ tài sản gốc. |
| **Chi phí cơ hội của vốn** | Vốn khóa trong giao thức lẽ ra hưởng lãi phi rủi ro (T-bill ~4–5%/năm) hoặc yield stablecoin an toàn. Công thức: vốn × lãi suất thay thế × thời gian khóa. Đây là khoản khiến nhiều "farm lãi" thành lỗ khi tính đủ. |
| Rủi ro hợp đồng/giao thức | Trừ một khoản dự phòng = xác suất sự cố × phần vốn mất (kể cả chỉ 1% × vốn cũng đáng kể với vốn lớn). |
| Rủi ro bị loại (sybil filter) | Nhân toàn bộ kỳ vọng với (1 − P bị loại). Với hành vi farm giống bot, đây không phải rủi ro đuôi mà là kịch bản cơ sở. |
| Chiết khấu thời gian & vesting | Token về chậm/khóa vesting phải chiết khấu: nhận sau 6–12 tháng không bằng nhận ngay. |
| Thời gian lao động | Số giờ bỏ ra × giá trị giờ công thay thế — đa số bảng tính farm bỏ qua dòng này và tự lừa mình. |

### 4.3. Tiêu chí phân loại FARM / THIN / SKIP

- **FARM:** EV ròng (sau mọi khoản ở 4.2, dùng kịch bản thận trọng cho FDV và mẫu số điểm) vẫn dương rõ rệt — nên đặt ngưỡng an toàn, ví dụ EV ròng ≥ 1,5–2× tổng chi phí, để chừa chỗ cho sai số ước lượng. Ưu tiên giao thức có doanh thu phí thật (có nguồn trả thưởng bền) và tiêu chí điểm công khai.
- **THIN (mỏng — chỉ làm nếu vốn/thời gian rẻ):** EV ròng dương nhưng nằm trong biên sai số của các giả định; chỉ hợp lý khi vốn đang nhàn rỗi sẵn trong hệ sinh thái đó (chi phí cơ hội thực tế ≈ 0) hoặc hoạt động farm trùng với việc dùng sản phẩm thật.
- **SKIP:** bất kỳ điều kiện nào sau đây — EV ròng ≤ 0 ở kịch bản thận trọng; chương trình không công bố tổng điểm/quỹ phân bổ (không tính được mẫu số); chi phí chủ yếu là funding/lãi vay chảy liên tục trong khi điểm không khóa tổng cung; vốn phải khóa vào hợp đồng chưa kiểm toán với quy mô lớn hơn mức lỗ chấp nhận được; hoặc "lợi nhuận" chỉ dương khi dùng giá niêm yết phút đầu làm giá bán.

Điểm mấu chốt khi trình bày cho giám khảo/người dùng: **mọi kế hoạch farm phải in ra cả cột chi phí đã trừ**, đặc biệt là chi phí cơ hội của vốn và khoản dự phòng rủi ro — bảng farm chỉ có cột "điểm dự kiến × giá" là dấu hiệu của mô hình bán hy vọng.

---

## 5. Sai lầm phổ biến khiến mô hình định giá bị chê

1. **Overfit / chọn tham số trên chính tập chấm.** Tinh chỉnh hệ số co, trần hệ số nhóm, ngưỡng lọc... bằng cách nhìn kết quả trên tập kiểm chứng rồi quay lại sửa — tập đó lập tức hết giá trị kiểm chứng. Kỷ luật đúng: tách development set và final test set; test set cuối chỉ chạm **một lần**; mọi lựa chọn mô hình phải thắng trên dữ liệu ngoài mẫu, không phải trong mẫu.
2. **Survivorship bias — tập mẫu chỉ gồm kẻ sống sót.** Fit quan hệ TVL→FDV chỉ trên các giao thức **đã ra token thành công và còn giao dịch hôm nay** sẽ thổi phồng hệ số: những giao thức cùng TVL nhưng ra token rồi chết (FDV ≈ 0) đã bị loại khỏi mẫu trước khi fit. Trong crypto lỗi này đặc biệt nặng vì tỷ lệ token chết rất cao. Cách giảm: khi làm time-split, lấy mẫu theo **danh sách giao thức tồn tại tại thời điểm T** (kể cả những cái sau này chết), không lấy theo danh sách hôm nay.
3. **Look-ahead — dùng dữ liệu tương lai.** Các dạng tinh vi: dùng TVL hiện tại để "dự báo" FDV tại thời điểm ra mắt trong quá khứ; dùng phân loại ngành/bộ lọc của hôm nay cho dữ liệu quá khứ; chuẩn hóa (z-score, trung vị nhóm) tính trên toàn bộ dữ liệu gồm cả phần test; dùng giá/FDV đã biết của chính giao thức đích khi chọn mô hình. Test phát hiện thực dụng: cắt dữ liệu tại một mốc D, dựng lại toàn bộ feature chỉ từ dữ liệu trước D — giá trị nào thay đổi so với bản dựng đầy đủ là có rò rỉ.
4. **Chia train/test ngẫu nhiên trên dữ liệu có cấu trúc thời gian.** Random split trộn quá khứ–tương lai và để cùng một giao thức xuất hiện ở cả hai phía; phải chia theo thời gian (time-split) hoặc theo thực thể (LOO theo giao thức), và với chuỗi thời gian thì dùng walk-forward/expanding window thay vì k-fold xáo trộn.
5. **Tin một con số điểm, giấu phân tán.** Báo "đáng giá $X" mà không có khoảng P10–P90 hay sai số nhân ngoài mẫu. Với dữ liệu DeFi, sai số ×3–×5 là bình thường; mô hình không tự khai độ lệch của mình sẽ bị người rành việc bác ngay.
6. **Nhầm lẫn các khái niệm vốn hóa.** Trộn FDV (tính trên tổng cung) với market cap lưu hành; bỏ qua lịch unlock/vesting (token "đáng giá" theo FDV nhưng phần lớn cung bị khóa và sẽ xả); lấy FDV do indexer tự suy ra từ supply ước đoán mà không kiểm chứng.
7. **Dùng TVL thô mà không hỏi chất lượng TVL.** TVL có thể gồm double-counting (token phái sinh được đếm hai lần), vốn thuê ngắn hạn chạy theo incentive, hoặc vòng lặp vay–gửi trong cùng hệ sinh thái. Không phân tách các lớp này thì hai giao thức cùng TVL nhưng chất lượng vốn khác hẳn nhau bị định giá như nhau.
8. **Fit một chế độ thị trường, áp cho chế độ khác.** Hệ số nhân TVL nở ra trong bull market và co lại trong bear market. Mô hình fit trên dữ liệu 2021 rồi áp năm 2022 (hoặc ngược lại) lệch hệ thống theo cùng một chiều cho mọi dự báo — LOO không bắt được lỗi này, chỉ time-split qua biên chế độ mới thấy.
9. **Multiple testing không khai báo.** Thử 20 biến thể mô hình, báo cáo biến thể đẹp nhất như thể là mô hình duy nhất đã thử. Số liệu "thắng baseline ×1,17" sau 20 lần thử có thể chỉ là nhiễu (vấn đề deflated Sharpe trong kiểm chứng chiến lược). Cần ghi lại số biến thể đã thử và hạ ngưỡng tin cậy tương ứng.
10. **Lấy tín hiệu nhu cầu bị sybil thổi phồng làm neo định giá.** Ví dụ kinh điển từ các phân tích pre-TGE: public sale "vượt đăng ký 27,8 lần" hàm ý FDV hàng chục tỷ — nhưng nhu cầu đó phần lớn là tài khoản sybil săn phân bổ, không phải nhu cầu giá thật. Mọi neo định giá dựa trên hành vi có thể bị farm đều phải bị chiết khấu mạnh.

---

*Ghi chú cuối: tài liệu này phục vụ quyết định phương pháp nội bộ (giữ/cải tiến mô hình sau khi có kết quả chấm, và các bài tương tự trong tương lai). Mọi con số về giới hạn API nên được kiểm tra lại tại docs chính thức trước khi xây pipeline thật, vì các API miễn phí thay đổi điều kiện không báo trước.*
