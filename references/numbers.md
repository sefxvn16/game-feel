# Số khởi điểm

Bảng số để **bắt đầu**, không phải chuẩn. Mọi giá trị ở đây phải đo lại trên game thật rồi chốt vào file thể loại riêng (`archetype-TEMPLATE.md`).

## Mục lục
1. Nhảy, điều khiển và camera
2. Juice
3. Hoạt hình và sprite
4. Hiệu năng và mạng
5. Ngân sách điện thoại
6. Âm thanh
7. Độ khó
8. Đọc được trên màn nhỏ
9. Khoảng trống chưa có nguồn
10. Trạng thái đối chiếu

## Cách đọc nhãn

| Nhãn | Nghĩa |
|---|---|
| `[đã kiểm: nguồn, điều kiện]` | Nguồn đã thật sự chạy và đo, trong điều kiện ghi kèm. **Không có nghĩa là đúng cho game của bạn** — điều kiện khác thì số khác. |
| `[tham khảo]` | Nguồn nêu số nhưng chưa chạy: giá trị khởi điểm tự đặt, số mẫu trong ngoặc vuông của template, lời khuyên chung, dẫn lại từ một game khác, một video, hoặc tài liệu nền tảng. |
| `[suy luận]` | Không có trong nguồn nào. Tự suy ra. Rủi ro cao nhất. |
| `[chưa có nguồn]` | Đã tra, không có. §9. |

Nói số nào với người dùng thì giữ nhãn của nó. Không nâng `[tham khảo]` thành `[đã kiểm]`.

**Phân biệt giá trị và kết quả.** Nhiều dòng `[đã kiểm]` có dạng: giá trị do tác giả chọn, nhưng **tác dụng** của nó thì đo thật. Ví dụ "sửa góc đầu 4 px" là con số chọn, còn "cú chạm 3 px đổi từ 34 px thành 56 px" là số đo. Khi nói với người dùng, nói rõ phần nào là chọn.

Viết tắt nguồn: **S** = `scenario-labs/skills` (thư mục `skills/`), **C** = `Claude-Code-Game-Studios 1.2.0` (thư mục `.claude/`).

## 1. Nhảy, điều khiển và camera

**Tính bằng tick nguyên, không bằng giây thực.** Timer kiểu số thực cho 0,1 s ra 5 tick thay vì 6, và người chơi thấy cứng. `[đã kiểm: S godot/scenario-godot-2d, Godot 4.7.2]`

| Giá trị | Số | Nhãn |
|---|---|---|
| Gravity | 2600 | `[đã kiểm: S scenario-playable-ads, quảng cáo chơi được ~35–45 s, dọc 720×1280, Chromium headless, 19/19 kiểm đạt]` |
| Vận tốc nhảy | −1120 (đỉnh ≈240 px) | như trên |
| Kích thước tile | 60 px; một cú nhảy leo đúng 3 hàng | như trên |
| Nhảy lần hai (air jump) | vy −1060, vx ≤600 | như trên |
| Hồi sinh sau khi chết | 0,8 s | như trên |
| Chiều cao nhảy | 56 px = 3,5 tile, apex 0,35 s | `[đã kiểm: S godot/scenario-godot-2d, Godot 4.7.2 macOS — giá trị là chọn, tác dụng đo thật]` |
| Coyote time | 0,1 s = **6 tick** | như trên |
| Input buffer | 0,1 s = 5 tick | như trên |
| Coyote time (giá trị khác) | 0,15 s; buffer 0,2 s | `[tham khảo: Tarodev, qua S unity/scenario-unity-2d]` |
| Sửa góc đầu (corner correction) | 4 px; đo được: cú chạm 3 px đổi từ 34 px thành 56 px | `[đã kiểm: S godot/scenario-godot-2d]` |
| Jump cut (thả phím giữa cú nhảy) | nhân vy với 0,4 | `[đã kiểm: S godot/scenario-godot-2d — giá trị là chọn]` |
| Tăng tốc tới tốc tối đa | ~6 khung; dừng trong 3 khung | `[tham khảo: Celeste, qua S unity/scenario-unity-2d]` |
| Hitbox gây hại nhỏ hơn hình | lùi 2 px hai bên, 3 px trên | `[đã kiểm: S unity/scenario-unity-2d]` |
| Giảm tốc trên không | 30 → trôi 3,1 đơn vị (24 bước); 240 → dừng sau 3 bước | như trên |

**Quy tắc so le bệ:** với gravity 2600 và nhảy −1120, đặt bệ so le trái–phải mỗi 3 hàng, nếu không cú nhảy cụng bệ phía trên. `[đã kiểm: S scenario-playable-ads]`

**Damp vx khi chạm đất**, nếu không nhân vật trượt khỏi bậc nhỏ. `[đã kiểm: S scenario-playable-ads]`

**Hành động ngay lúc ngón tay chạm xuống** (`pointerdown`), không chờ nhấc lên. Kéo thì tính tương đối, không "dính ngón". `[đã kiểm: S scenario-playable-ads build-lessons]`

**Camera gameplay** `[tham khảo: ví dụ cấu hình, không phải khuyến nghị đo — C docs/engine-reference/unity/plugins/cinemachine.md:100-125 và unreal/plugins/gameplay-camera-system.md:151-158]`: khoảng cách camera 5,0 đơn vị cho góc nhìn thứ ba; damping dọc 0,5; độ trễ bám đặt 0 nghĩa là tức thì. Vùng chết (dead zone) có trong cả hai nguồn nhưng **không kèm số**.

## 2. Juice

| Giá trị | Số | Nhãn |
|---|---|---|
| Hit-stop | 20 ms | `[tham khảo: Jan Willem Nijman]` |
| Hit-stop | 67 ms | `[tham khảo: Celeste]` |
| Hit-stop (dạng time_scale) | 0,05 trong 0,08 s | `[tham khảo: S godot/scenario-godot-vfx, giá trị tự đặt]` |
| Slow-mo khoảnh khắc lớn | 0,35–0,4× | `[đã kiểm: S scenario-playable-ads]` |
| Slow-mo khi boss tới gần | 0,6× ở khoảng 170 px | `[tham khảo: S scenario-playable-ads, tham số thiết kế]` |
| Rung màn hình | 0,30 × 0,22 m ở trauma 1, tắt dần 1,8/s | `[tham khảo: S godot/scenario-godot-vfx, giá trị tự đặt]` |
| Chớp va chạm | ~0,05 s | `[tham khảo: Twist VFX, qua S roblox/scenario-roblox-vfx-audio]` |
| Vệt chém | 0,2–0,3 s | như trên |

**Hai quy tắc cứng:**
- `time_scale` phải về đúng 1,0 sau khi nhiều lần dừng chồng lên nhau. Lỗi này tích lại và game chạy chậm dần. `[đã kiểm: S godot/scenario-godot-vfx]`
- Rung màn hình **luôn có nút tắt**, và mặc định bằng 0 khi người chơi bật "giảm chuyển động". `[tham khảo: S roblox/scenario-roblox-ui]`

**Easing:** cửa sổ 0–0,15 cho chuẩn bị (anticipation), 0,15–0,45 cho vọt quá (overshoot), 0,8–0,95 cho thoát. Squash giữ thể tích: rộng ≈ 1/(sy^0,75). `[tham khảo: S scenario-motion-loops loop-craft.md:71-96]`

## 3. Hoạt hình và sprite

**Số khung giữ để người đọc được** `[tham khảo: S blender/scenario-blender-animation SKILL.md:133-137, maya/scenario-maya-animation SKILL.md:127]`:

| Việc | Số khung |
|---|---|
| Giữ một pose để người đọc được ý | 6 |
| Đổi pose sau khi giữ | 2–3 |
| Settle sau khi dừng | 1–2 |
| Chuẩn bị ngay trước đòn | 1–2 |
| Chạm đất đến khi bàn chân phẳng | 1–2 |
| Chuyển động nhanh nhất cho phép | **3, không bao giờ 1** |
| Phản ứng sau kích thích | ~6 |

**Sprite 2D** `[tham khảo: S scenario-sprite-animation directional-cycles.md:141, mục lời khuyên cơ bản, không kèm phép đo]`:

| Chu kỳ | Số khung | fps |
|---|---|---|
| Đi | 8 | 7–10 |
| Chạy | 6–8 | 9–12 |
| Đứng (idle) | 4–8 | 4–6 |
| Đánh (một lần, không lặp) | 6–10 | 8–12 |

- Nhân vật cao ≥64 px thì sinh ra đẹp; 32–48 px phải chỉnh tay. `[tham khảo]`
- GIF làm tròn thời lượng khung về 10 ms, nên chọn fps chia hết 100. `[đã kiểm: hành vi định dạng GIF, S scenario-sprite-animation SKILL.md:94-95]`
- Hiển thị bằng zoom **nguyên** (1×, 2×, 3×) với bộ lọc nearest. Zoom lẻ làm nhòe pixel.

**Chống trượt chân: bước khung theo quãng đường, không theo thời gian.** 1 khung mỗi 26 px hoặc 1 khung mỗi 34 px. `[đã kiểm: S scenario-playable-ads build-lessons.md:15]` Nhân vật 310–330 px/s và sai lệch ≤3 px: `[tham khảo]`.

**Tốc độ di chuyển tham chiếu:** đi 2 m/s, chạy 4–6 m/s, nước rút 12–15 m/s. `[tham khảo: nguồn ghi "stylized player", Newman — S dcc/maya/scenario-maya-animation SKILL.md:130]`

## 4. Hiệu năng và mạng

**Đo bằng thời gian mỗi khung (ms), không bằng FPS trung bình.** Một khung 410 ms lọt giữa 59 khung 10 ms vẫn thấy giật, mà FPS trung bình vẫn đẹp. `[tham khảo: ví dụ dẫn từ Roblox Learn, qua S roblox/scenario-roblox-performance]`

| Giá trị | Số | Nhãn |
|---|---|---|
| Ngân sách 60 fps | 16,67 ms | `[tham khảo: số học]` |
| Ngân sách 30 fps | 33,33 ms | như trên |
| Hệ số cho điện thoại ("bền vững") | ×0,65 → 10,8 ms @60, 21,7 ms @30 | `[tham khảo: S unity/scenario-unity-mobile, hệ số do tác giả đặt]` |
| Cổng đạt | p95 ≤ ngân sách | `[đã kiểm: S unity/scenario-unity-expert, cách chấm trong ut_stat.py]` |
| Cổng không đạt | trung bình > ngân sách | như trên |
| Cổng đạt (cách khác) | p95 ≤ 1,2 × ngân sách và khung tệ nhất ≤ 2 × ngân sách | `[đã kiểm: S roblox/scenario-roblox-performance, Studio 0.743 macOS]` |
| Định nghĩa "hitch" | khung > 2× trung vị | `[đã kiểm: S godot/scenario-godot-expert, cách chấm trong gd_stat.py]` |
| Hitch cho phép | ≤1% số khung | như trên |
| Ngưỡng nhiễu giữa hai lần đo | 5% | `[đã kiểm: S roblox/scenario-roblox-performance]` |

**Giật khi vào khu vực mới** `[đã kiểm: S godot/scenario-godot-performance-export, Godot 4.7.2 macOS]`: tải đồng bộ cho khung tệ nhất 453 ms khi nguội; tải ở luồng riêng 230 ms nguội, 9,6 ms khi nóng.

**Shader và pipeline:** tháo shader trước (warm-up) giảm 18 lần biên dịch lần đầu xuống 0 `[đã kiểm: S unity/scenario-unity-performance, Unity 6000.3 macOS]`. Một pipeline ~250 ms `[tham khảo: một khung video, qua S unity/scenario-unity-performance]`. Lưu ý: cả hai số này là của **Unity**, không phải Godot; khung đầu vẫn tốn ~250 ms do biên dịch JIT.

**Mỗi lần đo đổi đúng một thứ.** Giảm draw call từ 2.501 xuống 2 cho CPU từ 2,7 xuống 0,35 ms nhưng GPU giữ nguyên 6,2 ms — nếu nghẽn ở GPU thì việc đó vô nghĩa. `[đã kiểm: S godot/scenario-godot-performance-export]`

**Mạng, chỉ khi game nhiều người chơi:**

| Giá trị | Số | Nhãn |
|---|---|---|
| Tick rate mặc định, Unity Netcode | 30 Hz; tốc độ cập nhật phải cao hơn tốc độ bắn | `[tham khảo: tài liệu NGO, qua S unity/scenario-unity-gameplay SKILL.md:130]` |
| Tick rate mặc định, Godot | 60 Hz ở máy chủ | `[tham khảo: S godot/scenario-godot-multiplayer SKILL.md:76]` |
| Độ trễ một chiều ở 30 Hz | 100 ms | `[đã kiểm: S unity/scenario-unity-gameplay expert-notes.md:417]` |
| Ngưỡng người chơi bắt đầu thấy | 200 ms | `[tham khảo: cùng nguồn, SKILL.md:130]` |
| Đã chơi thử ở | 100 ms và 250 ms | `[đã kiểm: S godot/scenario-godot-multiplayer]` |

## 5. Ngân sách điện thoại

Máy đích: điện thoại 2 GB RAM. Đo ở góc nhìn nặng nhất. `[tham khảo: thẻ ngân sách Roblox (McNeill), đo trong Studio trên macOS, chưa chạy trên điện thoại thật]`

| Hạng mục | Ngân sách |
|---|---|
| Draw call | ≤500 |
| Tam giác | ≤500.000 |
| RAM | <1,3 GB (nổ khi quá ~66% của 2 GB) |
| Instance | <150.000 |
| Tải xuống | <50 KB/s |
| Tỷ lệ crash | >2–3% thì phải điều tra |

Một nguồn khác cho hai mức draw call: <2.000 trên PC, <500 trên điện thoại. `[tham khảo: C agents/unity-shader-specialist.md:146]`

**Hạt: ≤100 hạt mỗi GIÂY cho mỗi emitter trên điện thoại** (giới hạn tốc độ sinh, không phải tổng số hạt). `[tham khảo: S roblox/scenario-roblox-vfx-audio]`

**Vùng chạm** `[tham khảo: Apple HIG, Android — mới tra qua kết quả tìm kiếm, chưa đọc trang gốc]`: tối thiểu 44 × 44 pt (iOS) / 48 × 48 dp (Android), hai mục tiêu cách nhau ≥8 dp. Đây là **vùng bấm**, không phải kích thước hình vẽ: phần nhìn thấy được phép nhỏ hơn, thêm padding cho đủ vùng bấm. Quy đổi ≈126 px trên điện thoại và ≈96 px trên máy tính bảng: `[suy luận]`.

**Tương phản chữ** `[tham khảo: W3C WCAG 2.2 SC 1.4.3, đã đọc trang Understanding]`: 4,5:1 cho chữ thường; 3:1 cho chữ lớn, tức ≥18 pt (~24 px) **hoặc ≥14 pt đậm (~18,5 px)**. Phần tử giao diện và đối tượng đồ họa không phải chữ: 3:1 theo SC 1.4.11.

**Lề vùng an toàn theo nền tảng** `[tham khảo: số mẫu trong ngoặc vuông của template — C docs/templates/guidance/hud-design-guide.md:109-118]`:

| Nền tảng | Lề |
|---|---|
| PC cửa sổ | 0% |
| PC toàn màn hình | 3% |
| Steam Deck | 5% |
| Console trên TV | 10% |
| Điện thoại dọc | 15% trên · 10% dưới · 5% hai bên |
| Điện thoại ngang | 15% hai bên trái và phải |

**Bố cục cầm tay** `[tham khảo: S roblox/scenario-roblox-ui, scenario-roblox-gameplay]`: vùng cần analog trái chiếm 40% chiều rộng; nút nhảy 70 px; nút kỹ năng 72 px ở góc phải dưới.

**Nóng máy (thermal throttling)** `[tham khảo: S unity/scenario-unity-mobile và godot/scenario-godot-performance-export, nguồn ghi chưa chạy trên thiết bị]`: chạy 20–30 phút trên máy yếu nhất, nghỉ 10–15 phút giữa hai lần đo. Godot không có API nhiệt, phải ghi `adb shell dumpsys thermalservice` mỗi 10 s.

**Rò bộ nhớ** `[tham khảo: C skills/soak-test/SKILL.md:22-23, 123, 139, 281]`: soak 30 phút đến 4 giờ. Ngưỡng tăng 20% **có điều kiện khác nhau theo engine**: Godot tính sau 15 phút đầu; Unreal tính cả phiên so với mốc T+0; Unity không dùng phần trăm, chỉ kiểm bộ nhớ cấp phát có tăng đơn điệu qua từ 3 mốc trở lên. Phiên quá ngắn thì không được kết luận đạt.

**Xuất Android:** APK arm64 release 26,5 MB, thư viện engine chiếm 24 MB `[đã kiểm: S godot/scenario-godot-performance-export, Godot 4.7.2]`. Giới hạn Play: AAB 200 MB, APK 100 MB `[tham khảo: tài liệu Unity 6.3, qua S unity/scenario-unity-mobile SKILL.md:127]`. Phải xác nhận SHA-256 của bản đã ký khớp keystore, versionCode tăng, cờ debuggable đã tắt — **không tin mã thoát của lệnh xuất**.

## 6. Âm thanh

| Giá trị | Số | Nhãn |
|---|---|---|
| Khoảng cách tối thiểu giữa hai lần phát cùng một tiếng | 0,33 s (≈3 lần/giây) | `[tham khảo: S scenario-playable-ads, khuyến nghị sửa lỗi "súng máy" 12–25 lần/giây, chưa chạy lại]` |
| Hạ nhạc khi cao trào (ducking) | còn 0,12 trong 1,2 s | `[đã kiểm: S scenario-playable-ads idle-arcade.md:71]` |
| Ducking (thông số nén) | ngưỡng −30 dB, tỷ lệ 8, attack 0,01 s, release 0,3 s | `[tham khảo: S roblox/scenario-roblox-vfx-audio, giá trị tự đặt]` |
| Ducking (kết quả đo) | giảm 21 dB | `[đã kiểm: S roblox/scenario-roblox-vfx-audio, Studio 0.743 macOS]` |
| Mục tiêu độ to | −18 LUFS (hiệu ứng, giọng, nhạc), −24 (môi trường) | `[tham khảo: S godot/scenario-godot-audio, giá trị khởi điểm tự đặt]` |
| Đỉnh thật | −1 dBTP | như trên |
| Số bản thu mỗi loại tiếng hay dùng | từ 3 trở lên | `[tham khảo: S godot/scenario-godot-audio SKILL.md:88; C docs/templates/sound-bible.md:71 ghi "tiếng nào phát hơn 3 lần mỗi phút cần từ 3 biến thể"]` |
| Pool giọng | 32 | `[tham khảo: Michael Games, qua S godot/scenario-godot-audio]` |
| Biến thiên cao độ thay cho tạo file mới | 1,0 / 1,12 / 1,25 | `[đã kiểm: S scenario-playable-ads archetype-merge.md:62]` |
| Bước chân | ~4,4 studs mỗi bước | `[đã kiểm: S roblox, nguồn ghi "observed"]` |

**Đo bằng đồng hồ mức, không bằng tai.** 200 kẻ địch bắn 10 Hz: gộp bừa cho +32,4 dBFS; có pool 32 giọng còn +8,5; thêm cooldown 25 ms và 4 bản thu còn −13,9 dBFS. `[đã kiểm: S godot/scenario-godot-audio]`

**Quy tắc cứng:** âm thanh nào mang thông tin gameplay thì phải có tín hiệu thị giác, phụ đề hoặc haptic đi kèm; không trạng thái nào chỉ truyền bằng tiếng. `[tham khảo: C skills/team-audio/SKILL.md:145, 150]` Trong nguồn đây là lỗi chặn **bên trong quy trình của skill đó** (dừng lại cho tới khi người dùng xử lý hoặc chấp nhận rõ ràng khoảng trống), không phải chuẩn chung của ngành.

**Game trên trình duyệt:** âm thanh bị chặn tới lần tương tác đầu. Xem `blueprint` `game.md` §6.

## 7. Độ khó

Phương pháp đặt và rà cân bằng: [balance.md](balance.md). Mục này chỉ giữ số.

**Tính từ sức mạnh người chơi, không đặt tay.** Nguồn có hai cách khác nhau, đừng trộn — xem `balance.md` §2.

| Giá trị | Số | Nhãn |
|---|---|---|
| Máu kẻ địch mạnh, cách A | 5 × DPS ước tính của người chơi lúc đó | `[tham khảo: S scenario-playable-ads archetype-survivor.md:49, quy tắc thiết kế, không kèm quét]` |
| Máu mục tiêu, cách B | `max(30, D × f)` với D = tổng sát thương dọc đường đi | `[đã kiểm: S scenario-playable-ads archetype-tower-defense.md:59-68, bot tự chơi, đo bằng px]` |
| Quét hệ số f | 0,85 → chết cách đích 488 px · 0,95 → 282 px · 1,0 → 85–230 px · 1,15 → 4 px (**thắng sát nút**) · 1,3 → tới đích (thua) | như trên |
| Lề an toàn chọn cuối | ~15% | như trên |

**Điều kiện pass/fail suy từ tham số:**

- Spam đánh: không đòn nào cách đòn trước dưới 0,24 s. `[đã kiểm: S roblox/scenario-roblox-gameplay SKILL.md:108, Studio 0.743 macOS]`
- Khoảng ngắt (hysteresis) cho AI: vào đánh ở khoảng cách 5, rời ở 6,5 — không dùng cùng một ngưỡng cho cả hai chiều. `[đã kiểm: S roblox/scenario-roblox-gameplay SKILL.md:55, 124]`
- Chiều cao nhảy trong ±15% so với v²/2g; khoảng lao trong ±10%; thanh máu = máu/tối đa trong ±0,01 với trễ ≤1 khung; AI vào trạng thái đuổi trong ≤1 s sau khi thấy người chơi. `[tham khảo: S unreal/scenario-unreal-gameplay — engine chưa từng được cài, mọi lệnh ghi "not yet run in Unreal"]`

**Combo mẫu** `[tham khảo: S roblox/scenario-roblox-gameplay SKILL.md:130-133, giá trị tự đặt]`: 3 đòn sát thương 10/12/20, khe 0,30/0,30/0,45 s, cửa sổ nối 0,9 s, choáng 0,35 s, văng 45 đơn vị/s trong 0,2 s.

**Nhịp và leo thang** `[đã kiểm: S scenario-playable-ads unknown-genre.md:74-77, cho lượt chơi 35–45 s]`: 0–2 s chờ người chơi; 2–10 s vòng lặp động từ; 10–25 s leo thang tới cao trào; 25–40 s kết thúc. Cao trào là chỗ "lớn nhất, ồn nhất". Game dài hơn thì nhịp này không áp được, xem `balance.md`.

## 8. Đọc được trên màn nhỏ

| Giá trị | Số | Nhãn |
|---|---|---|
| Vật chính trong khung | ≥4% bề rộng | `[đã kiểm: S scenario-game-ua-ads SKILL.md:84]` |
| Quả bóng trên khung 1080 | 36 px không thấy; 42 px có lõi trắng, viền tối, vệt 7 khung thì thấy | `[tham khảo: S scenario-game-ua-ads concepts.md:370, một concept quảng cáo video]` |
| HUD trên màn 1080 | ≥72 px | `[tham khảo: S scenario-game-ua-ads SKILL.md:208, quy tắc kiểm]` |
| Nhãn chữ | ≥34 px logic | `[đã kiểm: S scenario-playable-ads archetype-crowd-runner.md:104]` |
| Nhãn nhỏ | ≥28 px | `[tham khảo: khuyến nghị sửa lỗi, archetype-lane-shooter.md:130]` |
| Số đối tượng cùng lúc (đám đông) | ≤70 | `[đã kiểm: S scenario-playable-ads archetype-crowd-runner.md:62]` |
| Số đối tượng cùng lúc (bắn theo làn) | ~30 | `[tham khảo: khuyến nghị, archetype-lane-shooter.md:124-125]` |
| Silhouette đọc được ở | 64–128 px | `[tham khảo: S zbrush/scenario-zbrush-stylized, nguồn chưa từng chạy ZBrush]` |
| Tương phản chữ HUD trên mọi nền | 4,5:1 (WCAG AA) | `[tham khảo: số mẫu — C docs/templates/hud-design.md:190]` |
| Tương phản phần tử giao diện không phải chữ | 3:1 | `[tham khảo: C agents/accessibility-specialist.md:68; trùng WCAG SC 1.4.11]` |

**Chữ phải chừa chỗ dãn khi dịch.** Nguồn có **ba giá trị khác nhau ở ít nhất năm chỗ**: +30% (`C skills/team-narrative/SKILL.md:184`, cho tiếng Đức và Phần Lan) · +30–40% (`C agents/localization-lead.md:111`, `C docs/templates/guidance/ux-spec-guide.md:394`) · tối thiểu 40% (`C skills/ux-review/SKILL.md:174`, `C docs/templates/ux-spec.md:327`). Mức tối thiểu mà template đòi là **40%**. `[tham khảo]`

**Không dùng màu làm dấu hiệu duy nhất.** Mọi trạng thái phải có thêm hình, chữ hoặc biểu tượng. `[tham khảo: C skills/team-ui/SKILL.md:198; S roblox/scenario-roblox-ui]`

**Ngân sách HUD:** đặt trước số phần tử tối đa cùng lúc và % màn hình tối đa, rồi xếp hạng từng phần tử: luôn giữ / nên giữ / ẩn được / luôn ẩn. Không phần tử nào che vùng chơi giữa nếu chưa có quy tắc ẩn. Nguồn cho khung và bốn hạng nhưng **không cho giá trị nào**: tự đặt rồi ghi nhãn `[suy luận]`. `[tham khảo: C skills/ux-review/SKILL.md:186-213]`

**Phân biệt giá trị sáng khi bỏ màu** `[tham khảo: S blender/scenario-blender-lighting-rendering SKILL.md:101-102, 138, nguồn ghi "[added], calibrated"]`: tách chủ thể khỏi nền ≥0,10 **đo trên luma hiển thị**; dải giá trị ≥0,30; cháy sáng ≤0,5% diện tích, **chỉ tính ngoài các nguồn phát sáng**.

## 9. Khoảng trống chưa có nguồn

Các mục dưới đây **không có** trong nguồn đã tra. Đặt giá trị thì ghi nhãn `[suy luận]` và nói rõ là đang đoán.

| Mục | Trạng thái |
|---|---|
| Ngưỡng độ trễ input mà người chơi một mình cảm nhận được | `[chưa có nguồn]` — nguồn chỉ có một ví dụ tiêu chí "≤50 ms ở khung hình mục tiêu" (`C agents/qa-tester.md:228`, số mẫu) và câu định tính "không cảm nhận được"; các số 150–200 ms đều là netcode |
| Deadzone khuyến nghị cho cần analog | `[chưa có nguồn]` — chỉ có mặc định Unity 0,125–0,925 cho stick ảo (`S unity/scenario-unity-mobile SKILL.md:135`), là mặc định chứ không phải khuyến nghị |
| So sánh cảm giác giữa cảm ứng, gamepad và chuột | `[chưa có nguồn]` — nguồn chỉ yêu cầu "hỗ trợ cả ba", không so sánh |
| Ngân sách draw call theo hạng điện thoại hoặc model GPU | `[chưa có nguồn]` — chỉ có hai mức PC và điện thoại ở §5, không chia theo hạng máy |
| Số bản thu tối ưu cho mỗi loại tiếng | `[chưa có nguồn]` — chỉ có mức tối thiểu "từ 3 trở lên", xem §6 |
| Số liệu cho game phát sóng / stream | `[chưa có nguồn]` — nằm ngoài phạm vi skill |
| Số đo **hiệu năng** trên Windows | `[chưa có nguồn]` — nguồn tự ghi bộ test sống chỉ chạy trên macOS. Trên Windows chỉ có kiểm **chức năng**: xuất APK debug, xác minh APK, tạo project, chạy bộ kiểm, một phiên chụp cửa sổ (`S godot/scenario-godot-expert traps.md:72-76`, Godot 4.7.2, GitHub-hosted runner, 2026-10-13/14) |

## 10. Trạng thái đối chiếu

Hai lượt đối chiếu độc lập đã chạy trên file này (chỉ đọc, grep từng con số về `đường dẫn:dòng`). Kết quả đã áp vào các nhãn ở trên.

**Lượt một** kiểm phần dẫn `scenario-*`: 10 lỗi nặng và 2 lỗi nhẹ, gồm 7 nhãn gắn quá mức, 1 sai đơn vị (hạt mỗi giây), 1 diễn giải ngược (chiều hệ số độ khó), 2 sai engine, 1 dòng không có nguồn.

**Lượt hai** kiểm phần dẫn Claude-Code-Game-Studios và mục 9: không có nhãn gắn quá mức và không có số chép sai, nhưng có 2 lỗi dẫn sai file, 1 khẳng định sai sự kiện ("hai chỗ" thực ra là năm chỗ với ba giá trị), 1 thiếu điều kiện (ngưỡng soak khác nhau theo engine), và **4 mục của §9 thật ra có nguồn**: tick rate, lề vùng an toàn theo %, camera gameplay, tương phản HUD. Cả bốn đã chuyển ra khỏi §9.

**Vẫn chưa đối chiếu, không được coi là đúng:**

- 44 pt của Apple và 48 dp của Android: mới tra qua kết quả tìm kiếm, chưa đọc được trang gốc.
- Các cách diễn đạt khác của từng mục §9 (lượt hai grep rộng nhưng không toàn diện); hai mục kiểm ít nhất là số bản thu và dữ liệu stream.
- Thư mục `studio-tests/` của Claude-Code-Game-Studios.
- Tiểu sử nguồn "Newman" ngoài một dòng trong `expert-notes.md`.

Nguồn đầy đủ và mức tin cậy từng repo: [../SOURCES.md](../SOURCES.md).
