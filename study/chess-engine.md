# Engine cờ vua siêu nhỏ (tiny chess engines) — bản rút kinh nghiệm cho tiny-chess-01

**Mục đích:** phục vụ vòng sửa engine trước chung kết tiny-chess-01 (make.fun), bắt đầu 24/11/2026.
**Ràng buộc của bài mình:** mã đóng gói ~4KB, ngân sách cố định **60.000 node/nước**, engine Python,
môi trường thi đấu qua HTTP của kit, kết quả phải **xác định (deterministic)** — chạy lại phải ra đúng nước đi cũ.
**Nguyên tắc:** tài liệu này chỉ rút *nguyên lý/kỹ thuật* từ các dự án mã nguồn mở, không sao chép code nguyên văn.
Mọi con số Elo/byte trong mục 2 là **ước lượng tổng hợp** (tài liệu Chess Programming Wiki + kinh nghiệm cộng đồng
engine nhỏ + số đo công bố trong các repo dưới đây), sai số có thể ±50% — dùng để *xếp thứ tự ưu tiên*, không phải cam kết.

---

## 1. Danh sách nguồn đã học

Đã clone nông (`git clone --depth 1`) vào `~/workspace/study/repos/chess/` (tổng ~85MB, gồm cả tài sản GUI của wukongJS):

| # | Repo | URL | Sao | Giấy phép | Điểm đáng học |
|---|------|-----|-----|-----------|---------------|
| 1 | thomasahle/sunfish | https://github.com/thomasahle/sunfish | 3.314 | GPL-3.0 | Engine Python tối giản mà mạnh: tìm kiếm MTD-bi, bảng băm hai biên (lower/upper), eval PST tăng tiến (incremental), null-move có điều kiện chống zugzwang, futility + LMR "nội tại" theo giá trị nước đi. Bản cổ điển đóng gói được **3.196 byte gồm cả bảng PST** — mốc tham chiếu trực tiếp nhất cho engine Python 4KB của mình. |
| 2 | sunfish/nnue_4k (trong repo trên) | https://github.com/thomasahle/sunfish/tree/master/nnue_4k | — | GPL-3.0 | Biến thể 4K kiểu TCEC: eval = PST cổ điển + phần dư NNUE lượng tử hoá đóng trong một số nguyên Python; đo được ~+200 Elo ở TC dài **nhưng** mạng nhỏ nhất vẫn 7,5MB — bài học thực tế ở mục 2.8. Kèm `docs/TESTING.md` (quy trình SPRT pentanomial bằng fastchess) và `MEASUREMENTS.md` (sổ đo lường: mọi thay đổi đều phải có số đo kèm sai số). |
| 3 | 64logic/micro-max-4.8-uci-core (chứa `umax4_8.c` của H.G. Muller) | https://github.com/64logic/micro-max-4.8-uci-core | 3 | MIT (repo đóng gói); engine micro-Max là tác phẩm kinh điển của H.G. Muller | micro-Max 4.8: chỉ **1.953 ký tự** mã C (không tính khoảng trắng) mà có đủ: negamax đệ quy, quiescence chỉ ăn quân với MVV/LVA, iterative deepening nội bộ, bảng băm lưu điểm + nước tốt nhất, futility pruning, null-move R=2, LMR, extension khi bị chiếu, nhận diện hoà lặp. Bằng chứng sống rằng *thứ tự đầu tư* mới quan trọng, không phải số tính năng. |
| 4 | maksimKorzh/wukongJS | https://github.com/maksimKorzh/wukongJS | 64 | Không thấy file LICENSE trong repo | Engine JS giáo khoa dễ đọc nhất: Zobrist + bảng băm (cờ exact/alpha/beta), thứ tự nước đi phân tầng rõ ràng (ăn quân = 10.000 + MVV-LVA; killer 1 = 9.000; killer 2 = 8.000; còn lại theo history), PVS, null-move, razoring, reverse-futility, futility theo biên từng độ sâu, check extension, mate-distance pruning. Dùng làm **checklist cài đặt** cho các heuristic cổ điển. |
| 5 | bormand/nanochess (Toledo Nanochess giải mã) | https://github.com/bormand/nanochess | 38 | Không ghi giấy phép | Engine JS của Óscar Toledo ở cực trị kích thước: toàn bộ trang chơi cờ (UI + engine) ~13,6KB trong 1 file HTML, phần engine nhỏ hơn nhiều. Bài học: cắt không thương tiếc mọi thứ không sinh Elo; chỉ giữ negamax + quiescence + eval vật chất/PST gọn. Giấy phép không rõ → chỉ học ý tưởng. |
| 6 | douglasbagnall/p4wn | https://github.com/douglasbagnall/p4wn | 116 | CC0 / public domain | Engine JS nhỏ gọn lâu đời (~6KB bản nén, có bản "expanded" dễ đọc): alpha-beta + quiescence + eval đơn giản. Tham chiếu phụ về cách tổ chức eval rẻ trong ít byte. |
| 7 | DanielWhite94/iota | https://github.com/DanielWhite94/iota | 13 | Không ghi giấy phép | **Phản ví dụ:** 2.487 byte C nhưng gần như chỉ *sinh nước hợp lệ* (đủ luật: nhập thành, bắt tốt qua đường, phong cấp) mà không có search/eval thật — chơi cực yếu. Bài học: byte chi cho "đúng luật" không tự sinh sức mạnh; phải đầu tư vào search trước. |

---

## 2. Bài học theo kỹ thuật — "giá Elo trên mỗi byte"

Ngữ cảnh quy đổi: engine Python ~4KB, ngân sách **cố định theo node** (không phải theo giây).
Ở chế độ này, sức mạnh = **độ sâu hiệu dụng** đạt được trong 60.000 node: mọi kỹ thuật cắt tỉa/sắp xếp
đều quy ra "thêm được bao nhiêu ply trong cùng ngân sách". Tốc độ (node/giây) *không* đổi Elo trực tiếp,
chỉ giúp tránh timeout của môi trường HTTP.

### 2.1 Sắp xếp nước đi (move ordering) — khoản đầu tư lời nhất

Alpha-beta chỉ nhanh khi nước tốt được thử sớm. Cả 3 engine mạnh nhất ở trên đều dồn sức vào đây:

| Kỹ thuật | Byte ước tính (Python, sau nén) | Elo ước tính | Nhận định |
|---|---|---|---|
| MVV-LVA cho nước ăn quân (điểm = giá trị quân bị ăn × hệ số − giá trị quân ăn) | 30–60 | +80–150 so với không sắp xếp | **Bắt buộc.** Vài dòng, dùng lại bảng giá trị quân sẵn có. Là nền của mọi thứ khác. |
| Nước tốt nhất từ bảng băm (hash move) thử đầu tiên | ~0 (đi kèm TT) | +20–40 | **Bắt buộc** nếu đã có TT. |
| Killer moves (2 khe/ply, chỉ nước không ăn quân gây beta-cutoff) | 50–90 | +20–40 | **Nên có.** Rất rẻ, hiệu quả rõ ở các nút anh em. |
| History heuristic (bảng [quân][ô đích] hoặc [ô đi][ô đích], cộng dồn theo độ sâu khi cutoff) | 70–110 | +15–30 | **Nên có** nếu còn byte sau killer. Cộng dồn `depth` thay vì `depth²` cho rẻ và ổn định. |

Gói ordering đầy đủ thường cắt 30–50% số node so với thứ tự sinh nước thô — tương đương thêm ~1 ply trong ngân sách 60k node.

### 2.2 Quiescence search (QS) — bắt buộc, và phải rẻ

- Không có QS, eval ở chân trời (horizon) bị nhiễu bởi các chuỗi ăn quân chưa kết thúc → mất quân oan. Giá trị ước tính **+50–100 Elo**, tốn ~250–450 byte (tái dùng bộ sinh nước ăn quân).
- Công thức chuẩn ở mọi engine đã đọc: *stand-pat* (lấy eval tĩnh làm cận dưới) + chỉ xét nước ăn quân (và phong cấp), sắp xếp bằng MVV-LVA.
- **Delta pruning** trong QS (bỏ nước ăn quân mà `eval + giá trị quân bị ăn + biên an toàn < alpha`): chỉ ~30–50 byte, không đổi kết quả "đúng" nhiều nhưng **tiết kiệm node QS** để dồn cho search chính → gián tiếp +10–20 Elo ở ngân sách node cố định. **Nên có.**
- Cẩn thận: QS cũng phải **ăn ngân sách node** và bị chặn (giới hạn ply QS), nếu không ngân sách 60k bị QS nuốt không kiểm soát.

### 2.3 Bảng băm / transposition table (TT)

- Zobrist hashing + probe/store với (độ sâu, loại biên, nước tốt nhất): ~350–600 byte trong Python. Giá trị **+30–60 Elo**: cờ vua có rất nhiều hoán vị nước đi dẫn về cùng một thế cờ, cộng thêm hash move cho ordering (2.1).
- micro-Max cho thấy TT vẫn vừa trong <2KB C; Sunfish dùng dict Python với khóa là thế cờ và giới hạn kích thước bảng (đuổi entry cũ nhất kiểu FIFO) — cách làm "lười" mà hiệu quả, ít byte hơn Zobrist đầy đủ. Với Python 4KB, **dict theo khóa tuple/chuỗi bàn cờ** là lựa chọn đáng cân nhắc nghiêm túc thay cho Zobrist tự chế.
- Chính sách thay thế phải **xác định** (depth-preferred hoặc always-replace đều được) — xem mục 3.2.

### 2.4 Null-move pruning (NMP)

- Cho đối thủ đi thêm một nước "chắp"; nếu vẫn fail-high ở độ sâu giảm R=2 (tăng R khi depth lớn) thì cắt. Giá trị **+40–70 Elo**, ~120–200 byte gồm cả làm/huỷ nước null.
- Điều kiện an toàn rút ra từ cả Sunfish lẫn WukongJS: **không** dùng khi đang bị chiếu; **không** dùng khi phía mình chỉ còn vua + tốt (zugzwang — Sunfish kiểm tra "còn quân nặng R/B/N/Q trên bàn"); chỉ dùng khi eval tĩnh ≥ beta; không dùng 2 lần liên tiếp.
- Đây là kỹ thuật có rủi ro thua oan ở tàn cuộc nhất trong danh sách — khi thêm vào phải đo riêng bằng gauntlet có nhiều thế tàn cuộc.

### 2.5 LMR (late move reductions)

- Nước yên lặng (không ăn, không phong cấp, không chiếu), thử muộn trong danh sách, ở độ sâu ≥3: tìm trước ở độ sâu giảm 1; chỉ khi nó bất ngờ fail-high mới tìm lại đầy đủ. Giá trị **+30–50 Elo**, ~70–130 byte.
- Cả micro-Max ("giảm mọi nước không phải tốt/ăn quân trừ hash move") lẫn Sunfish (giảm theo "giá trị nội tại" của nước đi) đều dùng biến thể của ý này — trong engine nhỏ, **LMR dạng đơn giản 1 mức giảm** là đủ; bảng logarit theo (depth × số nước đã thử) là xa xỉ.
- Loại trừ bắt buộc: hash move, killer, nước ăn quân, phong cấp, nước thoát chiếu.

### 2.6 Futility pruning + các cắt tỉa tĩnh rẻ khác

- Futility: ở depth ≤ 2–3, nếu `eval tĩnh + biên (khoảng 100–300cp tăng theo depth) ≤ alpha` thì bỏ qua các nước yên lặng (sau khi đã thử nước đầu tiên). **+20–40 Elo**, ~60–100 byte. WukongJS dùng biên theo depth = giá trị [tốt, mã, tượng/xe]; Sunfish tích hợp futility vào cùng hàm "trần giá trị nước đi" dùng chung cho ordering — một mẹo tiết kiệm byte đáng học: **một hàm chấm giá trị nước đi phục vụ cả ordering, QS và futility**.
- Reverse futility / static null-move (depth ≤ 2, eval − biên ≥ beta thì trả về luôn): +10–20 Elo, ~50–80 byte. Tùy chọn.
- Razoring: +10–20 Elo nhưng chồng lấn với hai mục trên — chỉ thêm nếu đo được lợi riêng.
- Check extension (bị chiếu thì +1 ply): chỉ ~25–50 byte, **+10–25 Elo**, tăng độ sắc chiến thuật. micro-Max và WukongJS đều có. **Nên có.**
- Mate-distance pruning: ~30–45 byte, gần như không đổi Elo nhưng cho điểm chiếu bí "sạch" (ưu tiên chiếu bí nhanh/thua chậm). Tùy chọn rẻ, vô hại.

### 2.7 Đánh giá (evaluation) — nơi byte dữ liệu phải đáng từng byte

- **PST (piece-square tables) là xương sống.** Sunfish công bố: toàn bộ 6 bảng PST của họ nén xz còn ~652 byte. Đây là khoản dữ liệu đáng chi nhất trong 4KB.
- **Mẹo tiết kiệm byte lớn nhất của mục này: sinh bảng bằng công thức thay vì lưu dữ liệu.** micro-Max tính bảng điểm trung tâm từ công thức khoảng cách lúc khởi động; Sunfish sinh bảng vua tàn cuộc từ công thức Manhattan. Một bảng 64 số có thể đổi lấy ~10–20 byte công thức.
- **Bảng vua tàn cuộc riêng + điều kiện chuyển pha rẻ** (ví dụ: khi tổng quân nặng hai bên dưới ngưỡng thì dùng bảng vua "ra giữa bàn"): +10–30 Elo ở tàn cuộc, ~60–100 byte nếu sinh bằng công thức. Đáng làm hơn hẳn tapered eval đầy đủ.
- Hạng mục rẻ, nên cân nhắc theo thứ tự: **tốt thông** theo hàng (+10–20 Elo, 40–80 byte) → **cặp tượng** (+5–10, 25–40 byte) → phạt tốt đôi/tốt cô lập (+5–15, 50–90 byte).
- **Nên bỏ ở quy mô 4KB:** tapered eval hai bộ PST đầy đủ (gấp đôi dữ liệu — thay bằng mẹo vua tàn cuộc ở trên); mobility đếm nước đi (tốn cả byte lẫn node, đặc biệt đắt trong Python); king safety phức tạp kiểu attack-units/pawn-shield nhiều lớp (micro-Max thay bằng mẹo rẻ hơn nhiều: "đóng băng" vua ở trung cuộc bằng phạt điểm khi vua di chuyển sớm); outpost/rook-on-file cần quét cột tốn kém.

### 2.8 Những thứ nên bỏ hẳn (tốn byte, ít lợi, hoặc không vừa)

- **SEE (static exchange evaluation) đầy đủ:** 250–450 byte. Ở ngân sách này MVV-LVA đã lấy phần lớn giá trị; SEE chỉ đáng khi engine đã sâu hơn nhiều. Bỏ.
- **Aspiration windows:** +5–15 Elo với ~100 byte nhưng tương tác phức tạp với việc dừng giữa chừng theo ngân sách node. Bỏ nếu chật byte. (Sunfish dùng MTD-bi — một kiến trúc search khác hẳn, rất tiết kiệm byte nhưng *đổi cả khung search sát chung kết là rủi ro không đáng*.)
- **Singular extensions, probcut, multi-cut:** phức tạp, lợi ích nhỏ ở độ sâu thấp. Bỏ.
- **Opening book tự chế:** tốn byte dữ liệu, gauntlet đã có book ngoài lo khai cuộc. Bỏ.
- **NNUE / eval học máy:** bằng chứng từ chính repo Sunfish — biến thể NNUE đo được ~+200 Elo ở TC dài, nhưng mạng đã lượng tử hoá cực mạnh vẫn nặng 7,5MB, gấp ~2.000 lần ngân sách; đội Sunfish thừa nhận mục tiêu "NNUE trong 4.096 byte tổng" còn chưa đạt. Với 4KB, hướng khả thi duy nhất của "eval học được" là PST sinh thủ tục/nén cực mạnh — ghi nhận là hướng dài hạn, **không** đụng vào trước chung kết này.
- **Đổi biểu diễn bàn cờ / viết lại khung search** (ví dụ sang bitboard) sát ngày thi: rủi ro vỡ perft và determinism lớn hơn mọi lợi ích. Đóng băng kiến trúc.

### 2.9 Bài học riêng cho Python + ngân sách node cố định

- Sunfish chọn **copy-make** (thế cờ bất biến, mỗi nước tạo bản sao) — ít bug, hợp Python, đổi lại chậm hơn make/unmake. Ở 60k node vẫn kịp; đừng đổi kiến trúc vì lý do tốc độ khi ngân sách tính theo node.
- Eval **tăng tiến** (cộng/trừ delta PST khi đi quân, như `value(move)` của Sunfish) vừa rẻ vừa cho miễn phí điểm sắp xếp nước đi và trần futility — một hàm, ba việc.
- Sunfish chạy PyPy nhanh hơn CPython ~2,7 lần (README của họ) — nhưng môi trường kit quyết định interpreter, mình không chọn được; chỉ cần nhớ: tránh các phép toán đắt trong vòng lặp nóng (gọi hàm lồng nhau, tạo object thừa), vì timeout HTTP là giới hạn cứng thứ hai sau ngân sách node.
- Kiểm tra đồng hồ mỗi ~2.048 node (cả Sunfish lẫn WukongJS đều dùng nhịp này) làm **phanh khẩn cấp**; nhưng quyết định dừng chính phải theo node để giữ determinism (mục 3.2).

---

## 3. Kiểm chứng sức mạnh và các bẫy về tính xác định

### 3.1 Perft — kiểm tra sinh nước đi trước mọi thứ khác

Không có perft đúng thì mọi con số Elo đều vô nghĩa. Chạy bộ thế cờ chuẩn sau, tăng dần độ sâu;
sai một node cũng phải dừng và sửa:

| Thế cờ (FEN) | Depth | Số node đúng |
|---|---|---|
| Startpos: `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq -` | 3 / 4 / 5 | 8.902 / 197.281 / 4.865.609 |
| Kiwipete: `r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq -` | 3 / 4 / 5 | 97.862 / 4.085.603 / 193.690.690 |
| Position 3 (bắt tốt qua đường + gim ngang): `8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - -` | 4 / 5 | 43.238 / 674.624 |
| Position 4 (phong cấp + nhập thành bị hạn chế): `r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq -` | 4 / 5 | 422.333 / 15.833.292 |
| Position 5: `rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ -` | 3 / 4 | 62.379 / 2.103.487 |
| Position 6: `r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - -` | 3 / 4 | 89.890 / 3.894.594 |

Đây là bộ 6 thế cờ chuẩn của Chess Programming Wiki ("Perft Results") — dùng nó làm nguồn số đúng duy nhất khi chạy thật.
Bộ này phủ đúng các ca biên dễ vỡ nhất: nhập thành qua ô bị chiếu, bắt tốt qua đường làm lộ vua,
phong cấp (kể cả phong cấp thiếu), và các thế đông quân để soi lỗi sinh nước của quân trượt.

### 3.2 Gauntlet + SPRT — đo sức mạnh bằng ván đấu, không bằng cảm giác

Quy trình học từ `docs/TESTING.md` của Sunfish (họ dùng fastchess + SPRT pentanomial):

1. **Đối thủ tham chiếu:** phiên bản engine *hiện tại* (bản đã vào chung kết) là đối thủ chính; thêm Sunfish classic
   chạy giới hạn node tương đương (`go nodes 60000`) làm mốc ngoài nếu môi trường cho phép.
2. **Điều kiện đo phải giống điều kiện thi:** cả hai engine đều bị giới hạn **đúng 60.000 node/nước**, không giới hạn giây thay thế.
3. **Khai cuộc:** dùng một book PGN ngắn, đa dạng; mỗi vị trí book đánh **2 ván đổi màu** để triệt tiêu lợi thế cầm trắng.
   ⚠️ Bẫy có thật từ repo Sunfish NNUE: artifact đóng gói của họ *không đọc được FEN/EPD* — trỏ book EPD vào là mọi ván
   âm thầm bắt đầu từ thế khai cuộc chuẩn và kết quả đo vô nghĩa mà không báo lỗi. Bài học tổng quát:
   **luôn kiểm tra vài nước đầu của ván đầu tiên** có khớp vị trí book không, và đo trên đúng artifact đã đóng gói, không chỉ bản dev.
4. **SPRT:** kiểm định tuần tự với H0 = 0 Elo, H1 = +10 đến +20 Elo (thay đổi nhỏ thì H1 nhỏ), α = β = 0,05,
   mô hình pentanomial (fastchess/cutechess đều hỗ trợ). SPRT cho phép dừng sớm khi đã rõ thắng/thua thay vì cố định số ván.
5. **Sai số tham khảo:** ~200 ván chỉ đủ sàng lọc thô (khoảng tin cậy ±35–50 Elo); quyết định nhận thay đổi nên dựa trên
   SPRT pass hoặc ≥400–1.000 ván (CI thu về ±15–25 Elo). Ghi mọi kết quả đo — kể cả kết quả âm — vào một sổ đo lường
   kiểu `MEASUREMENTS.md` của Sunfish, để không lặp lại thí nghiệm đã thua.
6. **Tiêu chí loại ngay:** thay đổi nào làm vỡ perft, vỡ determinism, hoặc tăng kích thước đóng gói quá giới hạn thì loại
   bất kể điểm Elo đo được.

### 3.3 Bẫy determinism khi ngân sách là số node cố định

Ngân sách node là *tin tốt* cho determinism (khác hẳn ngân sách giây), nhưng chỉ khi tránh các bẫy sau:

- **Định nghĩa node phải nhất quán:** chốt 1 node = 1 lần vào hàm search chính; QS có đếm node hay không phải cố định và
  QS cũng phải chịu trần ngân sách — nếu QS chạy tự do, hai lần chạy vẫn giống nhau nhưng thời gian thực tế phình và
  độ sâu hiệu dụng dao động theo thế cờ.
- **Không để đồng hồ quyết định kết quả:** kiểm tra thời gian chỉ làm phanh khẩn cấp khi sắp chạm timeout HTTP.
  Nếu đồng hồ được phép ngắt search thường xuyên, nước đi chọn sẽ phụ thuộc tốc độ máy lúc chạy → hai lần chạy của grader cho hai kết quả khác nhau.
- **Dừng giữa iteration phải có quy tắc cố định:** khi hết ngân sách giữa một vòng iterative deepening, lấy nước tốt nhất của
  *vòng hoàn chỉnh gần nhất* (WukongJS giữ `lastBestMove` đúng theo cách này). Tuyệt đối không lấy nước "đang dẫn dở" nếu quy tắc lấy đó phụ thuộc thời điểm ngắt.
- **Thứ tự lặp không ổn định trong Python:** tránh `set` và tránh phụ thuộc thứ tự duyệt dict có khóa chuỗi trong đường ra quyết định —
  thứ tự lặp của set với khóa chuỗi phụ thuộc `PYTHONHASHSEED` của tiến trình. Dùng list/tuple; khi sắp xếp nước đi, sort phải ổn định
  và có khóa phụ xác định (ví dụ chỉ số thứ tự sinh nước) để các nước bằng điểm không đổi thứ tự giữa hai lần chạy.
- **Khóa Zobrist (nếu dùng):** sinh bằng PRNG có **seed cố định** hoặc hằng số viết sẵn. Sinh khóa bằng `random` không seed lúc khởi động
  khiến hành vi TT khác nhau giữa các lần chạy — grader chạy hai lần đối chiếu kết quả sẽ bắt lỗi ngay.
- **TT phải có chính sách xác định:** replacement theo độ sâu hoặc always-replace đều được; cấm mọi yếu tố ngẫu nhiên/thời gian
  (ví dụ "aging" theo đồng hồ) trong probe/store. TT giữ qua nhiều nước đi hay xóa mỗi nước đều được, miễn nhất quán và chỉ phụ thuộc đầu vào ván đấu.
- **Không dùng float trong eval/search:** mọi điểm số là số nguyên; float mở đường cho sai khác làm tròn giữa các môi trường.
- **Kiểm tra determinism như một cổng bắt buộc:** cùng một thế cờ chạy 30–100 lần → bestmove, score, số node phải giống hệt 100%;
  chạy lại toàn bộ một gauntlet ngắn hai lần → kết quả từng ván phải giống hệt. Đưa hai kiểm tra này vào cùng harness với perft.

---

## 4. Khuyến nghị cho vòng sửa engine trước chung kết (xếp theo ưu tiên)

Chỉ còn một vòng sửa trước 24/11 — tiêu chí chọn việc: **Elo/byte cao, rủi ro vỡ thấp, đo được trong thời gian còn lại.**

1. **Đóng băng kiến trúc + dựng harness trước khi sửa bất cứ dòng nào.**
   Bộ perft CPW (mục 3.1) + kiểm tra determinism (mục 3.3) + đo kích thước sau đóng gói.
   Mọi thay đổi sau đó đều phải qua ba cổng này. (Bài học iota: đúng luật là nền, nhưng harness mới là thứ giữ mình không tự phá engine đang chạy được.)
2. **Hoàn thiện gói sắp xếp nước đi theo thứ tự: hash move → MVV-LVA → killer (2 khe) → history.**
   Đây là khoản Elo/byte cao nhất (mục 2.1). Nếu thời gian đo eo hẹp, đo cả gói một lần bằng SPRT thay vì đo từng lớp.
3. **Rà soát null-move và LMR theo điều kiện an toàn đã rút ra** (mục 2.4, 2.5): NMP tắt khi bị chiếu/chỉ còn vua + tốt/eval < beta;
   LMR không áp cho hash move, killer, nước ăn, phong cấp, thoát chiếu. Hai kỹ thuật này cho nhiều Elo nhưng cũng là hai nguồn thua oan kinh điển — ưu tiên *siết điều kiện* hơn là tăng mức giảm.
4. **Bổ sung eval rẻ nếu còn byte:** bảng vua tàn cuộc sinh bằng công thức + ngưỡng chuyển pha đơn giản; tốt thông theo hàng; cặp tượng.
   Tất cả đều < 100 byte/mục và đã được cả micro-Max lẫn Sunfish chứng minh hướng đi. Không làm tapered eval đầy đủ.
5. **QS: thêm delta pruning và bảo đảm QS bị chặn bởi ngân sách node + giới hạn ply.**
   Ít byte, giảm lãng phí node QS — ở ngân sách cố định, node tiết kiệm được ở QS là độ sâu cộng thêm cho search chính.
6. **Đo quyết định bằng gauntlet SPRT ở đúng điều kiện thi** (60.000 node/nước, book PGN đánh cặp đổi màu, kiểm tra ván đầu khớp book,
   đo trên artifact đã đóng gói). Chỉ nhận bản sửa khi SPRT pass trước bản hiện tại; ghi kết quả vào sổ đo lường dù đạt hay không.
7. **Chạy cổng cuối trước khi chốt bản nộp:** perft toàn bộ, determinism 2 lần chạy độc lập, kích thước đóng gói ≤ giới hạn 4KB,
   và một ván thử trọn vẹn trong môi trường giống kit (offline, đúng giao thức) để chắc chắn không lỗi vận hành.

**Không làm trong vòng này:** SEE đầy đủ, tapered eval/mobility/king-safety phức tạp, aspiration windows, NNUE,
đổi biểu diễn bàn cờ hay khung search (kể cả MTD-bi của Sunfish — hấp dẫn về byte nhưng là viết lại search),
và bất kỳ thay đổi nào không đo được bằng SPRT trong thời gian còn lại.

---

*Học liệu gốc: `~/workspace/study/repos/chess/` (sunfish, micro-Max qua repo 64logic, wukongJS, nanochess, p4wn, iota).
Viết ngày 17/11/2026. Chỉ tổng hợp nguyên lý — không chứa code sao chép từ các repo trên.*
