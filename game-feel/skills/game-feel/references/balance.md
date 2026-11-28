# Cân bằng

Một lượt rà cả game, khác với tra một giá trị. Số thuần ở [numbers.md](numbers.md) §7; cách đặt và cách kiểm ở đây.

## Mục lục
1. Đòn bẩy có khoảng an toàn
2. Độ khó tính từ sức mạnh người chơi
3. Rà lệch đường cong
4. Phép thử chiến lược thống trị
5. Nguồn và bể chứa tài nguyên
6. Thử biên công thức
7. Khi nào dừng

Nhãn nguồn dùng đúng như `numbers.md`. Nguồn dẫn trong file này:

| Viết tắt | Đường dẫn trong repo nguồn |
|---|---|
| CCGS `difficulty-curve` | `.claude/docs/templates/difficulty-curve.md:50-56, 114, 132, 147, 158, 195-199` |
| CCGS `economy-model` | `.claude/docs/templates/economy-model.md:60, 89-90` |
| CCGS `design-holism` | `.claude/skills/review-all-gdds/references/3-design-holism.md:52-65, 69-88, 99-106, 132-136` |
| CCGS `design-review` | `.claude/skills/design-review/SKILL.md:191-206, 269` |
| CCGS `design-system` | `.claude/skills/design-system/references/4-section-design.md:251-256, 285, 343` |
| CCGS `team-combat` | `.claude/skills/team-combat/SKILL.md:188` |
| CCGS `team-level` | `.claude/skills/team-level/SKILL.md:197` |
| `archetype-survivor` | `scenario-playable-ads/references/archetype-survivor.md:49` |
| `archetype-tower-defense` | `scenario-playable-ads/references/archetype-tower-defense.md:59-68` |

Phần lớn số của CCGS nằm trong ngoặc vuông ở template, nghĩa là **số mẫu, không phải khuyến nghị**.

## Quy tắc trước khi bắt đầu

1. **Không bịa số cân bằng.** Nguồn nói: đừng tự đặt giá trị công thức hay số cân bằng khi chưa có người biết thể loại đó xem, vì người dùng không đánh giá được một con số thô. `[tham khảo: CCGS design-system:285]` Hệ quả tôi thêm: mỗi giá trị đề xuất phải kèm lý do và khoảng an toàn. `[suy luận]`
2. **Mọi giá trị chỉnh được phải lộ ra và đọc từ dữ liệu**, không viết cứng trong logic. `[tham khảo: CCGS team-combat:188]`
3. **Mỗi công thức kèm bảng biến** (tên · kiểu · khoảng · lấy từ đâu) và **một ví dụ đã tính với số thật**. `[tham khảo: CCGS design-system:251-256]` Núm chỉnh đi kèm khoảng an toàn. `[tham khảo: CCGS design-system:343]`
4. Cân bằng là nhóm C trong [playtest.md](playtest.md) §1 — máy đo được. Riêng câu "khó vừa chưa" là nhóm D, chỉ người chơi trả lời.

## 1. Đòn bẩy có khoảng an toàn

Mỗi núm chỉnh ghi đủ bốn cột. Thiếu hai cột cuối thì đó không phải đòn bẩy, chỉ là một con số.

| Khóa trong file số liệu | Khoảng an toàn | Dưới ngưỡng này hỏng vì | Trên ngưỡng này hỏng vì |
|---|---|---|---|
| | | | |

Bảng không chép giá trị: giá trị chỉ nằm ở file số liệu. Dự án dùng `blueprint` thì bảng này đặt ở `design/gameplay.md`; không thì đặt đầu nhật ký tinh chỉnh.

Ví dụ nguồn cho, **đều là số mẫu trong template** `[tham khảo: CCGS difficulty-curve:195-199]`:

| Núm | Khoảng | Lý do của biên, theo nguồn |
|---|---|---|
| Nhịp giới thiệu cơ chế mới | 5–15 phút | — |
| Giá của một lần thua | 30 giây đến 8 phút | phải tỷ lệ với tần suất chạm trán; thua thường xuyên thì hồi phục phải nhanh |
| Đồng hồ ép tấn công | 1,2–3,0 giây | dưới 1,2 giây là dưới ngưỡng phản ứng của người; trên 3,0 giây thì thấy thụ động |

Cách kiểm bằng máy: đối chiếu file số liệu (`SKILL.md` §4) với bảng đòn bẩy. Mỗi khóa trong bảng phải có đúng một dòng trong file số liệu và giá trị nằm trong khoảng an toàn; không núm nào viết cứng ở chỗ khác. Núm có trong file mà không có trong bảng cũng là lỗi — nó là số không ai biết vì sao. `[suy luận]`

## 2. Độ khó tính từ sức mạnh người chơi

Đừng đặt máu kẻ địch bằng cảm tính. Tính ngược từ sức mạnh người chơi tại thời điểm đó. Nguồn có **hai cách khác nhau**, đừng trộn.

**Cách A — theo DPS, cho kẻ địch gặp giữa trận.** Máu kẻ địch mạnh = 5 × DPS ước tính của người chơi lúc đó. `[tham khảo: archetype-survivor:49 — quy tắc thiết kế, không kèm quét hệ số]`

**Cách B — theo tổng sát thương dọc đường, cho boss cuối hoặc mục tiêu phải chặn.** `[đã kiểm: archetype-tower-defense:59-68, bot chơi tự động, đo bằng px]`

1. Cho bot chơi và đo **D** = tổng sát thương người chơi gây được dọc đường đi của mục tiêu.
2. Đặt máu mục tiêu = `max(30, D × f)`.
3. Quét f và xem mục tiêu chết cách đích bao xa:

| f | Mục tiêu chết cách đích | Nghĩa |
|---|---|---|
| 0,85 | 488 px | quá dễ |
| 0,95 | 282 px | dễ |
| 1,0 | 85–230 px | thắng thoải mái |
| 1,15 | 4 px | **thắng sát nút** |
| 1,3 | tới đích | thua |

4. Chọn f rồi lùi lại khoảng 15% làm lề an toàn.

**Chú ý chiều:** 1,15 là người chơi **thắng**, chỉ 1,3 mới là thua. Và f nhân với **D**, không nhân với 5 × DPS của cách A.

Nguồn dùng một bot "fail" riêng để kiểm ca suýt thua, không dùng nó để quét f: ở đó máu boss đặt 30, boss còn 73% khi hết lượt. `[đã kiểm: archetype-tower-defense:66-68]`

Cách kiểm bằng máy, phần tôi thêm: chạy bot giỏi và bot dở ở f đã chọn, mỗi cái nhiều lần với seed khác nhau. Bot dở **thắng** một lần nghĩa là quá dễ; bot giỏi **thua** một lần nghĩa là quá khó hoặc còn yếu tố ngẫu nhiên chưa kiểm soát. `[suy luận]`

## 3. Rà lệch đường cong

Lỗi nặng nhất của cân bằng không phải một số sai, mà **hai hệ thống tăng với tốc độ khác nhau**.

Ví dụ nguồn `[tham khảo: CCGS design-holism:132-136]`: máu kẻ địch ×2 mỗi khu, sát thương người chơi +10% mỗi cấp. Tới khu 5, kẻ địch khỏe 32× còn người chơi mạnh ~1,5×. Không một con số nào trong đó sai; cái sai là hai tốc độ.

Cách kiểm bằng máy: lập bảng, mỗi hàng là một mốc tiến trình (khu, cấp, giờ chơi), mỗi cột là một hệ thống có số tăng theo tiến trình (máu địch, sát thương người chơi, phòng thủ, thu nhập, giá cả, số lượng kẻ địch). Tính hệ số tăng của từng cột so với hàng đầu. **Hai cột lệch nhau quá một bậc độ lớn là lỗi.** `[suy luận]`

Năm trục độ khó, để không chỉ tăng một trục `[tham khảo: CCGS difficulty-curve:50-56]`: thao tác (tay có làm nổi không) · kiến thức (có biết phải làm gì không) · tài nguyên (có đủ không) · thời gian (có kịp không) · độ phức tạp quyết định (có quá nhiều lựa chọn cùng lúc không).

Bốn quy tắc hình dáng đường cong `[tham khảo: CCGS difficulty-curve]`:

- **Răng cưa, không dốc đều.** Mỗi đỉnh căng thẳng phải có vùng nghỉ sau nó (`:158`).
- **Không giới thiệu hai cơ chế mới trong cùng một lần chạm trán** (`:114`).
- **Lần thất bại đầu tiên phải dạy được điều gì** (`:132`). Thua mà không hiểu vì sao là lỗi thiết kế, không phải độ khó.
- **Lần đầu người chơi cảm thấy mình giỏi phải nằm trong giờ chơi đầu** (`:147`).

**Ngân sách chú ý:** quá 4 **hệ thống đang chủ động đòi quyết định** là quá tải; thoải mái là 3–4. `[tham khảo: CCGS design-holism:52-65, nguồn ghi "research suggests" nhưng không dẫn nguồn]` Riêng ngưỡng câu đố buộc nhớ hơn 3 trạng thái cùng lúc là một quy tắc khác, ở file khác, và không có chữ "research". `[tham khảo: CCGS team-level:197]`

Cách kiểm: đếm số hệ thống đang hiện trên HUD và đang đòi hành động trong một phút chơi bất kỳ. `[suy luận]`

## 4. Phép thử chiến lược thống trị

Một chiến lược **thống trị** khi nó vừa thưởng cao vừa rủi ro thấp, hoặc hơn mọi lựa chọn khác ở mọi mặt. Khi đó các lựa chọn còn lại là giả: người chơi giỏi sẽ chỉ dùng một cái, và mọi cân bằng khác thành vô nghĩa. `[tham khảo: CCGS design-holism:69-88]`

Ví dụ nguồn: vũ khí tầm xa gây 80% sát thương của vũ khí cận chiến nhưng không có rủi ro nào — không ai đánh gần nữa.

Cách kiểm bằng máy `[suy luận]`:

1. Liệt kê các chiến lược mà game nói là có (vũ khí, lớp nhân vật, lối chơi, thứ tự mở khóa).
2. Cho bot chơi **từng** chiến lược, mỗi cái nhiều lần, trên cùng bộ kịch bản.
3. So kết quả: thời gian hoàn thành, tỷ lệ thắng, tài nguyên còn lại.
4. Một chiến lược thắng ở **mọi** kịch bản là chiến lược thống trị. Một chiến lược thua ở mọi kịch bản là lựa chọn chết — cũng là lỗi.

Điều kiện đạt: không chiến lược nào thắng mọi kịch bản, và mỗi chiến lược có ít nhất một kịch bản mà nó tốt nhất.

## 5. Nguồn và bể chứa tài nguyên

Mỗi tài nguyên có **nguồn** (chỗ sinh ra) và **bể chứa** (chỗ tiêu đi). Lập bảng đủ hai phía.

| Tài nguyên | Nguồn (sinh bao nhiêu mỗi phút) | Bể chứa (tiêu bao nhiêu) | Tỷ lệ bể chứa / nguồn |
|---|---|---|---|

Tốc độ ở hai cột là số đo từ mô phỏng, không phải giá trị chỉnh được. Có `blueprint` thì bảng đặt ở `design/progression-save.md`.

Tỷ lệ bể chứa trên nguồn khoảng **0,7–0,9**, với lý do của nguồn là "dư nhẹ để người chơi thấy mình giàu". `[tham khảo: CCGS economy-model:60, số mẫu trong template]` Nhận định dưới 0,7 thì tài nguyên dồn lại và mọi giá mất nghĩa, trên 1,0 thì người chơi luôn thiếu và bế tắc: `[suy luận]`.

**Sáu kiểu hỏng nguồn đặt tên** `[tham khảo: CCGS design-holism:99-106]`:

1. Nguồn vô hạn mà không có bể chứa.
2. Có bể chứa mà không có nguồn.
3. Nguồn lớn hơn bể chứa rất nhiều.
4. Bể chứa lớn hơn nguồn rất nhiều.
5. Vòng phản hồi dương (càng giàu càng giàu nhanh hơn).
6. Không có đường bắt kịp cho người chơi tụt lại.

**Ba kiểu tôi thêm, không có trong nguồn** `[suy luận]`:

7. Một tài nguyên đổi được sang mọi tài nguyên khác — nó thành tiền duy nhất, các loại kia là giả.
8. Bể chứa chỉ có ở cuối game, đầu game không tiêu được gì.
9. Thưởng theo thời gian chờ chứ không theo hành động, nên chơi giỏi không khác chơi dở.

Có yếu tố ngẫu nhiên thì có **bảo hiểm xui** (pity timer), đặt theo từng hạng đồ: ví dụ hạng Rare bảo đảm ở lần thứ 10, hạng Legendary ở lần thứ 30. `[tham khảo: CCGS economy-model:89-90, số mẫu trong template]` Không có bảo hiểm thì tỷ lệ 5% vẫn để khoảng 5% người chơi quay 60 lần không ra. `[suy luận: 0,95^60 ≈ 4,6%]`

Cách kiểm bằng máy `[suy luận]`: mô phỏng 1.000 lượt chơi đọc đúng file hằng số, ghi lại tồn kho từng tài nguyên theo thời gian. Tồn kho tăng đơn điệu đến hết là nguồn thiếu bể chứa; tồn kho về 0 rồi nằm đó là bế tắc. Có ngẫu nhiên thì ghi cả phân bố, không chỉ trung bình: xem người xui nhất trong 1.000 lượt phải chờ bao lâu.

## 6. Thử biên công thức

Phần này máy làm được hoàn toàn và hay bắt được lỗi thật.

Với **mỗi** công thức trong game:

1. Chạy ở giá trị **nhỏ nhất** và **lớn nhất** của từng biến. `[tham khảo: CCGS design-review:269]`
2. Kiểm đầu ra có suy biến không: âm, chia cho 0, vô cực, hoặc một con số vô nghĩa (sát thương 0, giá âm, thời gian hồi dài hơn một ván). `[tham khảo: CCGS design-review:269]`
3. Kiểm giá trị 0, giá trị trống và NaN riêng, vì chúng thường rơi vào nhánh chưa ai viết. `[suy luận]`
4. Đối chiếu giá trị với **danh mục thực thể** (registry) và với mọi chỗ nó xuất hiện: bảng, ghi chú, biến thể. Một giá trị ghi hai số khác nhau ở hai chỗ là lỗi, dù cả hai đều hợp lý. `[tham khảo: CCGS design-review:191-206]`

Cách kiểm: một script chạy từng công thức ở biên và in `RESULT` theo `SKILL.md` §5.1. Không cần mở game.

## 7. Khi nào dừng

Cân bằng không có điểm hoàn hảo, nên phải có điều kiện dừng. Cả mục này là `[suy luận]`.

- Ba lượt rà liên tiếp mà không tìm ra lỗi nào ở §3, §4, §6: dừng, chuyển sang cho người chơi thử.
- Một núm đổi mãi mà số đo không ra khỏi vùng nhiễu 5%: núm đó không phải nguyên nhân. Áp luật dừng ba vòng ở `SKILL.md` §6, rồi tìm chỗ khác.
- Số đo đã đạt nhưng người chơi vẫn nói khó hoặc nhàm: đó là nhóm D ([playtest.md](playtest.md) §1). Đừng đổi thêm số khi chưa hỏi được câu cụ thể "chỗ nào, lúc nào".
- Mọi lần đổi ghi một dòng vào nhật ký tinh chỉnh (`SKILL.md` §4). Không có nhật ký thì lượt rà sau sẽ thử lại đúng những thứ đã thử.
