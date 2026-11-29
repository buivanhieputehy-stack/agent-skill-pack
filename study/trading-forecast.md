# Bot giao dịch ngắn hạn & chiến lược dự báo — bản rút kinh nghiệm cho race 24h và forecast trên make.fun

*Mục đích: làm kho kiến thức đứng (standing knowledge base) cho mọi instance mới của BTC race 24h và các cuộc thi forecast trên make.fun. Bot đầu tiên của đội — "TORA Steady Climb" (mua khi giá trên SMA-12, bán khi giá rơi 5% từ đỉnh) — đã qualify với dev PnL +$2,61; race live xếp hạng thuần theo PnL 24h. Tài liệu này rút nguyên lý từ code thật trên GitHub để các bản sau tốt hơn baseline đó một cách có kỷ luật, **không phải tư vấn đầu tư**. Chỉ rút nguyên lý và công thức chuẩn của chỉ báo — không sao chép code từ bất kỳ nguồn nào.*

*Ngày viết: 17/11/2026.*

---

## 1. Nguồn đã học

### Repo đã clone nông (shallow, `--depth 1`) vào `~/workspace/study/repos/trading/`, tổng ~105 MB — đã đọc code lõi, không chỉ README

| Repo | License | Đã đọc gì trong code/docs lõi |
|---|---|---|
| `freqtrade/freqtrade` | GPL-3.0 | Docs và logic về `backtesting` (phí tính 2 lần, fill giả định không slippage), `hyperopt` (tối ưu bằng Optuna/NSGA-III, cảnh báo precision gây overfit), `lookahead-analysis` (test phát hiện look-ahead bằng cách chạy lại backtest trên dữ liệu cắt ngắn và so tín hiệu), `recursive-analysis` (chỉ báo đệ quy như EMA thay đổi giá trị theo số nến khởi động), `stoploss` (static / trailing / trailing chỉ sau offset / custom), `protections` (CooldownPeriod, StoplossGuard, MaxDrawdown, LowProfitPairs), `strategy-callbacks` (custom_stoploss theo ATR/thời gian, custom_exit theo thời lượng lệnh), và FreqAI (train_period / backtest_period — retrain trượt theo thời gian). |
| `freqtrade/freqtrade-strategies` | GPL-3.0 | Bộ sưu tập chiến lược mẫu: họ Strategy001–005 (EMA/RSI/MACD/Stochastic/SAR kết hợp nhiều điều kiện), MultiMa, Supertrend (3 lớp Supertrend đồng thuận), BbandRsi (mean-reversion), Scalp / SmoothScalp (scalp 1m, ROI 1%), BinHV27/45 (bắt đáy theo độ rộng Bollinger trên 1m), ADXMomentum, ClucMay72018, TrendRiderStrategy (file đáng học nhất cho race 24h — xem mục 2 và 4), FixedRiskRewardLoss (custom stoploss theo ATR + break-even + risk:reward cố định), CustomStoplossWithPSAR, BreakEven, DoesNothingStrategy (bot không làm gì — nhắc rằng "phẳng" cũng là một chiến lược). |
| `kernc/backtesting.py` | AGPL-3.0 | Engine backtest event-driven: mô hình `commission` (cố định + tương đối, trừ **cả lúc mở và lúc đóng**), `spread`, `margin`/leverage, `trade_on_close` (điểm cổ điển gây lệch 1 nến), `exclusive_orders` / `hedging`; optimizer `optimize()` theo grid ngẫu nhiên và SAMBO; module thống kê `_stats.py` tính Sharpe, Sortino, Calmar, max/avg drawdown, profit factor, expectancy, SQN và Kelly criterion từ chính đường equity — là checklist số liệu nên in ra cho mọi backtest. |
| `mementum/backtrader` | GPL-3.0 | Định nghĩa gốc của các chỉ báo trong thư mục `indicators/` (SMA, EMA, RSI của Wilder, MACD, Bollinger, ATR/True Range, Directional Movement/ADX, Stochastic, CCI, PSAR...) kèm công thức trong docstring; thư mục `analyzers/` (SharpeRatio, DrawDown, TradeAnalyzer, Calmar, SQN) — dùng để đối chiếu "chỉ báo đó thực sự tính cái gì" thay vì đoán theo tên. |
| `TA-Lib/ta-lib-python` | BSD 2-Clause | Wrapper của thư viện C TA-Lib — "chuẩn tham chiếu" của ngành với 200+ chỉ báo + nhận dạng mẫu nến. Giá trị học được: danh mục hàm được nhóm theo họ (overlap studies, momentum, volatility, volume, cycle...) và cảnh báo thực tế — cùng một tên chỉ báo ở hai thư viện có thể khác cách làm trơn (smoothing) nên số liệu không hoán đổi được. |
| `whittlem/pycryptobot` | Apache-2.0 | Bot BTC/ETH chạy thật kiểu "đơn giản có kỷ luật": tín hiệu mua mặc định đòi **cả hai** điều kiện EMA-12 cắt trên EMA-26 **và** MACD trên signal (không phải một trong hai), trailing buy / trailing sell, và cơ chế prevent-loss (kích hoạt khi margin chạm ngưỡng, bán khi margin rơi tiếp qua ngưỡng thứ hai). Đọc `models/Strategy.py` và controller để thấy cách một bot production tách tín hiệu / trailing / prevent-loss thành ba lớp riêng. |

### Cách đọc

Mỗi chiến lược mẫu đều được đọc ở ba lớp: (1) `populate_indicators` — nó tính chỉ báo nào, trên timeframe nào; (2) entry/exit — trigger là gì, guard (điều kiện chặn) là gì; (3) lớp tiền — `minimal_roi`, `stoploss`, `trailing_*`, `protections` đặt ở đâu. Bài học lớn nhất từ việc đọc theo lớp này: **trong hầu hết file mẫu, lớp (3) mới là thứ quyết định lãi/lỗ, lớp (2) chỉ quyết định lúc vào.** Nhiều file có entry rất cầu kỳ nhưng stoploss cố định −10% hoặc −25% copy từ template — đó là dấu hiệu tác giả chưa hề tối ưu lớp tiền.

---

## 2. Các chỉ báo chuẩn thực sự tính cái gì (để không dùng sai)

Định nghĩa dưới đây là công thức chuẩn của ngành (Wilder, Appel, Bollinger...) như được cài đặt trong backtrader/TA-Lib — không phải code của repo nào.

| Chỉ báo | Thực sự tính gì | Hệ quả khi dùng cho race 24h |
|---|---|---|
| **SMA-n** | Trung bình cộng đều nhau của n giá đóng cửa gần nhất. Mọi nến trọng số bằng nhau, nến rơi khỏi cửa sổ là mất hẳn. | Trễ và "giật bậc thang" khi một nến cũ rơi ra. SMA-12 trên nến 1h chỉ nhìn 12 giờ — trong race 24h nó là chỉ báo *rất* ngắn, whipsaw (cắt lên/xuống liên tục) trong thị trường đi ngang là hành vi mặc định, không phải lỗi. |
| **EMA-n** | Trung bình có trọng số mũ: giá mới nhất nặng nhất, hệ số làm trơn α = 2/(n+1), giá trị hôm nay = α·giá + (1−α)·EMA trước. Là công thức **đệ quy** — giá trị phụ thuộc vào điểm khởi đầu tính. | Phản ứng nhanh hơn SMA cùng kỳ, nhưng vì đệ quy nên cần đủ nến "khởi động" (freqtrade gọi là `startup_candle_count`; tài liệu recursive-analysis cho thấy RSI/EMA tính trên 20 nến có thể lệch vài % so với tính trên 500 nến). Bot live chỉ có cửa sổ dữ liệu giới hạn mà backtest có toàn bộ lịch sử → hai bên có thể cho tín hiệu khác nhau ở đầu phiên. |
| **RSI-14 (Wilder)** | 100 − 100/(1 + RS), với RS = trung bình tăng đã làm trơn kiểu Wilder / trung bình giảm đã làm trơn, trên 14 kỳ. Đo *tốc độ và độ lớn tương đối của các nhịp tăng so với giảm gần đây*, thang 0–100. | RSI **không** đo "giá rẻ/đắt". Trong trend tăng mạnh RSI có thể ở trên 70 nhiều giờ liền — bán chỉ vì RSI > 70 trong trend là bán vào sức mạnh. Ngưỡng 30/70 là quy ước từ thị trường hàng hóa thập niên 1970, không phải hằng số vật lý của BTC. |
| **MACD (12,26,9)** | Đường MACD = EMA-12 − EMA-26; đường signal = EMA-9 của chính đường MACD; histogram = MACD − signal. | Là hiệu của hai EMA nên nó là chỉ báo trend/momentum *trễ kép*: ở timeframe ngắn, lúc histogram đổi dấu thì phần lớn nhịp đã đi qua. Hữu ích nhất ở vai trò *xác nhận* (histogram đang tăng/giảm) chứ không phải trigger đơn độc. Tín hiệu period = 1 sẽ gây look-ahead trong một số cài đặt (freqtrade nêu đích danh trường hợp này). |
| **Bollinger Bands (20, 2σ)** | Dải giữa = SMA-20; dải trên/dưới = giữa ± 2 độ lệch chuẩn của 20 kỳ. Độ rộng dải = thước đo biến động đã thực hiện. | Giá chạm dải dưới **không** tự nó nghĩa là "sắp bật" — trong trend giảm mạnh giá "đi bộ dọc dải dưới" nhiều nến. Giá trị bền nhất của BB cho race ngắn là **độ rộng** (bandwidth): dải co hẹp bất thường (squeeze) báo biến động sắp nở ra, dải đang nở báo đang có trend/breakout — tức là BB là máy đo *chế độ* trước khi là máy sinh tín hiệu. |
| **ATR-14** | Trung bình (làm trơn Wilder) của True Range: max của (high−low, \|high − close trước\|, \|low − close trước\|) — bắt cả gap qua đêm/giữa nến. Đơn vị là *giá*, phải chia cho giá mới thành %. | Đây là thước đo biến động trung thực nhất để đặt khoảng cách stop và cỡ vị thế. Nhận xét ghi ngay trong TrendRider: crypto dao động 2–4% mỗi giờ, nên stop cố định theo % sẽ lúc thì quá chật (bị quét bởi nhiễu thường) lúc thì quá rộng. Mọi ngưỡng % cố định trong bot nên được đặt câu hỏi "bằng bao nhiêu ATR hiện tại?" |
| **ADX-14 / +DI / −DI** | Từ Directional Movement của Wilder: +DI/−DI đo sức di chuyển lên/xuống đã làm trơn chia cho ATR; ADX là trung bình đã làm trơn của DX = \|+DI − −DI\| / (+DI + −DI) × 100. ADX đo *độ mạnh của trend bất kể chiều*, thang 0–100. | ADX là "guard" kinh điển trong các file mẫu: ADXMomentum và Scalp chỉ vào lệnh khi ADX > 25–30, TrendRider dùng ngưỡng ~18–25. Quy ước thực hành: < 20 ≈ không có trend (đi ngang), 20–25 ≈ trend đang hình thành, > 25 ≈ trend rõ. Dùng ADX làm *cổng* (được/không được chơi hệ trend) đúng hơn dùng nó làm trigger. |
| **Stochastic / CCI / MFI** | Stochastic: vị trí giá đóng cửa trong khoảng high–low n kỳ, dạng %K/%D đã làm trơn. CCI: độ lệch của typical price khỏi SMA của nó, chuẩn hóa bằng độ lệch tuyệt đối trung bình. MFI: RSI có trọng số khối lượng (dùng money flow thay vì chỉ giá). | Cả ba đều là oscillator có biên — cùng họ thông tin với RSI, tương quan cao với nhau. Chồng RSI + Stochastic + CCI + MFI vào một entry (như vài file mẫu làm) không phải "4 xác nhận độc lập" mà là cùng một thông tin đếm 4 lần, và là cách overfit bằng số điều kiện. |
| **Supertrend** | Dải trailing xây từ ATR: dải trên/dưới cơ bản = (high+low)/2 ± multiplier × ATR, rồi dải chỉ được phép di chuyển theo hướng có lợi (ratchet) — giá cắt qua dải đang hoạt động thì đảo chiều trạng thái up/down. | Về bản chất nó là **trailing stop có sẵn hình dạng chỉ báo**. Chiến lược Supertrend mẫu đòi 3 bộ (multiplier, period) khác nhau cùng đồng ý — ý tưởng "đồng thuận đa tham số" này tốt hơn một bộ tham số duy nhất, vì nó giảm nhạy cảm với đúng một lựa chọn tham số may mắn. |
| **OBV / volume ratio** | OBV cộng/trừ toàn bộ volume của nến tùy close tăng/giảm; volume ratio = volume hiện tại / EMA của volume. | Trong các entry của TrendRider, volume ratio > ~0,7–1,3 là guard lặp lại nhiều nhất sau ADX. Breakout không có volume đi kèm trên BTC thường là phá vỡ giả — volume là guard rẻ và khó overfit nhất trong nhóm. |

**Nguyên tắc rút ra:** một entry lành mạnh cho race 24h thường chỉ cần tối đa ba vai trò — một *máy đo chế độ* (ADX và/hoặc EMA dài và/hoặc độ rộng BB), một *trigger* (cross, pullback, breakout), một *guard khối lượng/biến động* (volume ratio, ATR). Thêm vai trò thứ tư trở đi phải chứng minh được nó mang thông tin *khác họ*, nếu không là trang trí làm tăng bậc tự do.

---

## 3. Bài học mạnh nhất, xếp theo tác động kỳ vọng lên kết quả race PnL 24h

### 1. Phân loại chế độ (regime) trước, chọn hệ chơi sau — đây là khác biệt lớn nhất so với baseline SMA-12

Baseline "giá trên SMA-12 thì mua" áp cùng một logic cho mọi trạng thái thị trường. Trong 24h, BTC thường trải qua ít nhất hai chế độ khác nhau: đoạn có trend và đoạn đi ngang dập dình. Hệ trend (theo SMA/EMA cross) kiếm tiền ở đoạn đầu và *chảy máu đều* ở đoạn sau vì whipsaw: mỗi lần cắt xuống là một lần bán lỗ nhỏ + phí. Hệ mean-reversion thì ngược lại hoàn toàn.

TrendRider — file mẫu hoàn chỉnh nhất cho bài toán gần với race — không bắt đầu bằng tín hiệu mua; nó bắt đầu bằng phân loại: giá và EMA-50 trên EMA-200 = bull, dưới = bear, ADX dưới ~20 = ranging, độ rộng BB so với trung bình 50 kỳ của chính nó để gắn cờ "biến động cao". Sáu entry khác nhau của nó đều bị *khóa sau* phân loại đó. Freqtrade tách khái niệm này thành "guards vs triggers" trong tài liệu hyperopt: guard là điều kiện như "không bao giờ vào nếu ADX < 10", trigger mới là sự kiện cắt lên. 

Hệ quả thực hành: chỉ cần thêm một cổng chế độ tử tế vào baseline (ví dụ: chỉ chơi hệ trend khi ADX đủ cao và độ dốc EMA đủ rõ; ngoài ra đứng ngoài hoặc chuyển hệ) thường cải thiện PnL 24h nhiều hơn mọi tinh chỉnh tham số SMA.

### 2. Thiết kế thoát lệnh quyết định PnL 24h nhiều hơn thiết kế vào lệnh

Race chỉ có 24 giờ: một lệnh không có cơ chế thoát theo thời gian sẽ bị "kẹt" tới giờ chốt và bị thanh lý ở giá bất lợi nhất có thể. Ba cơ chế thoát đáng giá nhất rút ra từ code mẫu:

- **Trailing stop có offset (chỉ kích hoạt sau khi đã lãi một đoạn), không phải trailing từ lúc vào.** Đặt trailing ngay từ đầu khiến stop ban đầu quá gần giá vào và bị nhiễu quét ra trước khi trend kịp chạy. Mẫu số chung của freqtrade strategies: `trailing_stop_positive_offset` khoảng +2% đến +5% mới bắt đầu siết, sau đó trail khoảng 1–3%. So với luật hiện tại của TORA ("rơi 5% từ đỉnh thì bán", áp từ đầu và cố định theo %), trailing theo ATR hoặc trailing siết dần theo thời gian giữ được nhiều hơn của nhịp tăng dài và cắt sớm hơn ở nhịp tăng ngắn.
- **Thoát theo tầng thời gian (cascading time exit).** `custom_exit` của TrendRider là ví dụ rõ nhất: sau 2h mà lệnh đã −1,5% thì cắt (luận điểm đã gãy), sau 4h mà còn đỏ thì cắt, sau 8h mà chưa đạt +0,5% thì cắt (lệnh chết, giải phóng vốn), sau 16h mà chưa đạt +1% thì cắt, 24h là hard exit. Triết lý: trong cửa sổ 24h, *vốn và thời gian đều là tài nguyên có hạn* — một lệnh nằm im 8 giờ không chỉ lãi 0 mà còn chiếm suất của cơ hội khác.
- **Đưa stop về hòa vốn (break-even) sau khi lệnh đã đi đúng hướng một khoảng bằng rủi ro ban đầu.** FixedRiskRewardLoss làm đúng việc này bằng custom stoploss: rủi ro ban đầu được tính từ ATR, khi lãi đạt 1× rủi ro thì stop được kéo lên giá vào + phí; đích take-profit đặt ở bội số rủi ro cố định (ví dụ 3,5× trong file mẫu — con số cụ thể phải tự kiểm chứng, nguyên lý mới là thứ đáng lấy). Việc này biến nhiều lệnh "suýt thắng rồi quay đầu thua" thành lệnh hòa vốn — trong bảng xếp hạng PnL, tránh một lệnh −2% có giá trị ngang kiếm thêm một lệnh +2%.

Và một cảnh báo ngược: thoát bằng `minimal_roi` dạng bảng thời gian (ví dụ {"0": 5%, "60": 1%}) rất phổ biến trong file mẫu nhưng là *bảng số được hyperopt trên quá khứ* — nó là nơi overfit trú ngụ nhiều nhất (xem mục 6).

### 3. Đứng ngoài là một vị thế có PnL kỳ vọng dương trong race

Freqtrade có hẳn một họ "protections" — cơ chế *cấm bot giao dịch* trong một khoảng sau các sự kiện xấu: CooldownPeriod (nghỉ vài nến sau khi vừa đóng lệnh, chống vào lại ngay tại cùng một nhiễu), StoplossGuard (chạm stop vài lần trong cửa sổ nhìn lại thì khóa giao dịch), MaxDrawdown (sụt vốn quá ngưỡng trong cửa sổ thì dừng), LowProfitPairs (khóa cặp giao dịch kém lãi). TrendRider cài cả ba loại đầu với ngưỡng cụ thể.

Lý do việc này *tăng* hạng trong race chứ không chỉ giảm rủi ro: bảng xếp hạng PnL 24h là cuộc thi *tương đối*. Trong một ngày thị trường xấu, phần lớn bot cố giao dịch sẽ âm; bot biết đứng ngoài giữ PnL ≈ 0 sẽ xếp trên tất cả bọn chúng mà không cần đoán đúng gì cả. DoesNothingStrategy tồn tại trong bộ sưu tập chính thức như một nhắc nhở có chủ ý về điều này. Quy tắc thực hành: sau 2–3 lệnh stop liên tiếp trong vài giờ, giả thuyết mặc định phải là "chế độ đã đổi, mình đang đọc sai thị trường" và bot phải tự khóa cho tới khi chế độ rõ lại — không phải "gỡ lại ngay".

### 4. Mọi lệnh phải qua được bài toán phí trước khi qua bài toán tín hiệu

Cả freqtrade lẫn backtesting.py đều trừ phí **hai lần** (mở và đóng); backtesting.py còn mô hình hóa `spread` tách khỏi `commission`. Hệ quả số học không tránh được: một vòng mua–bán chỉ hòa vốn khi giá di chuyển được hơn `2 × phí + spread + slippage kỳ vọng`. Các chiến lược scalp trong bộ mẫu đặt ROI mục tiêu 1% mỗi lệnh — con số đó chỉ sống được nếu tổng chi phí vòng tròn thấp hơn nhiều so với 1%; nếu môi trường race tính phí/spread cao hơn giả định, chiến lược "thắng 60% số lệnh" vẫn âm tiền.

Freqtrade cũng ghi rõ giới hạn của chính backtest của nó: lệnh được khớp *đúng giá yêu cầu* miễn là giá nằm trong khoảng high–low của nến (không slippage), và stoploss được khớp đúng giá stop kể cả khi low xuyên sâu hơn. Tức là **backtest hệ thống thiên về lạc quan ở đúng hai chỗ đau nhất của race ngắn**: khớp lệnh và stop. Mọi kết quả backtest cho race 24h phải tự trừ thêm một khoản dự phòng slippage trước khi tin.

### 5. Đặt stop và cỡ vị thế theo biến động hiện tại (ATR), không theo % cố định

"Rơi 5% từ đỉnh" của TORA là một con số % cố định áp cho mọi ngày. Vào ngày BTC biến động thấp, 5% là khoảng cách khổng lồ — bot trả lại gần như toàn bộ lãi trước khi stop chạm. Vào ngày biến động cao (nhịp dao động giờ 2–4% như TrendRider ghi chú), một cú giật 5% có thể chỉ là nhiễu và stop sẽ bán đúng đáy cục bộ. Cách làm chuẩn trong các file tốt: khoảng cách stop = bội số của ATR (ví dụ stop ban đầu ở 1,5–2,5× ATR dưới giá vào, trailing ở 1–1,5× ATR dưới đỉnh), và cỡ vị thế tỉ lệ nghịch với ATR% sao cho *số tiền rủi ro mỗi lệnh* (không phải số coin) là hằng số. Khi biến động tăng gấp đôi, vị thế giảm một nửa và stop rộng gấp đôi — rủi ro tiền mặt không đổi. Đây là "volatility harvesting" theo nghĩa thực dụng: bot tự động giao dịch nhỏ lại đúng lúc thị trường nguy hiểm và lớn hơn lúc thị trường êm.

Lưu ý phụ quan trọng cho race: nếu luật race chấm PnL trên *toàn bộ vốn danh nghĩa cố định* và không cho thay đổi cỡ vị thế, thì phần "cỡ vị thế theo ATR" chuyển thành "ngưỡng vào theo ATR" — ngày biến động quá cao thì đòi hỏi tín hiệu mạnh hơn mới vào, hoặc đứng ngoài (quay lại bài học 3).

### 6. Ít tham số, tham số nằm trên "cao nguyên" — và hyperopt là máy sản xuất overfit nếu không bị xích

Tài liệu hyperopt của freqtrade tự ghi: độ chính xác tham số thập phân bị giới hạn ở 3 chữ số vì "chính xác hơn thường cho kết quả overfit", và chạy nhiều nghìn epoch với các random state khác nhau "nhiều khả năng cho kết quả khác nhau" — tức là đỉnh tối ưu tìm được một phần là nhiễu của quá trình tìm kiếm. MultiMa và Supertrend mẫu cho thấy mặt trái: hàng chục tham số được hyperopt khớp hoàn hảo vào một giai đoạn lịch sử cụ thể.

Quy tắc chống overfit rút ra (chi tiết quy trình ở mục 5): (a) đếm bậc tự do — mỗi ngưỡng, mỗi kỳ chỉ báo, mỗi dòng trong bảng ROI là một tham số; bot race 24h lành mạnh nên có **tối đa ~5–7 tham số thật**; (b) chỉ giữ tham số mà PnL thay đổi *từ từ* khi tham số lệch ±20–30% xung quanh giá trị chọn ("cao nguyên"), loại tham số mà lệch một chút là PnL sụp ("đỉnh kim") — đỉnh kim là chữ ký của overfit; (c) không bao giờ chọn tham số trên cùng dữ liệu sẽ dùng để báo cáo kết quả.

### 7. Xác nhận đa khung thời gian và khối lượng rẻ hơn xác nhận bằng thêm oscillator

TrendRider kiểm tra trend trên khung 4h và 1d (qua informative pairs được merge với forward-fill — kỹ thuật chuẩn để không rò rỉ tương lai) trong khi thực thi trên 1h, và còn lấy BTC làm chỉ số tâm lý khi giao dịch cặp khác. Với race chỉ giao dịch BTC, tương đương thực dụng là: khung *chế độ* (ví dụ 1h hoặc 4h) quyết định "có được chơi không và chơi hệ nào", khung *thực thi* (ví dụ 5m–15m) quyết định điểm vào cụ thể. Điều này giảm mạnh số lần khung ngắn tự lừa mình trong một trend khung dài ngược chiều. Cộng thêm guard volume ratio (mục 2) — đây là hai guard có tỉ lệ "thông tin mới / bậc tự do thêm vào" tốt nhất trong toàn bộ tài liệu đã đọc.

### 8. Trong race 24h, phân phối kết quả quan trọng hơn "chiến lược tốt nhất về trung bình"

Sharpe/Sortino/Calmar và max drawdown mà backtesting.py/backtrader tính đều là thước đo *dài hạn, trung bình hóa theo thời gian* — chúng phạt biến động nói chung. Race 24h thì khác: chỉ có **một** lần tung xúc xắc 24 giờ được tính điểm, và bảng xếp hạng là thứ hạng tương đối. Hệ quả có phần ngược trực giác:

- Một chiến lược Sharpe cao nhưng PnL kỳ vọng 24h thấp và phân phối hẹp sẽ ổn định ở giữa bảng — không thua thảm, cũng gần như không bao giờ thắng.
- Chiến thắng race đòi hỏi *đuôi phải* (right tail): khả năng bắt được một nhịp trend lớn trong ngày và giữ nó bằng trailing, đồng thời đuôi trái bị cắt cụt bằng stop + protections. Tức là mục tiêu thiết kế là **phân phối lệch phải có cắt cụt bên trái**, không phải Sharpe tối đa.
- Nhưng đuôi phải không được mua bằng đòn bẩy/ngồi im chịu lỗ sâu vô hạn: vì chỉ cần một ngày ngược chiều, PnL âm sâu sẽ chôn thứ hạng. Ba bài học 2, 3, 5 chính là cơ chế cắt cụt đuôi trái để bài học 8 này an toàn.

Đây là điểm khác biệt cốt lõi giữa "bot đầu tư tốt" và "bot đua 24h tốt" — và là lý do không nên copy nguyên một chiến lược freqtrade dài hạn vào race.

---

## 4. Ba phác thảo chiến lược ứng viên (chỉ mô tả luật bằng lời, không code)

Cả ba đều giữ khung xương chung rút từ mục 3: khung chế độ riêng, tối đa ~6 tham số, stop theo ATR, thoát theo tầng thời gian, protections (nghỉ sau stop liên tiếp). Khác nhau ở *hệ chơi chính*.

### Ứng viên A — "Trend Pullback có cổng chế độ" (bản nâng cấp trực tiếp của TORA Steady Climb)

*Ý tưởng:* giữ linh hồn trend-following của baseline nhưng chỉ đu trend *đã được xác nhận*, vào ở nhịp hồi (pullback) thay vì đuổi giá, và thoát bằng trailing theo ATR thay vì % cố định.

- **Cổng chế độ (khung 1h):** chỉ xét mua khi (i) giá đóng cửa trên EMA dài (khoảng 100–200 nến 15m, hoặc EMA-50 trên khung 1h), (ii) ADX-14 trên ngưỡng trend (~20–25), (iii) độ rộng Bollinger không ở vùng squeeze cực đoan (tránh vào ngay trước khi biến động nở mà chưa rõ chiều).
- **Vào lệnh (khung 15m):** chờ một nhịp hồi — giá chạm/quay xuống gần EMA nhanh (khoảng EMA-9 đến EMA-21) hoặc RSI-14 rơi vào vùng hồi lành mạnh (khoảng 40–55, *không* phải vùng quá bán) — rồi nến xác nhận đóng cửa xanh trở lại trên EMA nhanh, với volume của nến xác nhận trên trung bình (volume ratio > ~1). Nếu giá chạy thẳng không hồi, *bỏ qua* — không đuổi.
- **Thoát:** stop ban đầu ở khoảng 2× ATR-14 (khung thực thi) dưới giá vào; khi lãi đạt ~1× rủi ro ban đầu, kéo stop về hòa vốn + phí; sau đó trailing ~1,5× ATR dưới đỉnh cao nhất kể từ khi vào; thoát theo tầng thời gian kiểu TrendRider (lệnh sau 4h còn đỏ → xét cắt; sau 8–12h không đạt lãi tối thiểu → cắt); hard exit trước giờ đóng race đủ sớm để tránh bị thanh lý ở phút cuối.
- **Không giao dịch khi:** ADX dưới ngưỡng, giá nằm giữa hai EMA dài/ngắn đan nhau (không trend), hoặc sau 2 stop liên tiếp trong 4 giờ (khóa tới khi có một nến 1h đóng cửa rõ ràng theo một chiều).
- **Vì sao kỳ vọng hơn baseline:** baseline mua *mọi* lúc giá trên SMA-12 kể cả lúc giá vừa vọt lên đỉnh nhịp (mua đắt nhất) và giữ bằng stop 5% cố định; bản A mua ở nhịp hồi (giá vào tốt hơn), chỉ mua khi trend được ADX xác nhận (bớt whipsaw), và giữ lãi bằng trailing theo biến động thực.

### Ứng viên B — "Phá vỡ squeeze / thu hoạch biến động" (volatility breakout)

*Ý tưởng:* phần lớn thời gian trong 24h BTC đi ngang tích lũy; PnL lớn của ngày thường tập trung ở 1–3 giờ biến động nở ra. Bot này *cố ý đứng ngoài gần như cả ngày* để đặt cược có kỷ luật vào đúng các giờ đó.

- **Nhận diện setup:** độ rộng Bollinger (hoặc ATR% ) co xuống dưới một phân vị thấp của chính nó trong vài chục nến gần nhất (ví dụ thuộc nhóm 20% hẹp nhất trong 100 nến) — trạng thái squeeze; đồng thời khối lượng đang cạn (volume dưới trung bình) là dấu hiệu tích lũy điển hình trong các file BinHV/Scalp đã đọc.
- **Vào lệnh:** khi một nến đóng cửa *ngoài* dải Bollinger (hoặc vượt đỉnh/đáy của khoảng đi ngang gần nhất) với volume ratio cao rõ rệt (> ~1,5) — mua theo chiều phá vỡ lên; nếu luật race cho short thì áp đối xứng, nếu không thì phá vỡ xuống = tiếp tục đứng ngoài. Chỉ lấy lần phá vỡ đầu tiên sau squeeze; phá vỡ lần hai/ba trong cùng một cụm thường đã trễ.
- **Thoát:** đây là lệnh "ăn nhịp nở" — trailing chặt hơn ứng viên A (khoảng 1–1,2× ATR dưới đỉnh) vì nhịp breakout thất bại thường quay đầu rất nhanh; stop ban đầu ở giữa khoảng squeeze (giá quay lại giữa hộp = luận điểm phá vỡ chết); giới hạn thời gian ngắn (vài giờ không đi tiếp thì thoát — breakout thật không cần nhiều giờ để chứng minh).
- **Không giao dịch khi:** phá vỡ không có volume, phá vỡ ngay vào vùng kháng cự/hỗ trợ lớn của khung 1h/4h, hoặc đã có hai breakout giả liên tiếp trong ngày (thị trường đang ở chế độ "bẫy hai đầu" — khóa bot).
- **Vì sao đáng có trong kho:** nó khai thác đúng cấu trúc PnL của race (mục 3, bài học 8) — nhiều giờ PnL = 0 có chủ ý, đổi lấy khả năng bắt trọn giờ biến động lớn nhất của ngày với đuôi trái bị cắt ngắn. Rủi ro chính là breakout giả; toàn bộ thiết kế guard (volume, đóng cửa ngoài dải, stop giữa hộp) là để trả cho rủi ro đó.

### Ứng viên C — "Hồi về trung bình có điều kiện, chỉ trong chế độ đi ngang" (mean-reversion có cổng ngược)

*Ý tưởng:* hệ đối tác của A — chỉ bật khi thị trường *thực sự* đi ngang, và tắt hoàn toàn khi có trend. Đây là họ BbandRsi cổ điển (mua khi giá dưới dải dưới + RSI quá bán, bán khi RSI quá mua) nhưng được sửa hai lỗi chết người của bản mẫu: bản mẫu không có cổng trend và stoploss −25% là không thể chấp nhận trong 24h.

- **Cổng chế độ (ngược với A):** chỉ xét lệnh khi ADX-14 **dưới** ~20, EMA dài đi ngang (độ dốc EMA-100/200 trong vài nến gần nhất gần 0), và giá đang dao động quanh EMA dài chứ không bám một phía.
- **Vào lệnh:** giá đóng cửa dưới dải Bollinger dưới (20, 2σ) *và* RSI-14 dưới vùng quá bán (~30), nhưng chỉ mua ở nến *xác nhận bật lại* đầu tiên (nến xanh đóng cửa trở vào trong dải) — không bắt dao rơi ở nến vẫn đang đóng ngoài dải và rơi tiếp. Cỡ vị thế nhỏ hơn ứng viên A (đây là hệ ăn mỏng, nhiều lệnh).
- **Thoát:** chốt lãi sớm và máy móc — tại dải giữa Bollinger (chính là SMA-20, "trung bình" mà giá được kỳ vọng hồi về) hoặc khi RSI vượt ~55–60, lấy điều kiện nào đến trước; stop ở khoảng 1–1,5× ATR dưới điểm vào (hẹp, vì luận điểm "đi ngang" bị bác bỏ ngay khi giá đi xa thêm); thời gian giữ tối đa ngắn (quá vài giờ không hồi về giữa = chế độ đã đổi, thoát bất kể lãi/lỗ).
- **Không giao dịch khi:** ADX tăng xuyên qua ngưỡng trend (tắt hệ ngay, kể cả đang có lệnh — lệnh đang mở chuyển sang quản lý bằng stop ATR), có nến biến động bất thường phá vỡ khoảng đi ngang, hoặc tin tức/giờ thanh khoản thấp theo lịch cố định đã định trước.
- **Vì sao đáng có:** trong những ngày BTC đi ngang hoàn toàn — ngày mà ứng viên A sẽ whipsaw âm và ứng viên B đứng ngoài cả ngày — đây là hệ duy nhất có PnL dương kỳ vọng. Về lâu dài, kho chiến lược mạnh nhất cho các instance race liên tiếp là *một bot hai chế độ A/C có cổng ADX chung* (B là module độc lập có thể gắn thêm), thay vì một hệ duy nhất cố thắng mọi ngày.

---

## 5. Cách kiểm chứng trên dữ liệu lịch sử mà không tự lừa mình (cho cả bot và forecast)

### 5.1. Quy trình walk-forward là chuẩn bắt buộc, không phải tùy chọn

FreqAI của freqtrade cài đặt đúng mẫu này: huấn luyện trên `train_period_days` (ví dụ 30 ngày), chấm trên `backtest_period_days` tiếp theo (ví dụ 7 ngày), rồi *trượt cửa sổ về phía trước và huấn luyện lại*. Áp cho bot luật (không phải ML) thì "huấn luyện" = chọn tham số:

1. Chia lịch sử BTC thành các đoạn liên tiếp theo thời gian, ví dụ các khối 14–30 ngày.
2. Trên khối 1 (in-sample), chọn tham số — chỉ được dùng dữ liệu khối 1.
3. *Đóng băng* tham số, chạy trên khối 2 (out-of-sample) và ghi kết quả. Không quay lại sửa tham số sau khi đã thấy khối 2.
4. Trượt đi: chọn lại (nếu muốn) trên khối 1+2, chấm trên khối 3, và cứ thế.
5. Số liệu được phép tin là **tổng hợp các đoạn out-of-sample nối lại**, không phải đoạn in-sample nào. Một chiến lược chỉ đẹp in-sample là chiến lược chưa được kiểm chứng.

Với race 24h có một biến thể đặc biệt quan trọng: đơn vị kiểm chứng phải là *từng ngày 24h riêng lẻ*. Hãy chạy bot trên ít nhất 30–60 cửa sổ 24h lịch sử không chồng chéo, và nhìn **phân phối PnL theo ngày** (trung vị, % ngày dương, ngày tệ nhất, PnL của ngày có trend so với ngày đi ngang) thay vì tổng PnL cộng dồn — tổng cộng dồn giấu được sự thật "bot thắng nhờ đúng 2 ngày may mắn".

### 5.2. Kiểm tra cao nguyên tham số (parameter plateau)

Với mỗi tham số định dùng, chạy lại out-of-sample với tham số lệch −30%, −15%, +15%, +30%. Giữ tham số nếu PnL thay đổi từ từ và cùng dấu; loại bỏ (hoặc đơn giản hóa luật để xóa tham số đó) nếu PnL đổi dấu hoặc sụp đổ. Đồng thời thử *xóa từng guard/điều kiện một*: điều kiện nào xóa đi mà kết quả out-of-sample không tệ hơn thì điều kiện đó là bậc tự do thừa — xóa vĩnh viễn.

### 5.3. Các bài kiểm tra tính toàn vẹn (lấy từ chính công cụ của freqtrade)

- **Look-ahead test kiểu lookahead-analysis:** chạy backtest trên toàn bộ dữ liệu, ghi lại thời điểm và giá trị chỉ báo tại mỗi tín hiệu; chạy lại trên dữ liệu bị cắt tại nhiều mốc khác nhau; tín hiệu/giá trị chỉ báo nào *thay đổi* khi dữ liệu tương lai bị cắt đi là đã rò rỉ tương lai. Các nguồn rò rỉ kinh điển mà tài liệu liệt kê: dùng shift âm, dùng hàm tổng hợp trên toàn bộ dataframe thay vì rolling, dùng close của nến *chưa đóng* làm điều kiện vào lệnh ở chính nến đó.
- **Recursive-indicator test:** tính chỉ báo với số nến khởi động khác nhau (ví dụ 100 / 300 / 1000) và so giá trị ở nến cuối — EMA/RSI lệch đáng kể nghĩa là bot live (ít dữ liệu khởi động) sẽ ra tín hiệu khác backtest. Khắc phục: nạp đủ nến khởi động trước khi bắt đầu và bỏ qua các tín hiệu trong vùng khởi động khi backtest.
- **Kiểm tra thứ tự nến / trade_on_close:** backtesting.py mặc định khớp lệnh ở giá *mở cửa nến sau* khi tín hiệu xuất hiện ở nến hiện tại; bật `trade_on_close` là dùng giá đóng cửa của chính nến tín hiệu — lạc quan hơn một cách hệ thống. Phải biết engine của mình đang giả định kiểu nào, và với bot tự viết cho make.fun, quy tắc an toàn là: tín hiệu tính từ nến đã đóng, lệnh khớp ở nến kế tiếp.
- **Kiểm tra chi phí:** chạy lại out-of-sample với phí + spread + slippage *tăng gấp đôi* so với giả định cơ sở. Chiến lược nào chỉ sống ở mức phí cơ sở thì không có biên an toàn — loại hoặc nới mục tiêu lãi mỗi lệnh.

### 5.4. Kỷ luật chống "thử tới khi đẹp" (multiple testing)

Ghi sổ mọi biến thể đã thử (kể cả biến thể bỏ đi). Nếu đã thử 20 biến thể và chỉ báo cáo biến thể tốt nhất, ngưỡng tin cậy phải bị hạ tương ứng — trong tài liệu kiểm chứng chiến lược đây là lý do tồn tại của các thước đo kiểu deflated Sharpe. Quy tắc thực hành cho đội: biến thể thắng phải thắng trên out-of-sample với biên độ *rõ rệt* (không phải +2% so với baseline) và thắng ở *đa số* cửa sổ 24h, không chỉ thắng tổng cộng nhờ một cửa sổ.

### 5.5. Áp dụng riêng cho cuộc thi forecast (dự báo giá trị/bảng xếp hạng tại thời điểm tương lai)

Forecast trên make.fun (dự báo một giá trị, hoặc thứ hạng/bảng xếp hạng, tại một mốc tương lai) tuân cùng kỷ luật nhưng có thêm các điểm riêng:

- **Baseline ngây thơ là đối thủ bắt buộc phải thắng:** dự báo "giá trị tương lai = giá trị hiện tại" (no-change), "biến thiên = biến thiên trung bình gần đây" (drift), và với bảng xếp hạng: "thứ hạng giữ nguyên". Mọi mô hình phức tạp không thắng được các baseline này trên kiểm chứng time-split thì vô giá trị — giống hệt bài học baseline phẳng trong định giá token.
- **Chỉ dùng thông tin có *tại thời điểm dự báo*:** chụp snapshot dữ liệu đúng mốc dự báo (point-in-time). Dùng bảng xếp hạng/giá trị đã được sửa lại sau này, hoặc dùng thành phần của leaderboard chỉ công bố sau mốc đó, đều là look-ahead dạng forecast.
- **Dự báo bằng khoảng và xác suất, không chỉ điểm:** với phân phối biến động của BTC, nộp một con số điểm kèm (trong đầu hoặc trong bài) một khoảng tin cậy suy từ sai số out-of-sample quá khứ là cách tự biết mình sai bao nhiêu. Nếu luật chấm thưởng cho độ gần, con số tối ưu để nộp thường là *trung vị* của phân phối dự báo của mình, không phải trung bình — trung bình bị kéo bởi đuôi.
- **Co về baseline (shrinkage):** dự báo cuối = w × (dự báo mô hình) + (1 − w) × (dự báo baseline), với w chọn bằng time-split quá khứ (thường w khiêm tốn 0,3–0,6 cho horizon ngắn). Đây là phiên bản forecast của nguyên lý empirical Bayes: mô hình càng ít bằng chứng ngoài mẫu, càng phải đứng gần baseline.
- **Horizon càng ngắn, quán tính càng mạnh:** ở horizon giờ/ngày, momentum và quán tính thứ hạng (leaderboard ít thay đổi trong ngắn hạn) là tín hiệu thật; mô hình "đảo chiều ngoạn mục" cần bằng chứng ngoài mẫu rất mạnh mới được tin hơn quán tính.
- **Walk-forward cho forecast:** chọn mọi hệ số (cửa sổ nhìn lại, w shrinkage, trọng số đặc trưng) chỉ trên các mốc dự báo *trước*, chấm trên mốc *sau*, trượt đi — không bao giờ chia ngẫu nhiên các mốc dự báo thành train/test, vì các mốc gần nhau có tương quan thời gian và sẽ rò rỉ.

---

## 6. Bẫy — danh sách kiểm tra trước mỗi lần nộp bài

1. **Overfit bằng hyperopt / chọn tham số trên tập chấm.** Triệu chứng: tham số có nhiều chữ số thập phân, bảng ROI/minimal_roi có nhiều bậc khớp khít lịch sử, kết quả in-sample đẹp phi lý. Phòng: mục 5.1–5.2 và 5.4. Nhớ câu của chính tài liệu freqtrade: đổi random state của hyperopt là kết quả "tốt nhất" đã đổi — đỉnh đó một phần là nhiễu.
2. **Look-ahead qua chỉ báo.** Shift âm, tổng hợp toàn cục thay vì rolling, dùng nến chưa đóng, merge dữ liệu khung lớn không forward-fill đúng cách, chuẩn hóa feature bằng thống kê toàn mẫu. Phòng: look-ahead test ở mục 5.3 — cắt tương lai và xem tín hiệu có đổi không.
3. **Look-ahead qua dữ liệu forecast.** Dùng giá trị đã hiệu chỉnh sau này, dùng thành phần leaderboard công bố muộn, fit hệ số co trên chính kỳ sẽ nộp. Phòng: snapshot point-in-time (mục 5.5).
4. **Mù phí / slippage.** Backtest khớp đúng giá, stop khớp đúng giá stop, phí chỉ tính một lần hoặc không tính. Trên lệnh scalp mục tiêu 1%, sai lầm này đủ đổi dấu PnL. Phòng: trừ phí hai chiều + spread + dự phòng slippage, và stress-test phí ×2 (mục 5.3).
5. **Chiến lược chỉ thắng ở một chế độ.** Trend system được backtest đúng giai đoạn có trend (hoặc mean-reversion đúng giai đoạn đi ngang) rồi nộp vào một ngày thuộc chế độ còn lại. Phòng: báo cáo PnL *tách theo chế độ ngày* (ngày trend / ngày ngang / ngày biến động sốc) — chiến lược nộp race phải có kịch bản không-thua-thảm ở chế độ bất lợi, nhờ cổng chế độ hoặc protections.
6. **Stop cố định theo % trong thị trường biến động thay đổi.** 5% có thể là 0,8× ATR ngày này và 3× ATR ngày khác — cùng một luật, hai chiến lược khác nhau. Phòng: diễn đạt mọi stop/ngưỡng bằng ATR (mục 3, bài học 5).
7. **Chồng oscillator cùng họ và gọi đó là "xác nhận".** RSI + Stochastic + CCI + MFI cùng đồng ý không phải 4 bằng chứng độc lập. Nó chỉ làm tăng bậc tự do và độ khớp lịch sử. Phòng: quy tắc ba vai trò ở cuối mục 2.
8. **Trailing stop kích hoạt quá sớm / stoploss quá chật so với nhiễu giờ.** Crypto dao động 2–4%/giờ; stop trong khoảng nhiễu thường sẽ bị quét liên tục — và mỗi lần quét là một lần trả phí hai chiều. Dấu hiệu: backtest có rất nhiều lệnh lỗ nhỏ gần bằng nhau ngay sau khi vào.
9. **Không có thoát theo thời gian trong bài toán có deadline.** Lệnh "đúng luận điểm nhưng quá chậm" vẫn thua trong race 24h. Mọi lệnh phải trả lời được trước khi vào: *giữ tối đa bao lâu, sau bao lâu không đạt mốc nào thì tự thú sai?* (mục 3, bài học 2).
10. **Vào lại ngay sau khi thoát (revenge / re-entry loop).** Không có cooldown, bot có thể mua–bán cùng một vùng nhiễu hàng chục lần trong ngày, mỗi lần mất phí + một ít spread — PnL chết vì nghìn vết cắt nhỏ chứ không vì một lệnh lớn. Phòng: CooldownPeriod + StoplossGuard (mục 3, bài học 3).
11. **Tin số liệu Sharpe/trung bình cho bài toán một lần tung xúc xắc.** Chiến lược "tốt trung bình" có thể có ngày tệ nhất −15% — và race chỉ chấm đúng một ngày. Phòng: nhìn phân phối PnL theo từng cửa sổ 24h, đặc biệt là phân vị xấu nhất (mục 5.1).
12. **Lệch backtest–live vì chỉ báo đệ quy và dữ liệu khởi động.** EMA/RSI tính trên cửa sổ live ngắn cho giá trị khác backtest dài. Phòng: recursive test và đủ `startup_candle_count` (mục 5.3).
13. **Survivorship và chọn giai đoạn lịch sử đẹp.** Chỉ backtest trên giai đoạn còn nhớ là "dễ", hoặc chỉ trên các cửa sổ mà bot đã biết là thắng. Với BTC không có survivorship theo mã như cổ phiếu, nhưng có survivorship *theo giai đoạn*: bỏ qua các tuần thị trường sụp/đi ngang kéo dài là tự loại phần khó nhất khỏi bài kiểm tra.
14. **Nhầm lẫn PnL danh nghĩa với PnL đã trừ mọi thứ.** Nếu luật race tự trừ phí thì bot phải tối ưu trên PnL *sau* phí của sàn race, không phải PnL thô trong backtest của mình — hai hàm mục tiêu khác nhau cho ra hai chiến lược khác nhau, nhất là ở quyết định "có đáng vào lệnh mỏng này không".

---

## 7. Checklist dùng nhanh cho mỗi instance race / forecast mới

**Trước giờ race (bot):**
- [ ] Đọc luật instance cụ thể: phí/spread race tính thế nào, có cho short không, cỡ vị thế có cố định không, PnL chốt ở thời điểm nào, có thanh lý cưỡng bức cuối giờ không.
- [ ] Chọn hệ theo điều kiện hiện tại: cổng ADX/EMA/BB-width đang nói thị trường thuộc chế độ nào → A, B, C hay đứng ngoài mặc định.
- [ ] Đóng băng tham số đã qua walk-forward + plateau test; không tinh chỉnh bằng dữ liệu của chính ngày race trước khi race bắt đầu.
- [ ] Kiểm tra: stop diễn đạt bằng ATR, có break-even, có cascading time exit, có cooldown + khóa sau stop liên tiếp, hard exit trước giờ chốt.
- [ ] Ước tính chi phí vòng tròn (2× phí + spread + slippage dự phòng) và xác nhận mục tiêu lãi trung bình mỗi lệnh lớn hơn chi phí đó một biên rõ rệt.

**Trước khi nộp forecast:**
- [ ] Đã tính baseline ngây thơ (no-change / drift / giữ nguyên thứ hạng) và mô hình của mình thắng nó trên time-split quá khứ.
- [ ] Mọi dữ liệu đầu vào đều là snapshot tại thời điểm dự báo.
- [ ] Con số nộp là trung vị của phân phối dự báo, đã co về baseline bằng hệ số w chọn ngoài mẫu.

---

*Ghi chú cuối: các ngưỡng số cụ thể nhắc trong tài liệu (ADX ~20–25, trailing 1–3%, offset +2–5%, bội số ATR...) là khoảng thường gặp trong các file mẫu và tài liệu đã đọc — chúng là điểm khởi đầu để kiểm chứng walk-forward, không phải hằng số đã được chứng minh cho BTC ở mọi giai đoạn. Kỷ luật ở mục 5 mới là lợi thế bền; con số nào cũng phải tự kiếm lại bằng chứng ngoài mẫu trước mỗi mùa race.*
