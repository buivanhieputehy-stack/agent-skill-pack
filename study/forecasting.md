# Brief: Phương pháp dự báo cho các bài thi forecast trên make.fun

*Mục đích: kho kiến thức dùng chung cho mọi bài thi dự báo ngắn hạn của đội — đua giá BTC, đua bot giao dịch live 24h, dự báo CCU Twitch ngày launch GTA VI, xếp hạng top movers (cổ phiếu/Polymarket). Bài học rút từ mã nguồn và tài liệu công khai trên GitHub; chỉ lấy nguyên lý và kỹ thuật, không sao chép code.*

## 1. Nguồn đã nghiên cứu

| Nguồn | License | Đã đọc gì |
|---|---|---|
| **Nixtla/statsforecast** (clone, ~156MB) | Apache-2.0 | `python/statsforecast/models.py`: họ mô hình Naive, SeasonalNaive, RandomWalkWithDrift, HistoricAverage, AutoARIMA, AutoETS, AutoTheta (STM/OTM/DSTM/DOTM), AutoCES, MSTL, ADIDA/IMAPA/Croston, GARCH/ARCH; cơ chế khoảng tin cậy conformal (`ConformalIntervals`, `ConformalSeasonalPool`); README và trang benchmarks |
| **Nixtla/neuralforecast** (đọc docs/README, không clone) | Apache-2.0 | Họ mô hình neural (NBEATS/NHITS/DeepAR/TFT…), quantile loss và distribution loss cho dự báo xác suất, di sản ES-RNN của nhà vô địch M4 |
| **facebook/prophet** (clone, ~51MB) | MIT | `forecaster.py` (xu hướng piecewise + mùa Fourier + mô phỏng bất định xu hướng), `diagnostics.py` (cross-validation rolling-origin với bộ ba initial/horizon/cutoff) |
| **properscoring/properscoring** (The Climate Corporation, clone) | Apache-2.0 | README + `_crps.py`, `_brier.py`: CRPS (dạng gaussian/quadrature/ensemble), Brier score, threshold-weighted scores; định nghĩa "strictly proper" |
| **Mykola-Quant/retail-crypto-alpha** (clone) | MIT | `research_report.md` + khung backtest trung thực: nghiên cứu kết quả âm có kỷ luật trên ~18,8 triệu tick BTC, chi phí vòng 0,13%, kiểm soát multiple-testing |
| **elianengelberg/Trader-IA** (clone; không thấy file LICENSE ở gốc repo — chỉ đọc tham khảo) | — | `docs/RESEARCH_CRYPTO_METHODS.md`: bảng tổng hợp bằng chứng về momentum, vol targeting, Kelly, kèm trích dẫn Liu & Tsyvinski (RFS 2021), BIS WP 1087, Bloomberg Crypto Insights |
| **EulerLft/Twitch-Engagement-Data-Analysis** (đọc qua web) | — | Phân tích ~300k bản ghi Twitch: chu kỳ viewership theo giờ UTC của toàn nền tảng |
| Số liệu launch công khai (Streams Charts / TwitchTracker / SteamDB qua nguồn thứ cấp) | — | Đường cong CCU ngày launch của Phantom Blade Zero, Arc Raiders, New World, Lost Ark — hình dạng spike → decay và hiệu ứng cuối tuần |

## 2. Bài học mạnh nhất, xếp theo tác động kỳ vọng lên điểm số

### Bài học 1 — Đọc hàm chấm điểm trước, chọn mô hình sau; khi chấm bằng proper scoring rule thì hiệu chuẩn (calibration) quan trọng hơn độ chính xác điểm

Các hàm chấm "strictly proper" (log score, CRPS, Brier, pinball/quantile loss) có tính chất toán học: điểm kỳ vọng tối ưu đạt được khi dự báo đúng phân phối thật mà mình tin — không thể "ăn gian" bằng cách bóp méo dự báo (đây là lý do properscoring nhấn mạnh tính proper). Hệ quả thực hành rất cụ thể:

- **Log score phạt tự tin sai cực nặng.** Gán xác suất ~0 cho một kết quả vẫn có thể xảy ra mà nó lại xảy ra thì điểm sụp đổ (về −∞ trong lý thuyết). Không bao giờ xuất xác suất 0% hay 100%; kẹp xác suất trong khoảng an toàn (ví dụ 2–98%, chặt hơn khi bằng chứng yếu).
- **Luôn "co" (shrink) về phân phối nền.** Trộn phân phối của mô hình với climatology/base rate theo trọng số 10–30% (trọng số học bằng backtest). Đây là cách rẻ nhất để mua bảo hiểm đuôi.
- **Đuôi béo thay vì đuôi chuẩn.** Với giá tài sản và viewership, dùng phân phối t hoặc bootstrap thực nghiệm thay cho normal; khoảng tin cậy kiểu normal gần như luôn hẹp hơn thực tế.
- **CRPS là MAE tổng quát hoá** — nếu bài chấm CRPS, tối ưu trực tiếp CRPS trên backtest thay vì tối ưu RMSE rồi hy vọng.

### Bài học 2 — Ở horizon ngắn, baseline đơn giản + tổ hợp (ensemble) là chuẩn vàng; mô hình phức tạp phải tự chứng minh

Đây là kết luận lặp lại qua ba kỳ M-Competition:

- **M3:** phương pháp Theta thắng chung cuộc. Theta = khử mùa, rồi trung bình hai đường cong cực đoan: một đường tuyến tính (θ=0, bắt xu hướng dài hạn) và một đường SES (θ=2, bắt mức gần đây). Đơn giản + kết hợp thắng các mô hình phức tạp.
- **M4 (100.000 chuỗi):** vô địch là mô hình lai ES–RNN (thống kê + học máy); hạng nhì là FFORMA — học cách *chọn và trọng số các mô hình con theo đặc trưng chuỗi*. ML thuần tuý nhìn chung thua thống kê cổ điển. Gần như mọi bài top đều là tổ hợp, và **xu hướng damped (trend bị hãm)** xuất hiện khắp nơi trong nhóm dẫn đầu.
- **M5 (bán lẻ Walmart, chấm phân vị):** nhóm thắng dùng mô hình toàn cục (global model học chéo nhiều chuỗi — cross-learning), gradient boosting, và tổ hợp nhiều seed/biến thể. Khi dữ liệu của một chuỗi ít, học từ các chuỗi anh em tốt hơn fit riêng.

Quy trình thực hành rút ra (đúng kho mô hình trong statsforecast): luôn chạy sẵn **Naive, SeasonalNaive, RandomWalkWithDrift, SES/ETS có damped trend, Theta/AutoTheta, AutoARIMA, AutoCES**, đánh giá bằng walk-forward, rồi lấy **trung vị hoặc trung bình có trọng số theo hiệu năng kiểm chứng** làm dự báo chính. Chỉ dùng mô hình nặng (neural như NHITS/NBEATS, boosting) khi nó thắng tổ hợp baseline này trên kiểm chứng nghiêm ngặt — ở horizon phút/giờ với ít dữ liệu, điều đó hiếm khi xảy ra.

### Bài học 3 — Độ không chắc chắn phải được định lượng và hiệu chuẩn, không phải trang trí

- **Conformal prediction là đường tắt đáng tin cậy nhất tới khoảng hiệu chuẩn:** lấy quantile của residual trên cửa sổ backtest gần nhất cộng/trừ vào dự báo điểm — đảm bảo độ phủ (coverage) theo danh định mà không cần giả định phân phối. statsforecast hỗ trợ việc này nguyên bản (`ConformalIntervals` gắn vào mọi mô hình; `ConformalSeasonalPool` trộn pool residual hiệu chuẩn với pool các quan sát lịch sử cùng pha mùa, có trọng số suy giảm theo độ tuổi).
- **Tự kiểm tra độ phủ:** khoảng 80% trên backtest mà chỉ phủ 60% thực tế thì phải nới hệ số trước khi nộp. Kiểm tra bằng PIT histogram hoặc tỉ lệ phủ theo từng horizon.
- **Cảnh giác với khoảng bất định "có sẵn":** khoảng của Prophet chủ yếu mô phỏng bất định của *xu hướng* (và mùa nếu bật MCMC) — trên dữ liệu tần suất cao/horizon ngắn nó thường không hiệu chuẩn. Đừng nộp khoảng mặc định của bất kỳ thư viện nào mà chưa đo độ phủ.

### Bài học 4 — Crypto ở quy mô phút–giờ: thành phần dự đoán được nhỏ hơn chi phí khoảng một bậc độ lớn; lợi thế nằm ở quản trị phơi nhiễm, không nằm ở tín hiệu

Bằng chứng mạnh nhất đến từ một nghiên cứu kết quả âm có kỷ luật (retail-crypto-alpha): với chi phí vòng thực tế ~0,13% (phí taker + trượt giá), **mọi họ tín hiệu đều chết**: order-flow momentum/absorption trên nến 1 phút, liquidation cascade theo open interest, phân kỳ CVD spot–perp (đổi dấu giữa train và test — dấu hiệu kinh điển của nhiễu), funding-rate z-score fade trên 3,5 năm dữ liệu, các pattern OHLCV phổ biến (sweep, session bias, gap fill). Biên độ di chuyển dự đoán được ở horizon 1–10 nến nhỏ hơn chi phí **7–10 lần**. Một "hiệu ứng thứ Hai" trông rất vững trên mẫu 16 tuần (và nhất quán trên cả BTC/ETH/SOL) **biến mất hoàn toàn** khi mở rộng mẫu lên 76 tuần — nhất quán đa tài sản vẫn có thể chỉ là cùng một regime.

Tổng hợp văn liệu trong Trader-IA khớp với bức tranh đó:

- **Momentum chuỗi thời gian thật sự vững ở horizon 1–4 tuần** (Liu & Tsyvinski), không phải trong ngày. Trong ngày: tự tương quan âm ở horizon 1–4 giờ (reversal có thật nhưng nhỏ, không đủ trừ phí); order-book imbalance chỉ dự đoán được ở quy mô giây–phút và đòi thực thi dưới giây.
- **Cái còn hoạt động là lớp phủ quản trị rủi ro:** volatility targeting (giữ vol danh mục ~20%/năm: trên BTC, max drawdown giảm từ ~−83% xuống ~−29% mà Sharpe gần như không đổi), trend filter kiểu 200 ngày (hữu ích cho tài sản có xu hướng rõ, gây hại cho tài sản sideway), trailing stop hiệu chuẩn theo ATR/vol, và sizing theo **Kelly phân đoạn** (nửa Kelly giữ ~75% tăng trưởng với ~nửa drawdown; với crypto, 1/4 Kelly là mức khuyên dùng vì ước lượng edge rất nhiễu).
- **Cổng chi phí (cost-aware threshold):** chỉ giao dịch khi edge đo được vượt chi phí vòng nhân hệ số an toàn 2–3. "Không giao dịch" là một vị thế hợp lệ và thường là vị thế tốt nhất trong 24h.

### Bài học 5 — Đường cong sự kiện launch có hình dạng lặp lại; hãy neo vào analogues thay vì vẽ tay

Từ dữ liệu launch công khai (Steam CCU và Twitch):

- **Spike ngay khi unlock:** tựa game lớn đạt hàng trăm nghìn CCU trong vài giờ đầu (Phantom Blade Zero: ~595k trong vài giờ, ~724k ngay buổi tối launch).
- **Đỉnh thường rơi vào prime-time đầu tiên sau unlock** (tối EU ~18–21 UTC, tối NA ~00–04 UTC). Nếu unlock vào thứ Năm, đỉnh cuối tuần đầu tiên có thể *cao hơn* ngày launch (~+15% trong ví dụ trên) — đừng mặc định giờ đầu là đỉnh toàn cục.
- **Phân rã nhanh và có sóng:** sau đỉnh, CCU rơi sâu qua đêm (đáy thường 15–30% của đỉnh), rồi dâng lại theo sóng múi giờ ngày hôm sau. Xa hơn: mất 70–90% so với đỉnh sau 2–3 tháng là *bình thường* (Arc Raiders, New World, Lost Ark) — mẫu hình spike → decay → plateau.
- **Nền tảng cũng có chu kỳ ngày:** phân tích dữ liệu Twitch toàn cục cho thấy viewership toàn nền tảng đạt đỉnh quanh 12:00 UTC (vùng chồng lấn EU/NA) trong khi mật độ tương tác (chat/viewer) cao hơn vào buổi tối muộn — đường cong của một category phải nhân với sóng daypart này.
- **Yếu tố kéo CCU bất thường:** streamer lớn lên sóng đồng loạt lúc unlock, Twitch Drops/chiến dịch phần thưởng, và unlock lệch múi giờ (mở sớm ở NZ/Oceania). Đây là các "gai" phải cộng tay vào mô hình, không tự sinh ra từ đường cong trơn.

### Bài học 6 — Kỷ luật kiểm chứng quyết định thắng thua nhiều hơn lựa chọn mô hình

- **Walk-forward / rolling-origin** là chuẩn tối thiểu (Prophet `diagnostics.cross_validation` dùng đúng khung initial → cutoff → horizon). Tham số chỉ được fit trên phần train; tập test cuối chỉ chạm **một lần**.
- **Multiple testing:** thử ~20 cấu hình trên nhiễu thuần tuý thì kỳ vọng ~1 kết quả |t| > 2 giả. Đếm số cấu hình đã thử và trừ hao tương ứng; không "cứu" một tín hiệu chết bằng cách lật dấu của nó.
- **Cỡ mẫu tối thiểu** cho mỗi kết luận (nghiên cứu crypto ở trên dùng n ≥ 30 cho mỗi ô) và kiểm tra "cao nguyên tham số" (plateau): chọn cấu hình mà các giá trị lân cận cũng tốt, không chọn đỉnh nhọn.
- **Hiệu ứng lịch/mùa giả** là bẫy kinh điển: mẫu ngắn luôn đẻ ra "ngày thứ X thần thánh". Mùa vụ chỉ đáng tin khi có cơ chế và đủ nhiều chu kỳ.

## 3. Công thức (recipe) cho từng loại bài thi

### 3.1 Dự báo đường giá (BTC race/forecast theo giờ–ngày; câu hỏi giá kiểu Polymarket)

1. **Điểm neo:** ở horizon giờ–ngày, dự báo điểm tốt nhất thường là giá hiện tại (random walk) cộng drift rất nhỏ đã co về 0. Dùng **trung vị** của phân phối dự báo làm điểm chính, không dùng trung bình (đuôi béo kéo trung bình đi xa).
2. **Xây phân phối:** bootstrap return lịch sử theo block (khối 4–24h để giữ cụm biến động — volatility clustering) từ các cửa sổ có regime vol tương tự (cùng giờ trong ngày/tuần, vol thực tế gần đây tương đương). Hoặc xấp xỉ bằng phân phối t với σ theo mô hình vol đơn giản kiểu HAR/GARCH (vol ngày mai ≈ trung bình có trọng số của vol ngày qua + tuần qua + tháng qua; statsforecast có sẵn GARCH).
3. **Trộn bảo hiểm:** trộn 10–20% phân phối dài hạn (mọi regime) vào phân phối chính để tránh đuôi quá mỏng.
4. **Xuất phân vị/khoảng:** lấy phân vị từ mẫu bootstrap; conformal hoá bằng residual walk-forward (nới/thu khoảng để đạt coverage mục tiêu trên backtest). Kiểm tra độ phủ theo từng horizon trước khi nộp.
5. **Câu hỏi xác suất ("giá > X vào thời điểm Y?"):** xác suất = CDF của phân phối trên tại X, sau đó hiệu chuẩn (Platt/isotonic trên backtest) và kẹp trong [2%, 98%]. Nếu thị trường Polymarket có giá sẵn, đó là một "dự báo viên" mạnh — chỉ lệch khỏi giá thị trường khi có lý do cụ thể và lệch ít.

### 3.2 Đua bot giao dịch live 24h (chấm theo PnL)

Mục tiêu đúng: tối đa hoá PnL kỳ vọng **sau chi phí** trong đúng 24h, với số lệnh ít và drawdown bị chặn — vì bằng chứng cho thấy tín hiệu phút–giờ gần như không có edge sau chi phí, bot thắng bằng cách *không thua phí và không cháy tài khoản*.

1. **Lớp lọc regime (tide):** chỉ mở lệnh thuận xu hướng khung lớn (ví dụ xu hướng 4h và 1 ngày đồng thuận, đo bằng return chuẩn hoá theo vol của chính nó). Đứng ngoài hoàn toàn khi thị trường dẹp (biên độ hẹp + vol thấp): đó là vùng SMA-crossover bị bào mòn bởi phí — lỗi chính của bot SMA đầu tiên của đội.
2. **Tín hiệu vào lệnh tiết kiệm:** breakout khỏi biên tích luỹ kèm vol tăng, hoặc pullback về VWAP/EMA trong xu hướng đã xác nhận. Ngưỡng kích hoạt phải lớn hơn chi phí vòng × 2–3. Giới hạn cứng số lệnh/ngày (ví dụ ≤ 6–10 lệnh) — ngân sách lệnh là ràng buộc thiết kế, không phải hệ quả.
3. **Sizing:** theo vol targeting — khối lượng tỉ lệ nghịch với vol thực tế gần nhất; rủi ro mỗi lệnh tương đương 1/4 Kelly hoặc cố định 0,25–0,5% vốn. Không tăng khối lượng khi đang thua (không martingale).
4. **Thoát lệnh và bảo toàn:** stop theo bội số ATR; trailing stop khi đã lãi ≥ 1R; **kill-switch drawdown** (lỗ trong ngày chạm ~3–5% vốn thì dừng giao dịch — bảo toàn thứ hạng quan trọng hơn gỡ gạc); **flatten toàn bộ trước giờ đóng cửa đua** để không bị thanh lý ở giá xấu.
5. **Tránh khung giờ xấu:** spread cuối tuần/rạng sáng rộng gấp đôi bình thường và volume thấp hơn 20–40% — hoặc đứng ngoài, hoặc nới ngưỡng vào lệnh tương ứng.
6. **Kiểm chứng trước khi đua:** backtest walk-forward trên *nhiều* cửa sổ 24h khác nhau (không chỉ tuần gần nhất), trừ chi phí đúng mức sàn mô phỏng dùng, và chọn vùng cao nguyên tham số. Một cấu hình chỉ lãi trên một cửa sổ duy nhất là cấu hình đã overfit.

### 3.3 Dự báo CCU Twitch theo giờ cho ngày launch (GTA VI)

1. **Neo mức đỉnh từ analogues:** thu thập đỉnh CCU 24h đầu của các launch tương đương (GTA V/RDR2 trên Twitch, các launch kỷ lục gần đây) từ nguồn công khai (Streams Charts/TwitchTracker). GTA VI thuộc nhóm ngoại lệ quy mô lớn — lấy phân vị cao của analogues làm neo nhưng giữ khoảng bất định rộng, và ghi rõ giả định.
2. **Hình dạng chuẩn hoá (dùng chung cho mọi launch):** ramp 0–2h sau unlock lên nhanh (streamer lớn lên sóng đồng loạt) → đỉnh tại prime-time đầu tiên (nếu unlock gần prime-time NA: đỉnh ở giờ ~2–5) → decay sâu qua đêm xuống 15–30% đỉnh → sóng thứ hai ở prime-time tiếp theo, cao ~60–80% đỉnh nếu vẫn trong 24h đầu. Nhân thêm hàm daypart theo UTC của nền tảng.
3. **Cộng "gai" thủ công:** Twitch Drops, sự kiện streamer được tài trợ, unlock sớm theo múi giờ — mỗi yếu tố là một hệ số nhân có ghi chú, không giấu trong đường cong.
4. **Làm phẳng đỉnh:** rủi ro lớn nhất là sai *thời điểm* đỉnh ±2h. Thay vì đặt một đỉnh nhọn vào đúng một giờ, hãy để 2–3 giờ quanh đỉnh cùng ở mức cao (85–100% đỉnh) — sai số theo giờ sẽ êm hơn nhiều nếu chấm theo từng giờ.
5. **Chọn trung vị hình học khi chấm theo sai số tương đối/log:** với đại lượng dao động theo bội số, dự báo "giữa theo log" thắng dự báo trung bình số học.
6. **Phân biệt CCU category với CCU của streamer lớn nhất** — bài thi hỏi tổng category; một streamer 500k viewer không có nghĩa category chỉ có 500k.

### 3.4 Xếp hạng top-N movers (cổ phiếu / token / thị trường Polymarket)

1. **Đổi khung bài toán:** đây là bài toán *xếp hạng* — tối ưu xác suất lọt top-N, không phải dự báo mức tăng. Một mã tăng chắc chắn 3% thua một mã có 20% cơ hội tăng 30% nếu chỉ top-N mới có điểm.
2. **Đặc trưng mạnh nhất (theo thứ tự):** biến động riêng (idiosyncratic vol) gần đây — |biến động| lớn là điều kiện cần của mover; khối lượng bất thường so với trung bình; catalyst theo lịch (earnings, quyết định FDA, mở khoá token, đáo hạn); vốn hoá nhỏ/thanh khoản mỏng (cùng một lực cầu → % biến động lớn); lịch sử "đã từng là mover" (mover có xu hướng lặp lại); động lượng ngắn hạn 1–5 ngày.
3. **Chấm điểm ứng viên:** logistic regression/GBM nhẹ trên các đặc trưng trên nếu có dữ liệu lịch sử top-N; nếu không, cộng điểm có trọng số tay theo đúng thứ tự ưu tiên trên. Chọn top-N theo xác suất lọt top.
4. **Đa dạng hoá có chủ đích:** tránh cả danh sách cùng một ngành/sự kiện (tương quan làm cả danh sách cùng trượt); chừa 1–2 suất cho ứng viên vol cực cao dù xác suất từng mã thấp — phân phối kết quả của bài toán này nằm ở đuôi.
5. **Nếu bài chấm xác suất từng mã:** base rate lọt top-N của một mã ngẫu nhiên rất thấp; hiệu chuẩn như mục 3.1 và không gán xác suất cao đồng loạt cho nhiều mã.

## 4. Bẫy và failure modes phổ biến

1. **Overfit backtest / data snooping:** tinh chỉnh đến khi backtest đẹp là cách chắc chắn nhất để thua live. Triệu chứng: cấu hình thắng chỉ ở một cửa sổ, một tài sản, một bộ tham số nhọn. Phòng: walk-forward, plateau tham số, test chạm một lần.
2. **Quên chi phí trong bài bot:** gross PnL dương, net PnL âm. Mọi con số phải là *sau* phí + spread + trượt giá; số lệnh càng nhiều, rò rỉ càng lớn.
3. **Tự tin thái quá dưới log score:** xác suất 0%/100% hoặc khoảng tin cậy quá hẹp — một sự kiện "không thể xảy ra" xảy ra là đủ xoá mọi điểm tích luỹ. Luôn kẹp xác suất và trộn phân phối nền.
4. **Sai metric khi tự đánh giá:** tối ưu RMSE trong khi bài chấm CRPS/pinball/log score. Luôn tự chấm bằng đúng hàm điểm của cuộc thi.
5. **Look-ahead vô hình:** dùng giá đóng cửa chưa hình thành, dùng bảng xếp hạng/đỉnh CCU "đã biết sau này" khi chọn analogues, fit tham số trên toàn mẫu rồi "backtest" trên chính mẫu đó.
6. **Survivorship khi chọn analogues:** chỉ nhớ các launch thành công (GTA, Wukong) mà quên các launch xịt — neo đỉnh bị thổi phồng. Lấy mẫu analogues theo tiêu chí cố định trước, gồm cả case trung bình.
7. **Mùa vụ giả ở tần suất cao:** áp Prophet/mô hình mùa cho chuỗi phút–giờ ít dữ liệu sẽ "phát hiện" mùa không tồn tại (xem bài học 6 — hiệu ứng thứ Hai). Horizon càng ngắn, càng phải nghi ngờ mùa vụ.
8. **Vẽ tay đường cong launch:** đỉnh nhọn đặt sai giờ, quên sóng múi giờ, quên đáy qua đêm. Dùng mẫu hình chuẩn hoá + analogues (mục 3.3) thay vì cảm tính.
9. **Nhầm lẫn cấp độ tổng hợp:** CCU một kênh ≠ CCU category; PnL một lệnh thắng ≠ expectancy dương; một backtest lãi ≠ một chiến lược có edge.
10. **Đuổi theo nhiễu trong lúc đua live:** sửa bot giữa cuộc đua vì vài lệnh thua đầu là overfit theo thời gian thực. Chỉ kill-switch và flatten theo kế hoạch được phép can thiệp.

## 5. Checklist nhanh trước khi nộp bất kỳ bài forecast nào

- [ ] Đã đọc đúng hàm chấm điểm của bài (điểm / phân vị / xác suất / PnL / xếp hạng) và tự chấm thử bằng đúng hàm đó.
- [ ] Đã chạy tổ hợp baseline đơn giản (Naive / SeasonalNaive / RWD / Theta / ETS damped) và dự báo chính không thua tổ hợp này trên walk-forward.
- [ ] Phân phối dự báo đã trộn 10–30% phân phối nền; xác suất đã kẹp trong biên an toàn; đuôi đủ béo.
- [ ] Độ phủ của khoảng/phân vị đã đo trên backtest và khớp danh định (hoặc đã conformal hoá).
- [ ] Mọi con số giao dịch đều là sau chi phí; số lệnh và drawdown tối đa đã có giới hạn cứng (với bài bot).
- [ ] Đường cong sự kiện đã neo bằng analogues chọn theo tiêu chí cố định, đỉnh đã làm phẳng ±2h, đã cộng gai Drops/sự kiện (với bài viewership).
- [ ] Test cuối chỉ chạm một lần; số cấu hình đã thử được ghi lại để trừ hao niềm tin.
