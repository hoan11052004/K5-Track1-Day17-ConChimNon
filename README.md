# 1 — Case đã chọn

## Case 3 — Ví điện tử: Chuyển tiền bằng một câu

Trên ví điện tử có ô **"Nói hoặc gõ"**. Người dùng gõ hoặc nói một câu, ví dụ "chuyển 200 nghìn cho Lan tiền cơm hôm qua". AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: 1. Nhận ra người nhận. 2. Điền số tiền và lời nhắn. 3. Hiện màn xác nhận đã điền sẵn. 4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

| Thành phần | Solution đã mô tả |
|---|---|
| Trigger | Người dùng gõ hoặc nói một câu lệnh chuyển tiền |
| Input | Câu lệnh, danh bạ, lịch sử chuyển tiền |
| AI action | Hiểu câu lệnh, chọn người nhận, điền số tiền |
| Output | Lệnh chuyển tiền đã điền sẵn |
| User control | Người dùng xem lại và xác nhận trước khi chuyển |

---

# 2 — Problem Hypothesis

**Lab ngày 17 · Chặng 1 — Đặt giả thuyết (60 phút)**
**Nhóm:** ConChimNon · **Case đã chọn:** Case 3 — Ví điện tử: Chuyển tiền bằng một câu

> Chuỗi suy luận: **Solution → Change → Actor → Situation & Job → Pain → Evidence**
> Mọi nội dung dưới đây là **hypothesis**, chưa phải fact về user.

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Solution directive (nguyên văn):**
> Trên ví điện tử có ô **"Nói hoặc gõ"**. Người dùng gõ hoặc nói một câu, ví dụ "chuyển 200 nghìn cho Lan tiền cơm hôm qua". AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: 1. Nhận ra người nhận. 2. Điền số tiền và lời nhắn. 3. Hiện màn xác nhận đã điền sẵn. 4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

| Thành phần | Solution đã mô tả |
|---|---|
| Trigger | Người dùng gõ hoặc nói một câu lệnh chuyển tiền |
| Input | Câu lệnh, danh bạ, lịch sử chuyển tiền |
| AI action | Hiểu câu lệnh, chọn người nhận, điền số tiền |
| Output | Lệnh chuyển tiền đã điền sẵn |
| User control | Người dùng xem lại và xác nhận trước khi chuyển |

**Phần đang mô tả giao diện / feature / công nghệ:** ô "Nói hoặc gõ", nhận diện giọng nói, AI hiểu ngôn ngữ tự nhiên, màn xác nhận điền sẵn, PIN/vân tay.

**Capability trung tính:**
> Giúp người dùng **trả tiền cho một người quen đúng người, đúng số tiền, đúng lúc** mà tốn ít công sức và ít rủi ro nhầm lẫn hơn hiện tại.

*Ghi chú:* Cách triển khai được giao (câu lệnh ngôn ngữ tự nhiên) không phải cách duy nhất — "chuyển lại", gợi ý người nhận gần đây, chia hoá đơn, QR... cũng có thể tạo ra cùng capability (xem Parking Lot).

---

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

**Solution → User mô tả giao dịch bằng một câu thay vì tự tìm người nhận & nhập form → User chỉ kiểm tra lại thay vì nhập liệu, chuyển xong nhanh hơn và ít nhầm hơn → Outcome**

**Các thay đổi được kỳ vọng:**
1. **Biết/làm được gì khác:** User không cần nhớ STK/số điện thoại, không phải lục danh bạ hay lịch sử; chỉ cần nói ý định.
2. **Hành vi thay đổi:** User chuyển tiền ngay khi nhớ ra (kể cả lúc đang bận, đang đi đường) thay vì để "lát nữa"; chuyển các khoản nhỏ giữa bạn bè qua ví thay vì tiền mặt/app ngân hàng.
3. **Trạng thái/kết quả thay đổi:** Thời gian hoàn tất giao dịch giảm, tỷ lệ bỏ dở và chuyển nhầm người giảm; tần suất giao dịch P2P trong ví tăng.

**Output vs Outcome:**
- *Output (team tạo ra):* ô nhập câu lệnh, lệnh chuyển tiền điền sẵn, màn xác nhận.
- *Outcome (team chỉ ảnh hưởng):* user thực sự chuyển nhanh/đúng hơn, tin tưởng dùng lại, chọn ví này cho giao dịch P2P.

**Nếu user không đổi hành vi** (vẫn mở form thủ công vì quen tay, hoặc không tin AI chọn đúng người) → solution không tạo ra outcome, chỉ thêm một cách nhập nữa.

---

## 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người chuyển tiền** (dùng ví thường xuyên, hay chuyển khoản nhỏ cho bạn bè/đồng nghiệp) | Trả lại tiền cơm, góp tiền, trả nợ nhỏ | Mất thời gian tìm người nhận, trùng tên, quên số tiền, quên trả, chuyển nhầm | Trả nhanh, đúng, không quên, giữ được quan hệ |
| **Người nhận** (Lan) | Đã trả hộ, chờ được trả lại | Bị trả muộn/quên, ngại nhắc nợ, khó đối soát khoản nào đã trả | Nhận tiền đúng lúc, lời nhắn rõ ràng để đối soát |
| **Người lớn tuổi / ít rành công nghệ** | Chuyển tiền cho con cháu, người thân | Thao tác nhiều bước khó, sợ bấm nhầm, phải nhờ người khác | Có thể tự chuyển tiền bằng lời nói |
| **Ví điện tử (business, CSKH, risk)** | Vận hành giao dịch, xử lý khiếu nại | Chuyển nhầm → khiếu nại, chi phí CSKH; rủi ro gian lận khi AI "đoán" người nhận | Tăng tần suất giao dịch, giữ chân user, giảm khiếu nại |
| **Ngân hàng / app đối thủ** | Cạnh tranh giao dịch P2P | Mất giao dịch nếu ví tiện hơn | (gián tiếp) |

*Lưu ý:* Người dùng feature (người chuyển) có thể **không** phải người sở hữu pain chính — người nhận (bị trả muộn, ngại nhắc) có thể mới là người chịu hậu quả lớn hơn.

**Actor nhóm chọn để điều tra trước:** Người chuyển tiền thường xuyên chuyển các khoản nhỏ cho bạn bè/đồng nghiệp (chia tiền ăn, góp tiền, trả hộ).

**Vì sao chọn nhánh này:** Đây là người trực tiếp dùng solution và phải thay đổi hành vi để outcome xảy ra; tình huống "trả tiền cơm" lặp lại nhiều lần mỗi tuần nên dễ tìm người để phỏng vấn và dễ có sự kiện gần đây. Nhánh người nhận và người lớn tuổi được giữ lại để kiểm tra sau.

---

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

**Tình huống bắt đầu:** Hôm qua đi ăn trưa với đồng nghiệp, Lan trả hộ 200k. Hôm nay (đang ngồi xe/đang làm việc) user chợt nhớ ra mình còn nợ Lan.
→ **User muốn hoàn thành việc gì:** Trả lại Lan đúng 200k, kèm ghi chú để Lan biết là tiền cơm, trước khi quên hoặc trước khi Lan phải nhắc.
→ **Hiện tại họ làm như thế nào:** Mở ví → Chuyển tiền → tìm "Lan" trong danh bạ/lịch sử (có thể có 2–3 người tên Lan) → nhập số tiền → gõ lời nhắn → nhập PIN. Hoặc ghi nhớ "lát về chuyển", hoặc mở Zalo hỏi lại số tài khoản/số tiền.
→ **Điểm bắt đầu gặp vướng mắc:** Lúc đang bận/không tiện thao tác nhiều bước; lúc phải xác định đúng "Lan nào"; lúc không nhớ chính xác số tiền phải trả.

**Mô tả Situation & Job:**
> Khi **vừa nhớ ra mình còn nợ một người quen một khoản nhỏ (tiền cơm, tiền góp)**, **người dùng ví** đang cố **trả lại đúng người, đúng số tiền, kèm ghi chú** bằng cách **mở app, tự tìm người nhận trong danh bạ/lịch sử, nhập số tiền và lời nhắn rồi xác nhận PIN** — hoặc tạm ghi nhớ để chuyển sau.

**JTBD Hypothesis:**
> Khi **tôi vừa nhớ ra mình còn nợ bạn bè/đồng nghiệp một khoản nhỏ**, tôi muốn **trả lại ngay, đúng người và đúng số tiền mà không phải dừng việc đang làm quá lâu**, để có thể **không quên, không để người ta phải nhắc và giữ được sự sòng phẳng trong quan hệ**.

*(Job này vẫn tồn tại nếu bỏ AI và ví khỏi bối cảnh — trước đây người ta trả tiền mặt hoặc chuyển khoản ngân hàng.)*

---

## 5. Pain — Viết các cách giải thích cạnh tranh

**Pain Hypothesis A — Friction thao tác:**
> Khi **vừa nhớ ra cần trả một khoản nhỏ cho người quen lúc đang bận**, **người dùng ví** gặp khó khăn trong việc **trả lại ngay** vì **quy trình chuyển tiền nhiều bước (tìm người nhận, phân biệt người trùng tên, nhập số tiền, gõ lời nhắn) tốn thời gian và sự chú ý**, dẫn đến **trì hoãn "để lát chuyển", rồi quên, trả muộn hoặc chuyển nhầm người**.

**Pain Hypothesis B — cách giải thích cạnh tranh: Vấn đề là ghi nhớ/theo dõi khoản nợ, không phải thao tác:**
> Khi **đi ăn/chi tiêu chung với nhiều người và có người trả hộ**, **người dùng ví** gặp khó khăn trong việc **trả lại đúng và đủ** vì **không có chỗ ghi lại ai đã trả hộ, bao nhiêu, mình đã trả chưa (phải nhớ trong đầu hoặc lục lại tin nhắn)**, dẫn đến **quên trả, trả sai số tiền, người nhận ngại phải nhắc và quan hệ bị ảnh hưởng**.

*Cách giải thích thứ ba (giữ lại để theo dõi):* User không chậm vì nhiều bước mà vì **sợ chuyển nhầm** (thiếu niềm tin) — nếu đúng, một câu lệnh AI "đoán" người nhận có thể làm pain nặng hơn.

**Giả thuyết nhóm chọn để điều tra trước:** **A**

**Lý do chọn:** A là giả định ngầm mà solution directive đang dựa vào ("chuyển bằng một câu" chỉ có giá trị nếu thao tác là barrier chính). Kiểm tra A trước cho phép nhóm xác nhận hoặc bác bỏ trực tiếp tiền đề của directive. Nếu evidence cho thấy user chuyển nhanh mà vẫn quên/trả muộn, nhóm chuyển sang B. Trong phỏng vấn sẽ hỏi song song các dấu hiệu của B để không bỏ sót.

---

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | User kể được một lần gần đây (trong 1–2 tuần) phải trả lại tiền cho người quen qua ví, có trình tự cụ thể (ở đâu, lúc nào, làm gì) | User hầu như không chuyển P2P qua ví; chủ yếu dùng app ngân hàng hoặc tiền mặt; không nhớ được lần nào cụ thể |
| **Pain có ý nghĩa** | User từng trì hoãn vì "đang bận, lát chuyển"; từng mất thời gian tìm đúng người; từng chuyển nhầm hoặc suýt nhầm vì trùng tên | User chuyển trong < 30 giây, không thấy phiền; lý do trả muộn là quên chứ không phải vì thao tác (→ nghiêng về B) |
| **Workaround tồn tại** | Dùng "chuyển lại" từ lịch sử, lưu biệt danh "Lan cty", chụp màn hình STK, ghi chú điện thoại, hẹn "cuối tuần chuyển một thể" | Không có workaround nào — vì không có vấn đề cần giải quyết |
| **Consequence tồn tại** | Đã từng quên trả, bị nhắc nợ, ngại ngùng; từng chuyển nhầm phải liên hệ CSKH/xin lại tiền | Trả muộn vài ngày không gây hậu quả gì; người nhận không quan tâm |
| **Pattern có lặp** | Tình huống xảy ra hàng tuần (ăn trưa, góp quỹ, mua chung); nhiều user khác nhau kể cùng một kiểu vướng mắc | Chỉ xảy ra vài lần/năm; chỉ một vài user cá biệt gặp phải |

---

## Chốt Problem Hypothesis và park solution

**Problem Hypothesis nhóm mang sang Chặng 2:**
> Những người dùng ví thường xuyên trả lại các khoản nhỏ cho bạn bè/đồng nghiệp (tiền cơm, tiền góp) **hay trì hoãn việc chuyển tiền khi đang bận**, vì quy trình chuyển hiện tại đòi hỏi nhiều bước và sự chú ý (tìm đúng người nhận, nhập số tiền, lời nhắn); việc trì hoãn này dẫn đến **quên trả, trả muộn hoặc chuyển nhầm**, gây ngại ngùng trong quan hệ và phát sinh khiếu nại.

**Điều gì phải đúng để giả thuyết đứng vững:**
- Tình huống trả tiền nhỏ cho người quen qua ví xảy ra đủ thường xuyên (hàng tuần).
- Thời gian/công sức thao tác là lý do chính khiến user trì hoãn (không phải chỉ vì quên).
- Có hậu quả quan sát được: đã từng quên, bị nhắc, hoặc chuyển nhầm.
- User đã có workaround (chuyển lại, biệt danh, ghi chú) — cho thấy họ chủ động tìm cách giảm friction.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
- User chuyển tiền nhanh và không thấy phiền; nguyên nhân trả muộn là **quên khoản nợ** → chuyển sang Pain B (vấn đề ghi nhớ/theo dõi).
- User nói lo ngại lớn nhất là **chuyển nhầm / mất tiền** → vấn đề là niềm tin, không phải tốc độ; solution "AI đoán người nhận" có thể phản tác dụng.
- Giao dịch P2P nhỏ chủ yếu diễn ra trên app ngân hàng (chuyển khoản miễn phí, QR) chứ không phải ví → actor/kênh sai.
- Pain thật nằm ở **người nhận** (ngại nhắc nợ) hơn là người chuyển → đổi actor.

**Solution Parking Lot** (chưa đánh giá, chỉ ghi lại để không chi phối chặng điều tra):

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | Ô "Nói hoặc gõ" — câu lệnh ngôn ngữ tự nhiên điền sẵn lệnh chuyển (directive gốc) | AI |
| 2 | Nút "Chuyển lại" / gợi ý người nhận gần đây kèm số tiền và lời nhắn của lần trước | Không AI |
| 3 | Biệt danh + ảnh đại diện + 4 số cuối STK trên danh bạ để phân biệt người trùng tên | Không AI |
| 4 | Tính năng chia hoá đơn / "ghi nợ": người trả hộ tạo yêu cầu thanh toán, người nợ bấm 1 lần để trả | Không AI |
| 5 | Nhắc nợ thông minh: phát hiện bữa ăn chung/khoản trả hộ từ lịch sử và nhắc đúng lúc kèm lệnh điền sẵn | AI |
| 6 | Chụp hoá đơn → AI đọc và chia tiền cho từng người trong nhóm | AI |
| 7 | QR cá nhân để quét trả ngay tại chỗ sau bữa ăn | Không AI |

---

### ✅ CHECKPOINT 1 — Tự kiểm tra
- [x] Lần theo đủ chuỗi **Solution → Change → Actor → Situation & Job → Pain → Evidence**
- [x] Có **hai cách giải thích cạnh tranh** (Pain A: friction thao tác · Pain B: ghi nhớ/theo dõi khoản nợ)
- [x] Nói rõ **điều gì có thể làm giả thuyết được chọn trở nên sai**
- [x] Parking lot ≥ 5 hướng, có hướng **không dùng AI**

---

# 3 — Conversation Guide

**Lab ngày 17 · Chặng 2 — Chuẩn bị phỏng vấn (30 phút)**
**Mục tiêu:** chuyển Evidence Map ở Chặng 1 thành một Conversation Guide ngắn, đủ để tìm bằng chứng về pain mà **không** mời user đánh giá solution.

> Problem Hypothesis đang kiểm tra (từ Chặng 1, Pain A): người dùng ví hay **trì hoãn** việc trả lại các khoản nhỏ cho bạn bè/đồng nghiệp vì quy trình chuyển tiền nhiều bước, dẫn đến **quên trả, trả muộn hoặc chuyển nhầm**.
> Giả thuyết cạnh tranh (Pain B): vấn đề thật là **không nhớ / không theo dõi được khoản nợ**, không phải thao tác.

---

## 1. Chốt Big 3

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| 1 | **Tình huống "trả lại khoản nhỏ cho người quen" có thật và lặp lại thường xuyên không?** | Một sự kiện cụ thể trong 1–2 tuần gần đây (ai trả hộ, bao nhiêu, trả lại qua kênh nào); số lần xảy ra trong tháng | User không nhớ được lần nào gần đây; chỉ xảy ra vài lần/năm; chủ yếu trả bằng tiền mặt hoặc app ngân hàng thay vì ví → sai kênh/sai actor |
| 2 | **Khi trả muộn hoặc không trả ngay, nguyên nhân là thao tác chuyển tiền hay là quên khoản nợ?** ⚠️ *Câu hỏi "đáng sợ"* | Khoảng thời gian từ lúc nhớ ra đến lúc chuyển; lý do họ tự kể cho việc hoãn ("đang bận, nhiều bước" vs "quên mất"); bước nào tốn thời gian nhất | User chuyển ngay khi nhớ ra, mất < 30 giây, không thấy phiền; lý do trả muộn là **quên** → Pain A yếu đi, chuyển sang Pain B |
| 3 | **Đã có workaround và hậu quả thực tế nào chưa?** | Workaround đang dùng (chuyển lại từ lịch sử, đặt biệt danh, ghi chú điện thoại, gom cuối tuần trả một thể); từng bị nhắc nợ, ngại ngùng, chuyển nhầm phải gọi CSKH / xin lại tiền | Không có workaround, không có hậu quả nào đáng kể; người nhận cũng không quan tâm trả muộn → chỉ là bất tiện nhỏ, pain không đủ đáng giải |

---

## 2. Conversation Guide

### Tiêu chí tuyển người
Chúng tôi cần nói chuyện với người đã **trả lại tiền (qua ví điện tử hoặc chuyển khoản) cho bạn bè/đồng nghiệp/người thân một khoản nhỏ mà người đó đã trả hộ hoặc chi chung** trong vòng **14 ngày** gần đây.

*Ưu tiên:* người dùng ví điện tử ít nhất vài lần mỗi tuần; có cả người hay đi ăn/chi chung theo nhóm.

### Recruitment check
> "Trong 2 tuần vừa rồi, có lần nào bạn phải trả lại tiền cho ai đó vì họ đã trả hộ hoặc mình chia tiền chung không? Bạn trả bằng cách nào?"

*(Chỉ dùng để chọn đúng người — không tính là evidence chính.)*

### Lời mở đầu
> "Cảm ơn bạn đã dành 15 phút. Nhóm mình đang tìm hiểu cách mọi người xử lý những khoản tiền nhỏ với bạn bè, đồng nghiệp trong cuộc sống hằng ngày — như đi ăn chung, góp tiền, trả hộ nhau. Không có câu trả lời đúng hay sai, bọn mình chỉ muốn nghe bạn kể lại những gì đã thực sự xảy ra. Mình xin phép ghi chú lại nhé?"

*(Không nhắc ví nào, không nhắc AI, không nhắc "chuyển tiền bằng giọng nói", không xin feedback về tính năng.)*

### Story opener
> "Kể mình nghe về **lần gần nhất** bạn phải trả lại tiền cho một người đã trả hộ bạn hoặc chi chung với bạn? Chuyện đó bắt đầu thế nào?"

### Big 3 Questions

| # | Điều cần học | Câu hỏi sẽ dùng |
|---|---|---|
| 1 | Tình huống có thật và lặp lại | "Trước lần đó, lần gần nhất bạn phải trả lại tiền cho ai đó như vậy là khi nào? Trong tháng vừa rồi chuyện này xảy ra khoảng mấy lần? Lần đó bạn trả bằng gì?" |
| 2 | Nguyên nhân trả muộn: thao tác hay quên ⚠️ | "Từ lúc bạn biết mình cần trả đến lúc bạn thực sự trả là bao lâu? Trong khoảng thời gian đó chuyện gì đã xảy ra? Lúc bắt tay vào trả thì bạn đã làm những bước nào — bước nào mất thời gian nhất?" |
| 3 | Workaround và hậu quả | "Đã có lần nào bạn trả muộn, quên trả hoặc trả nhầm người/nhầm số tiền chưa? Kể mình nghe lần đó. Sau đó bạn đã làm gì để chuyện đó không lặp lại?" |

### Probe bank — chỉ dùng khi cần đào sâu câu chuyện

| Đào vào | Câu hỏi |
|---|---|
| Hành vi | "Lúc đó chuyện gì xảy ra tiếp theo?" · "Bạn đã làm gì?" · "Bạn mở app nào, tìm người nhận bằng cách nào?" |
| Lý do | "Vì sao bạn chọn cách đó?" · "Vì sao lúc đó bạn chưa trả luôn?" |
| Khó khăn | "Phần nào khó nhất?" · "Bạn có từng phải hỏi lại số tài khoản hay số tiền không?" |
| Workaround | "Bạn đã thử cách nào khác chưa?" · "Bạn làm gì để nhớ mình đang nợ ai, bao nhiêu?" |
| Hậu quả | "Việc đó kéo theo hậu quả gì?" · "Người kia có phải nhắc bạn không? Bạn thấy thế nào khi bị nhắc?" |
| Lặp lại | "Lần gần nhất trước đó là khi nào?" |

### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen ("App giờ tiện lắm", "Ý tưởng hay đấy") | **Deflect** | "Cảm ơn bạn! Quay lại lần bạn trả tiền cho [tên] hôm đó — bạn đã làm những gì?" |
| Câu chung chung / lời hứa tương lai ("Mình hay trả ngay mà", "Nếu có cái đó chắc mình sẽ dùng") | **Anchor** | "Lần gần nhất chuyện đó xảy ra là khi nào? Hôm đó cụ thể thế nào?" |
| Ý tưởng / feature request ("Giá mà nói một câu là chuyển được", "Nên có nút nhắc nợ") | **Dig** | "Điều đó giúp bạn làm được gì? Hiện tại bạn đang xử lý chuyện đó ra sao?" |

---

## 3. Tự rà soát và phân công

| Câu hỏi rà soát | Kết quả |
|---|---|
| Có câu nào làm lộ solution không? | ✅ Không — không nhắc ví cụ thể, AI, giọng nói hay "chuyển bằng một câu" |
| Có câu nào hỏi ý kiến hoặc dự đoán tương lai không? | ✅ Không — mọi câu hỏi đều hỏi về chuyện **đã xảy ra** |
| Story opener đã neo vào "lần gần nhất" chưa? | ✅ Có |
| Ba câu hỏi chính có nối với ba điều cần học không? | ✅ Có — mỗi câu Big 3 tương ứng một dòng ở mục 1 |
| Có ít nhất một câu hỏi có thể làm giả thuyết yếu đi không? | ✅ Câu 2 — nếu nguyên nhân là "quên" chứ không phải "nhiều bước", Pain A yếu đi |
| Interviewee đã đáp ứng tiêu chí tuyển chưa? | ⬜ Kiểm tra bằng recruitment check trước mỗi buổi |
| Mỗi thành viên đã biết mình sẽ phỏng vấn ai chưa? | ⬜ Điền bảng phân công bên dưới |

### Phân công phỏng vấn

| Thành viên | Interviewee (mô tả ngắn) | Thời gian | File ghi chép |
|---|---|---|---|
| Nguyễn Quang Thành (2A202604085) |  |  | `interview/2A202604085-notes.md` |
| (2A202603972) |  |  | `interview/2A202603972-notes.md` |
| Nguyễn Việt Hưng (2A202603411) | Sinh viên, hay chuyển tiền cho bạn bè/người thân; lần gần nhất chuyển cho bạn vay lúc đang lái xe |  | `interview/2A202603411-notes.md` |

---

### ✅ CHECKPOINT 2 — Interview-ready
- [x] Guide bắt đầu từ **một sự kiện gần đây** (story opener neo "lần gần nhất")
- [x] Ba câu hỏi chính **nối trực tiếp với Big 3**
- [x] Probe bank đào được **hành vi – workaround – hậu quả**
- [x] **Không để lộ** solution directive

---

# 4 — Insight Summary

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm: ủng hộ / bác bỏ / chưa rõ |
|---|---|---|---|
| Nguyễn Công Hoàn - 2A202603972 | “ngó lại thôi xem là đúng tên chưa, đúng ngân hàng chưa” <br><br> “Bấm một phát là ra như QR luôn, nhưng nó vẫn thêm một bước nên không đủ nhanh bằng QR.”  | Khi chuyển tiền mừng sinh nhật bạn bằng app ngân hàng, người dùng quét QR rồi nhìn lại tên và ngân hàng trước khi chuyển. Họ thấy dùng tài khoản đã lưu chậm hơn QR một bước. Trong lời kể, bước thêm này chỉ xuất hiện khi so sánh hai cách chuyển. | **Chưa rõ.** Nhận xét về bước thêm cho thấy số bước có ảnh hưởng đến cảm nhận về tốc độ. Người dùng đang ở nhà, tiện cầm điện thoại và chưa kể lần nào phải hoãn chuyển vì thao tác (Pain A). Giao dịch mừng sinh nhật cũng chưa cung cấp bằng chứng về việc quên hoặc khó theo dõi khoản nợ (Pain B). |
| Nguyễn Quang Thành | 1. "Ờ mình mở app ngân hàng này và mình đăng nhập với vân tay. Ờ tiếp theo là mình quét mã QR và mình nhập số tiền với mã ngân hàng và quét vân tay để xác thực thêm lần nữa. Và xong phần chuyển tiền rồi." <br><br> 2. "Ờ có, nếu mà với người mà mình hay chuyển thì mình sẽ lưu lại số tài khoản của người đó." | 1. Quy trình có khoảng 5 bước (mở app, vân tay, quét QR, nhập số tiền, vân tay xác nhận), nhưng Huy kể lại **trôi chảy, không dừng lại hay than phiền** ở bước nào. QR đã tự điền người nhận, nên phần dễ sai nhất (chọn đúng người) gần như không còn. Bước còn phải làm tay chỉ là **nhập số tiền**. <br><br> 2. Với **người hay chuyển**, Huy đã có sẵn cách rút gọn là lưu số tài khoản. Nghĩa là nhu cầu "chuyển nhanh cho người quen" có thật, nhưng hiện đã được **tính năng có sẵn của app ngân hàng** đáp ứng, không cần nhập lại thông tin. | **Bác bỏ một phần.** Pain A cho rằng nhiều bước khiến người dùng trì hoãn, trả muộn hoặc chuyển nhầm. Huy không cho thấy thao tác là trở ngại: QR và lưu sẵn số tài khoản đã đủ nhanh, và Huy nói chưa từng chuyển nhầm. Lưu ý: tình huống được kể là **thanh toán ở siêu thị**, không phải trả lại tiền cho người quen. Cũng trong buổi này, Huy kể có lần **chuyển trễ vì quên**, gợi ý Pain B (quên khoản nợ) đáng điều tra hơn. |
| Nguyễn Việt Hưng | 1. "bạn à có gọi điện hỏi vay mình khi mà mình đang trên đường lái xe thì khi mà mình nhận được thông tin thì mình phải dừng xe lại rồi mình thực hiện à các thao tác chuyển tiền cho bạn. Đấy khá mất thời gian." <br><br> 2. "cái vướng mắc nhất là mình đang vội và mình vẫn phải đi tìm, mình mất thời gian tìm lại số tài khoản của bạn mình để mình chuyển." | 1. Yêu cầu chuyển tiền đến **bất ngờ, lúc người dùng đang bận tay** (lái xe). Họ chọn **dừng việc đang làm để chuyển ngay**, không hoãn lại. Cái giá là bị gián đoạn, chứ không phải trả muộn. <br><br> 2. Bước tốn công nhất được kể là **tìm số tài khoản người nhận**, không phải nhập số tiền hay xác nhận. Chưa biết họ tìm ở đâu và vì sao không có sẵn. Câu trả lời này được chọn từ 3 phương án người phỏng vấn đưa sẵn. | **Ủng hộ một phần.** Pain A đúng ở chỗ "tìm người nhận" tốn thời gian và sự chú ý khi đang bận. Nhưng người dùng **vẫn chuyển ngay**, không trì hoãn, không quên, không chuyển nhầm, nên chuỗi hậu quả của Pain A chưa xuất hiện. Lưu ý: đây là tình huống **cho bạn vay**, không phải trả lại khoản nhỏ, và câu hỏi về khó khăn có dẫn dắt. Không có thông tin về Pain B. |

---

# 5 — Reflection

|  | 1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết? | 2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu? | 3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì? |
|---|---|---|---|
| Nguyễn Công Hoàn - 2A202603972 | Khi chuyển tiền mừng sinh nhật bạn, người dùng đang ở nhà, đang lướt Facebook và tiện cầm điện thoại. Họ thấy chọn tài khoản đã lưu mất thêm một bước so với quét QR. Mình chưa thấy bước đó khiến họ trì hoãn (Pain A). Giao dịch mừng sinh nhật cũng chưa giúp mình hiểu họ có quên trả nợ hay không (Pain B). | Hỏi về lần chuyển gần nhất trong tuần giúp người dùng nhớ lại sinh nhật bạn hôm trước. Khi hỏi có cách nào nhanh hơn QR, mình gợi ý sẵn “lưu biệt danh hay chụp màn hình”. Lúc họ nói “nó vẫn thêm một bước”, mình chốt QR nhanh nhất và bỏ lỡ cơ hội hỏi bước đó là gì. | Mình sẽ hỏi người vừa trả lại tiền cho bạn sau một bữa ăn chung: “Từ lúc biết phần tiền của mình đến lúc chuyển, chuyện gì đã xảy ra?” Nếu họ kể đã dùng tài khoản lưu sẵn, mình sẽ nhờ họ kể lại từng thao tác và hỏi bước nào ảnh hưởng đến lần trả đó. |
| Nguyễn Quang Thành - 2A202604085 | Thao tác chuyển tiền **không phải pain**: QR và lưu sẵn số tài khoản đã đủ nhanh, Huy chưa từng chuyển nhầm. Điều mới là Huy kể **"mình có xin nhưng mà mình quên"** và **"không hay check lại họ có chuyển hay không"**. Vấn đề nằm ở việc nhớ và theo dõi khoản nợ (Pain B), không nằm ở số bước (Pain A). | **Giúp kể cụ thể:** "Kể lại từ bước bạn thao tác cho đến khi người ta nhận được tiền" giúp Huy kể đủ 5 bước. **Dẫn dắt:** "Chắc số tiền cũng không lớn đúng không?", "Cũng không sai được đúng không?", và tự gợi ý sẵn "lưu biệt danh". **Bỏ lỡ:** không hỏi tiếp khi Huy nói "mình quên" và "không hay check lại", dù đó là tín hiệu mạnh nhất. | **Hỏi ai:** người hay **ứng tiền trước** cho nhóm (đi ăn, đi chơi), không phải người chỉ trả tiền ở siêu thị. **Hỏi gì:** neo story opener vào **lần gần nhất trả lại tiền cho bạn bè**, rồi đào sâu lần quên chuyển: quên bao lâu, ai nhắc, cảm giác thế nào. Bỏ câu hỏi Có/Không và câu tự trả lời giúp. |
| Nguyễn Việt Hưng - 2A202603411 | Pain không chỉ nằm ở **số bước** mà ở **thời điểm**: yêu cầu chuyển tiền đến lúc người dùng đang lái xe, và bước tìm số tài khoản bắt họ phải dừng lại. Khác với giả định của nhóm, họ **không hoãn** mà chấp nhận gián đoạn để chuyển ngay. Tình huống cũng khác: người dùng là **người cho vay**, không phải người trả lại khoản nợ. | **Giúp kể cụ thể:** "lần gần nhất bạn chuyển là khi nào" và "lúc đó bạn đang làm gì" giúp người dùng kể ra chuyện đang lái xe và phải dừng xe. **Dẫn dắt:** lời mở đầu nói luôn "chuyển tiền qua Voice Chat" (lộ solution); câu hỏi khó khăn đưa sẵn 3 lựa chọn; hai câu cuối hỏi "có sẵn sàng hợp tác với giải pháp không", là câu hỏi tương lai. **Bỏ lỡ:** không hỏi tìm số tài khoản ở đâu, mất bao lâu, vì sao chưa lưu sẵn, số tiền bao nhiêu, và "thường xuyên" là mấy lần. | **Hỏi ai:** người vừa trả lại tiền cho bạn bè, đúng tiêu chí tuyển của nhóm, thay vì người cho vay. **Hỏi gì:** mở đầu theo guide, không nhắc Voice Chat. Thay câu nhiều lựa chọn bằng "Lúc đó bạn đã làm những bước nào? Bước nào mất thời gian nhất?". Khi người dùng nói "tìm lại số tài khoản", hỏi tiếp: "Bạn tìm ở đâu? Lần trước đó có phải tìm như vậy không?". Bỏ các câu hỏi về sự sẵn sàng. |

---

# 6 — AI Support Log

| Thành viên | AI đã giúp gì? | Điểm nào AI làm sai / hời hợt? | Nhóm đã tự sửa thế nào? |
|---|---|---|---|
| Nguyễn Công Hoàn - 2A202603972 | AI soạn kịch bản phỏng vấn, chuyển video phỏng vấn thành dạng text. | AI chưa xác minh được số tiền. Ghi chú ghi “khoảng 3 lít”, còn bản chép ghi “khoảng 300” và thiếu đơn vị. | Bản tổng hợp chỉ ghi mục đích chuyển tiền mừng sinh nhật. Nhận xét về tốc độ dựa trên lời người dùng so sánh hai cách chuyển. Buổi phỏng vấn chưa có số đo thời gian hay ví dụ về việc trả muộn vì bước thêm đó. |
| Nguyễn Quang Thành - 2A202604085 | Chuyển file ghi âm thành **transcript**. Dựng khung bảng cho mục 4, 5, 6. Gợi ý nháp cho Insight Summary và Reflection từ transcript. | Transcript **nghe sai** vài chỗ ("Trách 1" thay vì "Track 1", mã sinh viên bị cắt). File `notes.md` do AI tạo là **cuộc phỏng vấn giả định** về ghi chú, không phải cuộc phỏng vấn thật. Bản nháp insight ban đầu dễ **kết luận rộng** từ một tình huống thanh toán ở siêu thị. | Đối chiếu lại với file ghi âm. **Không dùng** file notes giả định, chỉ dùng transcript thật. Mỗi insight đều kèm **câu nói nguyên văn** của Huy. Ghi rõ là tình huống ở siêu thị, chỉ "bác bỏ một phần" Pain A, không kết luận "đã validated". |
| Nguyễn Việt Hưng - 2A202603411 | Chuyển file ghi âm thành **transcript** và báo cáo tóm tắt. Tách thành file `notes.md` và `transcript.md`, nháp Insight Summary và Reflection. | Báo cáo AI tự thêm mục **"Cơ hội phát triển sản phẩm"** (hands-free, sinh trắc học giọng nói) không có trong lời người dùng, tức là nhảy sang solution. AI viết "thái độ rất tích cực, sẵn sàng hợp tác" như một kết quả, dù đó chỉ là lời hứa tương lai. AI viết điểm đau "không nằm ở nhập sai tiền hay sợ chuyển nhầm", trong khi người dùng chỉ chọn một trong 3 phương án, không bác bỏ hai phương án kia. Mã sinh viên người được phỏng vấn (2A2603366) có thể bị thiếu chữ số. | **Bỏ mục solution** khỏi notes. Ghi rõ lời đồng ý tham gia **không phải evidence**. Ghi chú câu hỏi khó khăn là câu dẫn dắt, nên insight chỉ "ủng hộ một phần" Pain A. Đánh dấu mã sinh viên cần kiểm tra lại với file ghi âm. |
