# Checkpoint 1 — Problem Hypothesis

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
