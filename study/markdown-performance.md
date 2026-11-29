# Tối ưu hiệu năng parser markdown — bản rút kinh nghiệm

Mục đích: chuẩn bị cho các bài thi "viết renderer markdown khớp byte-exact với một bản tham chiếu (marked) và chạy nhanh hơn nó". Bài học rút ra từ mã nguồn mở thật, chỉ lấy nguyên lý/kỹ thuật — không sao chép code.

Bối cảnh của đội: bản renderer tự viết từng đạt đúng 720/720 test nhưng CPU chậm hơn top đầu khoảng 3 lần (hạng 255/644). Khoảng cách đó nằm ở hằng số (constant factor) của vòng lặp nóng, không nằm ở thuật toán tổng thể — cả ta và marked đều "đúng big-O" ở hầu hết các đường đi.

## 1. Nguồn đã học

| Repo | URL | Sao (17/11/2026) | Ngôn ngữ / phiên bản đã đọc | Giấy phép |
|---|---|---|---|---|
| marked | https://github.com/markedjs/marked | 37.307 | TypeScript, v18.2.1 (clone sâu 1) | MIT |
| markdown-it | https://github.com/markdown-it/markdown-it | 22.048 | TypeScript, v15.0.3 (clone sâu 1) | MIT |
| micromark | https://github.com/micromark/micromark | 2.243 | JavaScript, core v4.0.3 (clone sâu 1) | MIT |
| pulldown-cmark | https://github.com/pulldown-cmark/pulldown-cmark | 2.766 | Rust (đọc README + tài liệu thiết kế) | MIT |
| comrak | https://github.com/kivikakk/comrak | 1.741 | Rust, hậu duệ của cmark (C) (đọc tổng quan) | BSD-style (kế thừa cmark, xem LICENSE trong repo) |
| commonmark.js | https://github.com/commonmark/commonmark.js | 1.573 | JavaScript, bản tham chiếu CommonMark (đọc tổng quan) | BSD-style (xem LICENSE trong repo) |

Clone lưu tại `~/workspace/study/repos/markdown/` (tổng 7,9 MB). Ba kiến trúc đại diện cho ba triết lý:

- **marked — "regex trước, quét tay sau":** mỗi construct là một regex lớn neo đầu chuỗi; vòng lặp thử lần lượt các tokenizer theo thứ tự cố định. Đơn giản, nhanh ở mức khá, nhưng tốn nhiều lần `exec` thất bại và dễ dính backtracking ở input ác ý.
- **markdown-it — "máy trạng thái theo chỉ số":** không cắt chuỗi; parser block làm việc trên bảng offset các dòng, parser inline quét theo vị trí `pos` trong chuỗi gốc, rule text quét ký tự theo `charCode`. Chậm hơn marked một chút ở tài liệu thường nhưng cấu trúc sạch và mở rộng được.
- **micromark — "máy trạng thái theo mã ký tự, bảo đảm tuyến tính":** tiền xử lý biến input thành dãy mã số, construct được dispatch theo bảng mã ký tự, emphasis/link được giải quyết ở các pass sau trên dãy sự kiện. Đúng đặc tả CommonMark gần như tuyệt đối và không bao giờ backtracking, nhưng nhiều lời gọi hàm nhỏ + cấp phát sự kiện khiến wall-clock thường chậm hơn hai cái trên ở tài liệu thường. Bài học lớn: **tiệm cận tốt không đồng nghĩa chạy nhanh trong JS — hằng số (lời gọi hàm, cấp phát) mới quyết định ở quy mô benchmark.**

pulldown-cmark/comrak cho thấy trần tốc độ nằm ở đâu: quét theo byte, dùng tìm kiếm bộ nhớ tốc độ cao (memchr, có SIMD tuỳ chọn) để nhảy tới ký tự đặc biệt tiếp theo, cấp phát và sao chép tối thiểu, parse hai pass (block trước, inline sau) với ngăn xếp delimiter cho emphasis. Trong JS không có memchr/SIMD trực tiếp, nhưng `indexOf`/`includes` của V8 chính là đường tìm kiếm tối ưu tương đương — hãy dùng chúng thay cho regex ở vòng lặp nóng.

## 2. Thời gian của một parser markdown tốn ở đâu

Lập luận từ cấu trúc mã nguồn của marked v18 (`src/Lexer.ts`, `src/Tokenizer.ts`, `src/rules.ts`):

### 2.1 Pha block: thử regex nối tiếp + cắt chuỗi sau mỗi token

`Lexer.blockTokens` là một vòng `while (src)`: tại mỗi vị trí đầu block, nó gọi lần lượt các tokenizer (space → code → fences → heading → hr → blockquote → list → html → def → table → lheading → paragraph → text). Mỗi tokenizer gần như bắt đầu bằng một `RegExp.exec` neo `^` trên phần chuỗi còn lại.

- Mỗi lần `exec` thất bại vẫn tốn chi phí khởi động engine regex và kiểm tra tiền tố. Một đoạn văn bình thường phải "rơi" qua khoảng chục phép thử mới tới rule paragraph.
- Rule paragraph là regex tổng hợp rất lớn (được `rules.ts` lắp ráp bằng phép thay thế chuỗi `edit()` từ nhiều mảnh: điều kiện ngắt đoạn bởi heading/list/table/blockquote...). Regex càng nhiều alternation và lookahead thì V8 càng khó dùng đường tắt, và nguy cơ backtracking càng cao ở input nửa vời (ví dụ list không hoàn chỉnh).
- Sau mỗi token, vòng lặp làm `src = src.substring(token.raw.length)`. V8 có sliced string nên không sao chép toàn bộ, nhưng vẫn là một cấp phát + một lần ghi chuỗi con cho mỗi token, và chuỗi con lồng nhau giữ cả tài liệu gốc sống trong bộ nhớ.

### 2.2 Pha inline: thử tokenizer tại từng vị trí ký tự

marked tách hai pha rõ ràng: block parse xong hết mới chạy inline cho từng block (hàng đợi `inlineQueue`). Đây là quyết định đúng: link reference definition được thu thập xong trước khi inline cần tra cứu.

Trong `Lexer.#tokenizeInlines`, tại mỗi vị trí, các tokenizer inline được thử nối tiếp (escape → tag → link → reflink → nolink → emStrong → code → br → del → autolink → url → text). Ký tự văn bản thường phải chịu vài lần `exec` thất bại trước khi rule `text` (đứng cuối) nuốt cả một đoạn thuần văn bản. Hệ quả: **chi phí inline tỉ lệ với số vị trí ký tự × số rule bị thử trượt**, chứ không chỉ tỉ lệ với độ dài văn bản thuần.

### 2.3 Các chi phí phụ trợ hay bị quên

- **Masking cho emphasis:** trước khi quét delimiter, marked tạo một bản sao "đã che" của nguồn inline (che code span, đích link...) để thuật toán emStrong không bị đánh lừa. Đây là một pass O(n) cộng một cấp phát cho mỗi đoạn inline — nhưng chỉ khi đoạn có chứa `*`, `_` hoặc `~` (xem 3.1).
- **Render/escape:** mỗi token text đi qua `escape()` (regex replace có callback), href đi qua làm sạch URL (`encodeURI` + replace), entity được giải mã bằng replace-callback kèm `parseInt`/`String.fromCodePoint` cho từng entity, nhãn link được chuẩn hoá bằng trim + gộp khoảng trắng + gấp case (kỹ thuật gấp đôi `toLowerCase().toUpperCase().toLowerCase()` để đúng Unicode). Từng cái nhỏ, nhưng chúng chạy trên *mọi* token.
- **Bảng (table):** tách hàng bằng replace-callback quét tìm dấu `|`, rồi mỗi ô lại trim + replace riêng.
- **Cấp phát token:** mỗi token là một object mang cả `raw` lẫn `text` (hai chuỗi trùng lặp một phần) — áp lực GC tỉ lệ với số token, và hình dạng object thay đổi theo loại token khiến V8 khó giữ hidden class ổn định trong các hàm xử lý chung.

### 2.4 marked đã tối ưu những gì (đáng học)

1. **Regex được biên dịch một lần** khi tạo instance (toàn bộ `rules.ts`), không biên dịch lại mỗi lần parse.
2. **Kiểm tra rẻ trước khi làm việc đắt:** trước một lượt inline, marked kiểm tra `src.includes(')')` — nếu không có dấu đóng ngoặc nào thì regex link (vốn có thể backtracking bậc hai trên input kiểu `'[a](b'.repeat(n)`) không bao giờ khớp, và được bỏ qua. Tương tự, bản sao masking và toàn bộ máy emphasis bị bỏ qua khi đoạn inline không chứa ký tự delimiter nào.
3. **Một lần quét chung cho mọi opener:** vị trí closer emphasis cuối cùng được quét một lần và cache lại, dùng chung cho mọi opener trong cùng một lượt, thay vì mỗi opener tự quét lại từ đầu.
4. **Cache regex theo độ thụt lề** (chỉ vài biến thể, lưu trong mảng nhỏ) thay vì tạo regex mới cho mỗi mức indent.
5. **Rule bị tắt được thay bằng stub không bao giờ khớp** (`noopTest`), để vòng lặp không phải rẽ nhánh kiểm tra option ở từng vị trí.
6. **Gộp các paragraph kề nhau** trong chế độ GFM để giảm số token và số lượt inline.

### 2.5 marked còn chậm ở đâu (khoảng trống ~3 lần so với top)

- Dispatch bằng **thử regex nối tiếp** thay vì dispatch theo ký tự đầu: markdown-it và micromark đều nhìn ký tự hiện tại rồi nhảy thẳng tới construct khả thi; marked trả tiền cho mọi rule không liên quan tại mọi vị trí.
- **Cắt chuỗi con sau mỗi token** thay vì giữ chuỗi gốc + chỉ số vị trí như markdown-it (bảng offset dòng cho block, `pos` cho inline).
- **Regex tổng hợp khổng lồ** cho paragraph/list: khó tối ưu, rủi ro backtracking, và mỗi lần khớp phải chạy qua nhiều alternation.
- **Hàm helper dạng replace-callback** trong đường render (escape, unescape, tách ô bảng): callback của `String.replace` là một lời gọi hàm cho mỗi lần khớp, và chuỗi kết quả thường bị cấp phát lại kể cả khi không có gì thay đổi.
- **Cấp phát token dày đặc** kèm nhân đôi `raw`/`text`.

Kết luận phần này: muốn nhanh hơn marked khoảng 3 lần trong JS, không cần thuật toán mới — cần (a) dispatch theo ký tự, (b) quét theo chỉ số không cắt chuỗi, (c) bỏ regex khỏi vòng lặp nóng, (d) cắt cấp phát ở đường render.

## 3. Kỹ thuật tăng tốc cho JS, xếp theo hiệu quả kỳ vọng

Mỗi kỹ thuật kèm rủi ro làm sai byte-exactness so với bản tham chiếu. "Rủi ro" ở đây nghĩa là khả năng tạo ra output khác marked ở các trường hợp biên — càng cao càng bắt buộc fuzzing dày (mục 4).

### Tầng 1 — hiệu quả lớn nhất

**3.1 Dispatch theo `charCodeAt` thay vì thử regex nối tiếp** (hiệu quả: rất cao; rủi ro: trung bình)
Tại mỗi vị trí inline, nhìn mã ký tự hiện tại và chỉ gọi đúng parser của construct đó (`[`, `` ` ``, `*`, `_`, `<`, `\\`, `!`...); các ký tự còn lại thuộc về đoạn text thuần. Ký tự block cũng vậy: phân loại block theo ký tự đầu dòng + kiểm tra rẻ (ví dụ `#` → heading, `>` → blockquote, `` ` ``/`~` → fence). Đây là cách markdown-it quét text bằng bảng `switch` trên mã ký tự và cách micromark dispatch construct theo mã số.
Rủi ro: thứ tự ưu tiên giữa các construct phải khớp tuyệt đối với bản tham chiếu (ví dụ marked thử escape trước tag trước link). Dispatch theo ký tự giữ nguyên ưu tiên đó nếu mỗi ký tự chỉ có một construct "chủ", nhưng các construct dùng chung ký tự mở đầu (link/image/reflink cùng bắt đầu bằng `[`/`![`) vẫn phải thử theo đúng thứ tự gốc bên trong nhánh.

**3.2 Quét theo chỉ số, không cắt chuỗi con** (hiệu quả: rất cao; rủi ro: thấp–trung bình)
Giữ nguyên chuỗi nguồn và một biến vị trí; pha block duy trì bảng offset đầu/cuối của từng dòng (như `StateBlock` của markdown-it) thay vì `substring` sau mỗi token. Chỉ cắt chuỗi khi thật sự phát ra token/output.
Rủi ro: chủ yếu là lỗi off-by-one ở biên dòng và xử lý `\r\n` — bản tham chiếu chuẩn hoá đầu vào một lần ở đầu (gộp CRLF, thay tab trong chế độ pedantic...); hãy làm đúng bước chuẩn hoá đó một lần rồi mọi offset tính trên chuỗi đã chuẩn hoá.

**3.3 Đoạn text thuần: quét tay tới ký tự đặc biệt tiếp theo** (hiệu quả: cao; rủi ro: trung bình)
Thay regex "nuốt text" bằng vòng lặp `charCodeAt` dừng ở tập ký tự kết thúc (terminator set), hoặc dùng `indexOf` trên từng ký tự đặc biệt rồi lấy min — `indexOf` của V8 là tìm kiếm tuyến tính tốc độ cao, thường thắng regex ở tác vụ này. Tích lũy text vào một buffer chờ (pending) và chỉ phát token khi gặp construct thật, như markdown-it làm, để giảm số token.
Rủi ro: tập ký tự kết thúc phải khớp chính xác tập mà regex text của bản tham chiếu dừng lại — tập này thay đổi theo option (ví dụ `breaks` biến `\n` thành điểm dừng) và theo ngữ cảnh (trong link label khác ngoài paragraph). Sai một ký tự trong tập là sai output ở ca biên.

**3.4 Bỏ regex khỏi các construct nóng, viết scanner tay** (hiệu quả: cao; rủi ro: cao)
Heading, fence, hr, marker của list, đích link và tiêu đề link đều viết được bằng scanner ký tự đơn giản (markdown-it có hẳn các helper quét tay cho link destination/label/title). Scanner tay không backtracking, dễ đặt giới hạn độ dài, và JIT biên dịch tốt hơn regex alternation lớn.
Rủi ro: cao nhất trong danh sách — regex gốc mã hoá nhiều điều kiện biên tinh vi (điều kiện ngắt paragraph của list/heading, số khoảng trắng cho phép, backslash escape trong đích link, ngoặc lồng nhau trong đích link...). Chỉ thay từng construct một, mỗi lần thay phải chạy lại toàn bộ differential test (mục 4) trước khi đi tiếp.

### Tầng 2 — hiệu quả khá

**3.5 Kiểm tra tiền điều kiện rẻ trước việc đắt** (hiệu quả: trung bình–cao trên tài liệu thật; rủi ro: thấp)
Học đúng chiêu của marked: `includes`/`indexOf` để bỏ qua toàn bộ máy link khi không có `)` hoặc `]` phía trước; bỏ qua masking + emphasis khi không có ký tự delimiter; bỏ qua giải mã entity khi không có `&`; bỏ qua escape khi đoạn không chứa ký tự cần escape. Trên tài liệu thật (phần lớn đoạn không có link/emphasis), các kiểm tra này loại bỏ hẳn nhiều pass O(n).
Rủi ro: thấp — điều kiện bỏ qua phải là điều kiện *cần* thật sự của construct (không có `)` thì link inline chắc chắn không khớp), không phải điều kiện gần đúng.

**3.6 Đường render không cấp phát khi không cần** (hiệu quả: trung bình; rủi ro: thấp)
Với escape/unescape: quét nhanh lần một; nếu không gặp ký tự đặc biệt thì trả lại chính chuỗi gốc (không tạo chuỗi mới, không callback). Khi cần, xây kết quả bằng vòng lặp ký tự + bảng tra (mảng ánh xạ mã ký tự → chuỗi thay thế) thay cho `replace` với callback. Tương tự cho làm sạch URL: chỉ `encodeURI` khi quét thấy ký tự ngoài tập an toàn.
Rủi ro: thấp, miễn bảng thay thế khớp từng ký tự với bản gốc (đặc biệt: entity số dạng thập phân/hex, entity không hợp lệ phải giữ nguyên văn, dấu `&` đứng một mình).

**3.7 Giảm cấp phát token và ổn định hình dạng object** (hiệu quả: trung bình; rủi ro: thấp)
Mọi token cùng một "khuôn" thuộc tính theo cùng thứ tự khởi tạo để V8 giữ hidden class đơn hình; tránh lưu cả `raw` lẫn `text` khi một cái suy được từ cái kia cộng offset; tái sử dụng mảng token con thay vì tạo mới ở các lượt lồng nhau (blockquote/list gọi đệ quy). Nếu kiến trúc cho phép, gộp pha render vào ngay sau parse của từng block để token không phải sống lâu.
Rủi ro: thấp về output; rủi ro chính là tự làm khó debug — giữ lại chế độ debug phát token đầy đủ khi cần đối chiếu.

**3.8 Cache trong phạm vi một tài liệu** (hiệu quả: trung bình; rủi ro: thấp–trung bình)
Chuẩn hoá nhãn link là việc lặp lại nhiều lần (mỗi reflink tra một lần, mỗi definition đăng ký một lần): cache Map từ nhãn gốc → nhãn đã chuẩn hoá trong một lần parse. Các regex/đối tượng bất biến tạo một lần ở constructor. Nếu cùng một đích link xuất hiện nhiều lần, cache kết quả làm sạch URL.
Rủi ro: hàm chuẩn hoá phải khớp tuyệt đối (gồm cả chiêu gấp case hai chiều cho Unicode của marked); cache chỉ sống trong một lần parse để tránh rò rỉ giữa các tài liệu có option khác nhau.

### Tầng 3 — tinh chỉnh

**3.9 Emphasis bằng ngăn xếp delimiter một lượt** (hiệu quả: trung bình trên tài liệu nhiều emphasis; rủi ro: cao)
Thuật toán delimiter stack của CommonMark (commonmark.js, markdown-it, comrak đều dùng) ghép cặp opener/closer trong một lượt tuyến tính, thay cho việc quét tìm closer lặp lại. marked hiện tại đã giảm chi phí bằng cache lần quét closer dùng chung — bắt chước mức đó trước khi thay toàn bộ thuật toán.
Rủi ro: cao — ngữ nghĩa emphasis của marked *không* đồng nhất CommonMark ở mọi ca biên; thay thuật toán là thay hành vi. Chỉ làm khi fuzzing đã phủ dày các ca delimiter (run dài, `_` trong từ, delimiter xen kẽ `*`/`_`).

**3.10 Chống backtracking thảm hoạ** (hiệu quả: không nhanh hơn ở ca thường, cứu ở ca ác ý; rủi ro: thấp)
Không lồng quantifier trên các lớp ký tự giao nhau; đặt trần độ dài cho các vòng quét (nhãn link, đích link); với input kiểu lặp lại một mẫu không hoàn chỉnh hàng nghìn lần, bảo đảm mỗi mẫu thất bại tốn O(1) hoặc O(độ dài mẫu) chứ không quét lại toàn cục. Đây là loại lỗi marked từng phải vá bằng kiểm tra `includes(')')`.
Rủi ro: đặt trần sai có thể cắt mất construct hợp lệ rất dài — trần phải cao hơn mọi ca trong bộ test và tài liệu thật đã biết.

**3.11 Giữ code "JIT-friendly"** (hiệu quả: thấp–trung bình, cộng dồn; rủi ro: thấp)
Hàm nóng nhỏ và đơn hình (luôn nhận cùng kiểu đối số), tránh `try/catch` và `arguments` trong vòng lặp nóng, tránh ghi thuộc tính mới lên object đã tạo, dùng bảng tra `Uint8Array` theo mã ký tự cho phân loại ký tự (là terminator? là khoảng trắng? là dấu câu?) thay cho nhiều phép so sánh rời rạc. Các tối ưu này đơn lẻ nhỏ nhưng nhân lên trên hàng triệu ký tự.

## 4. Benchmark đáng tin và chiến lược giữ khớp tuyệt đối

### 4.1 Benchmark

Bài học từ thư mục `benchmark/` của markdown-it (chạy từng implementation trong tiến trình riêng, trên cùng bộ samples) và từ chính trải nghiệm của đội (kết quả chấm tính bằng CPU µs trong tiến trình mới):

1. **Tiến trình mới cho mỗi lần đo.** JIT warm-up, cache regex, trạng thái GC và heap đã giãn đều làm sai lệch số đo trong cùng tiến trình. Spawn `node` mới cho mỗi (implementation × sample × lần lặp); con số chính là CPU time của tiến trình con (qua `process.cpuUsage()` tự báo ra, hoặc thời gian CPU của hệ điều hành), không chỉ wall-clock.
2. **Tách warm-up khỏi đo chính.** Chạy 1–2 lượt bỏ đi để JIT biên dịch xong, rồi đo các lượt sau; nếu bài thi chấm bằng tiến trình lạnh một lần duy nhất thì cũng phải đo thêm kịch bản lạnh (chỉ một lần parse ngay sau khi nạp module) — hai kịch bản cho hai con số khác nhau và tối ưu khác nhau (ví dụ: chi phí biên dịch regex lúc khởi tạo chỉ đau ở kịch bản lạnh).
3. **Cùng máy, cùng phiên, chạy xen kẽ.** Đo A-B-A-B trong cùng một buổi để trôi nhiệt/tần số CPU chia đều cho cả hai; báo cáo bằng **trung vị** của ít nhất 15–30 lần chạy, kèm độ lệch, thay vì lấy lần nhanh nhất.
4. **Corpus cố định và đa dạng.** Ghim một bộ sample không đổi: văn xuôi thường, tài liệu nhiều link/bảng/code, tài liệu nhiều entity, list lồng sâu, và các mẫu ác ý (link không đóng, delimiter run dài, đoạn lặp không hoàn chỉnh). Tối ưu chỉ nhìn một sample sẽ thắng sample đó và thua phần còn lại.
5. **Cổng đúng trước cổng nhanh.** Một lần đo chỉ được tính khi output của lần đó đã khớp byte với bản tham chiếu trên toàn corpus (mục 4.2). Nhanh mà sai là 0 điểm.

### 4.2 Giữ khớp tuyệt đối: differential fuzzing

Vì mục tiêu là *byte-exact với marked*, bộ test cố định (720 ca) là chưa đủ — nó chỉ phủ những gì người ra đề đã nghĩ tới. Chiến lược:

1. **Ghim bản tham chiếu.** Cài đúng một phiên bản marked (ví dụ 18.1.3) làm "chuẩn vàng"; mọi so sánh đều so với bản này, vì output của marked có thể trôi giữa các phiên bản. Nâng chuẩn vàng là một quyết định riêng, có ghi chép.
2. **Ba lớp đầu vào so sánh:**
   - Bộ test chính thức có sẵn (spec CommonMark/GFM + test suite của chính marked) — chạy toàn bộ, so từng byte.
   - Tài liệu thật: thu thập README/tài liệu markdown công khai, parse bằng cả hai, so byte. Lớp này bắt các ca tổ hợp mà test đơn vị không có.
   - Fuzz sinh tự động (bên dưới) — chạy liên tục với seed ghi lại được.
3. **Sinh fuzz theo ngữ pháp + đột biến:**
   - Sinh ngẫu nhiên theo ngữ pháp markdown: block ngẫu nhiên (heading/list/table/fence/blockquote...) chứa inline ngẫu nhiên (link/emphasis/entity/code span lồng nhau ở độ sâu giới hạn), để phủ các tổ hợp construct.
   - Đột biến từ tài liệu thật: xoá/chèn/nhân đôi ký tự đặc biệt (`*`, `[`, `]`, `(`, `` ` ``, `|`, `&`, `;`, `#`...), cắt cụt tài liệu ở mọi vị trí quanh biên construct, lặp lại một mẫu N lần (bắt backtracking và lỗi bậc hai).
   - Ưu tiên vùng biên đã biết là mong manh: emphasis lồng nhau, link trong link label, đích link có ngoặc/escape, entity nửa vời, bảng thiếu cột, list ngắt paragraph.
4. **Thu nhỏ ca lỗi tự động.** Khi gặp một diff, tự động rút gọn input (xoá từng đoạn trong khi diff còn tái hiện) để ra ca tối thiểu, lưu vào bộ regression cùng seed. Mọi ca regression từng gặp phải nằm trong bộ test chạy trước mỗi lần benchmark.
5. **Đo độ phủ theo rule.** Ghi lại những rule/nhánh nào của cả hai phía đã chạy trong quá trình fuzz (coverage của phía mình; với marked có thể suy từ loại construct sinh ra). Fuzz "nhiều giờ không ra diff" chỉ có ý nghĩa khi độ phủ construct đã bão hoà — nếu một construct chưa từng được sinh ra, kết luận đúng là "chưa kiểm tra", không phải "đã khớp".

### 4.3 Quy trình làm việc rút ra cho bài thi tốc độ lần sau

1. Viết bản đúng trước (đi theo đúng cấu trúc ngữ nghĩa của bản tham chiếu), đạt khớp tuyệt đối trên bộ test + fuzz ngắn.
2. Dựng harness benchmark tiến trình-mới và cổng byte-exact ngay từ ngày đầu; không tối ưu khi chưa có số đo.
3. Tối ưu theo thứ tự tầng 1 → 2 → 3 ở mục 3; mỗi bước một thay đổi, đo lại, chạy lại fuzz; bước nào làm xuất hiện diff thì hoặc sửa cho khớp, hoặc bỏ.
4. Để dành ngân sách thời gian cuối cho fuzz dài + các mẫu ác ý, vì ở bài thi thật, mất điểm vì một ca biên lạ thường đắt hơn chậm thêm vài phần trăm.
