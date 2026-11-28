# Kiểm và chơi thử

Cách biết game chạy được, màn qua được, và chỗ nào phải người thật mới kết luận.

## Mục lục
1. Bốn nhóm tiêu chí, chia theo cách kiểm
2. Bot chơi
3. Kiểm ảnh bằng số
4. Ảnh ghép để người nhìn
5. Test phải thấy đỏ
6. Quan sát người chơi
7. Tự chơi thử khi làm một mình
8. Mẫu báo cáo
9. Cái không được tự động hóa

## 1. Bốn nhóm tiêu chí, chia theo cách kiểm

Trước khi kiểm, xếp mỗi tiêu chí vào đúng một nhóm. Nhóm quyết định cách kiểm và mức kết luận được phép. `[tham khảo: Claude-Code-Game-Studios story-done:112-131]`

| Nhóm | Ví dụ | Kiểm bằng | Kết luận được phép |
|---|---|---|---|
| A. Nhìn là biết | file tồn tại, hằng số gameplay nằm trong file dữ liệu chứ không viết cứng | đọc file | `PASS` / `FAIL` |
| B. Thấy trên màn hình | màn hiện đúng, HUD không che vùng chơi, nhân vật xuất hiện | chụp ảnh, mở ảnh ra xem | `OBSERVED` kèm đường dẫn ảnh |
| C. Máy đo được | p95 ms, màn có qua được, thanh máu khớp, không khung hỏng | bot và script (§2, §3) | `PASS` / `FAIL` kèm số |
| D. Phải người chơi | nặng tay hay không, vui hay không, khó vừa chưa | người chơi thật (§6, §7) | `DEFERRED` — không chặn, nhưng không được ghi `PASS` |

Quy tắc: **nhóm D không bao giờ được kết luận từ việc đọc code.** Và nửa "cảm giác" của một tiêu chí nhóm B (ví dụ "cú đánh phải thấy nặng") không chứng minh được bằng ảnh tĩnh — tách ra, ghi `DEFERRED`.

## 2. Bot chơi

Hai bot, **cùng đọc file hằng số** ở `SKILL.md` §4. Bot đọc bản sao số liệu khác với game thì kết quả vô nghĩa.

| Bot | Nhịp thao tác | Phải ra kết quả |
|---|---|---|
| Bot giỏi | 0,3 s giữa hai thao tác | **thắng** |
| Bot dở | 1,6 s | **thua**, nhưng thua sát nút, không thua trắng |

`[đã kiểm: scenario-playable-ads qa_bot.py]`

- Bot không "nhìn màn hình". Bot đọc trạng thái game qua một hàm trạng thái mà game cung cấp, và ghi ý định vào nhân vật như một người chơi. Vì vậy nhân vật phải tách "thân" (nhận ý định) khỏi "não" (quyết định ý định). `[đã kiểm: scenario-godot-gameplay]`
- **Bot dở trả về không có kết quả nghĩa là đường thua chưa được kiểm**, không phải là đạt.
- Vòng lặp bước cố định 1/60 s, `dt` chặn trên 0,05, RNG có seed cố định. Cùng seed phải cho cùng kết quả, kể cả khi chạy nhanh. `[đã kiểm: scenario-playable-ads runtime.js]`
- Khi màn chơi có đường đi, viết thêm một script chạy thử đường đi (không mở game) đọc đúng file hằng số đó. Nó bắt bệ không với tới trước khi dựng gì.

**Điều kiện pass/fail cho "game không tự chơi và không chết đơ"**, chỉ áp cho quảng cáo chơi được và bản demo tự chạy; game có menu và pause không dùng hai ngưỡng 15 s và 2,5 s `[đã kiểm: scenario-playable-ads qa-checks.md]`:

- Không chạm gì: màn hình vẫn đổi ≥3% điểm ảnh trong 1,5 s (game còn sống), nhưng **không tự chơi thay người**.
- Không chạm gì: ra màn kết thúc trong ≤15 s.
- Bấm chơi lại: màn hình đổi ≥15%.
- Không có request mạng ngoài dự kiến, không có lỗi console.
- Bàn tay gợi ý xuất hiện sau 2,5 s, và chỉ **chỉ**, không thao tác hộ.

## 3. Kiểm ảnh bằng số

Chạy **trước** khi nhìn bằng mắt. Lý do: một khung toàn trắng từng được duyệt là đạt. `[đã kiểm: scenario-godot-expert, scenario-roblox-expert]`

Cờ khung hỏng và ngưỡng `[tham khảo: ngưỡng do nguồn tự đặt]`:

| Cờ | Điều kiện |
|---|---|
| `all_black` | toàn khung đen |
| `all_white` | toàn khung trắng |
| `uniform` | một màu phẳng |
| `transparent` | nền trong suốt lọt vào ảnh |
| `magenta` | màu khóa nền còn sót |
| `mostly_clipped` | >0,98 luma |
| `mostly_crushed` | <0,02 luma |
| `low_contrast_center` | tương phản vùng giữa thấp |

Mục tiêu lookdev: p95 − p05 của luma > 0,25. Cháy sáng ≤5%, tối sập ≤30%.

Các kiểm này **chỉ bắt khung hỏng, không chấm nghệ thuật**. Đọc PNG bằng Python thuần được, không cần engine, chạy trên Windows.

**Kiểm vòng lặp animation bằng máy:** so độ lệch điểm ảnh giữa khung đầu và khung cuối. <0,5 là sạch; 0,5–0,8 xem lại; >0,8 thì vòng lặp không đóng. `[đã kiểm: scenario-sprite-animation]`

## 4. Ảnh ghép để người nhìn

Ghép nhiều khung thành một tấm rồi **mở ra xem**. Chưa mở thì chưa được nói là xong, và không được tả một tấm ảnh chưa mở.

- Chụp từ camera cố định để so được trước và sau.
- Tấm ghép khoảng 1.600 px là đủ đọc mà không tốn ngữ cảnh.
- Tạm dừng game lúc chụp, nếu không khung bị nhòe.
- Mỗi bản dựng, bước này tìm ra 5–6 lỗi mà danh sách kiểm máy không thấy. `[đã kiểm: scenario-playable-ads]`

**Bằng chứng có thể cũ hơn code.** Lúc chụp ảnh, băm các file đã đổi vào một file dấu (`stamp.txt`; dự án dùng `blueprint` thì đặt ở `design/evidence/`). Lần sau so lại: `CHANGED` / `GONE` / `NO RECEIPT` nghĩa là ảnh có thể đã lỗi thời. Báo cáo điều đó, đừng âm thầm dùng lại ảnh cũ. `[tham khảo: Claude-Code-Game-Studios dev-story:240]`

## 5. Test phải thấy đỏ

Test chưa bao giờ đỏ là test không kiểm gì.

- Phá thân hàm đang kiểm, xem test có fail không, rồi phục hồi. `[đã kiểm: scenario-godot-expert, 126/129 assert đỏ khi cấy lỗi]`
- Mọi chỗ chờ phải có hạn giờ (2 s hoặc 5 s), không chờ vô hạn.
- Assert vào tín hiệu và kết quả công khai, không vào biến nội bộ.
- Số assert mỗi hàm test: ≥3 là bình thường, 1–2 là mỏng, **0 là lỗi chặn** vì test đạt rỗng. `[tham khảo: Claude-Code-Game-Studios test-evidence-review:136-177]`

**Test chập chờn (chạy lúc đạt lúc không)** `[tham khảo: Claude-Code-Game-Studios test-flakiness:119-142]`:

| Tỷ lệ fail | Xử lý |
|---|---|
| >25% số lần chạy | cách ly ngay |
| 5–25% | điều tra |
| 1–5% | theo dõi |

Dưới 3 lần chạy thì mọi kết luận chỉ là nghi ngờ, chưa được cách ly. Nguyên nhân thường gặp: thời điểm và async, phụ thuộc thứ tự, seed random, so sánh số thực bằng `==`, cảnh chưa sẵn sàng (thiếu chờ 1 khung).

## 6. Quan sát người chơi

Dùng khi cần kết luận nhóm D. Tối thiểu 5 người. `[tham khảo: Claude-Code-Game-Studios prototype]`

Giao thức:

1. Phát luật **một lần** rồi im lặng.
2. **Không giúp.** Người chơi vướng là dữ liệu, không phải sự cố cần cứu.
3. Chỉ hỏi một câu: "Cái gì gây bối rối?"
4. Ghi **mọi lúc người chơi ngập ngừng**, kèm chỗ và thời điểm.
5. Mỗi vòng dùng người mới. Người đã chơi không còn là người mới.

**Từ 3 người trở lên cùng vướng một chỗ thì luật chỗ đó hỏng**, không phải người chơi dở. Dưới 3 người thì chưa đủ để kết luận.

Nếu dự án dùng `blueprint`: cổng beta của nó đòi ≥3 buổi chơi thử có ghi chép và "không chỗ nào quá nửa số người chơi bị kẹt mà không biết vì sao". Giao thức trên là cách lấy số đó.

## 7. Tự chơi thử khi làm một mình

`[tham khảo: Claude-Code-Game-Studios vertical-slice:160-188]`

- **Nghỉ 2–3 ngày rồi chơi lại.** Trong 2–3 ngày đó làm việc khác; quay lại mới thấy được như người mới.
- Chơi một mạch từ đầu, không sửa gì giữa đường, và ghi mọi lúc mình ngập ngừng.
- Quay màn hình (OBS) rồi xem lại, vì lúc chơi không kịp ghi.
- Nhờ người khác chơi và **nói ra suy nghĩ** trong lúc chơi; hoặc nhờ họ quay lại rồi gửi.
- Gửi bản chơi được lên itch.io, r/playmygame, hoặc một Discord về gamedev để lấy người lạ.

## 8. Mẫu báo cáo

Mỗi lần kiểm, báo cáo đúng khuôn này. Nhóm ở §1 quyết định mục: A và C vào Verified, B vào Observed, D vào Deferred; điều suy ra mà chưa chạy vào Assumed.

```
## Đã đổi
<giá trị>: <cũ> → <mới> · lý do

## Verified (đã chạy, có số)
- <việc>: <số đo> · <lệnh hoặc đường dẫn bằng chứng>

## Observed (đã mở ảnh ra xem)
- <việc>: <thấy gì> · <đường dẫn ảnh>

## Assumed (suy ra, chưa chạy)
- <việc>: <vì sao tin>

## NOT ASSESSED (chưa kiểm)
- <việc>: <vì sao chưa>

## Deferred cho người chơi
- <việc>: <câu hỏi cụ thể cần người dùng trả lời sau khi chơi>

## Việc tiếp theo
<một việc>
```

Quy tắc chấm `[tham khảo: Claude-Code-Game-Studios team-qa, story-done]`:

- `NOT ASSESSED` xếp **trên** `PASS` và **dưới** `FAIL`. Thiếu dữ liệu không bao giờ mặc định thành cho qua.
- Không có đầu vào thì kết quả là `NOT ASSESSED`, không phải đạt. Chạy audit trên dự án trống rồi báo "0 lỗi" là xanh giả.
- Người dùng nói "có" cho một tiêu chí nhóm B mà không có ảnh còn trên đĩa thì đó là lời khẳng định, không phải quan sát.
- Mô tả một phép kiểm không phải là bằng chứng đã kiểm.
- Kết quả người thử chưa đưa thì **không điền hộ**.
- Lý do `N/A` phải nói vì sao không có gì quan sát được. "Đây là việc logic" không được chấp nhận.

## 9. Cái không được tự động hóa

Ba nguồn độc lập đều ghi cùng một điều: cảm giác chơi không tự động hóa được. Cụ thể, các mục sau luôn là nhóm D:

- nặng tay, trôi, nhạy, cứng;
- vui, nhàm, căng, hả;
- độ khó vừa hay không;
- âm thanh nghe có đúng không (mức độ to thì đo được, "nghe hay" thì không);
- độ trung thực hình ảnh và cảm nhận thẩm mỹ.

Với các mục đó, việc của skill là: đặt số, chạy bot, chụp ảnh, rồi **hỏi một câu cụ thể** cho người dùng trả lời sau khi chơi. Không bao giờ tự kết luận.
