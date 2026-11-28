# Nguồn tham khảo của game-feel

> File dành cho người đọc. Skill `game-feel` có link tới file này nhưng không yêu cầu nạp nó khi chạy.
> Ngày tra cứu: 2026-11-21.

## 1. Mã nguồn tham khảo (giấy phép)

**scenario-labs/skills** (Scenario, tổ chức), 179 skill, repo tạo 2026-08-12, push 2026-11-20, giấy phép MIT. https://github.com/scenario-labs/skills
**Claude-Code-Game-Studios** (Donchitos), bản 1.2.0, 74 skill, giấy phép MIT. https://github.com/Donchitos/Claude-Code-Game-Studios

`game-feel` **không chép mã hay văn bản** của hai repo này; chỉ học ý tưởng, lấy con số, và diễn đạt lại.

## 2. Mức độ phủ khi khảo sát

| Họ skill | Số skill | Đọc trọn SKILL.md | Chỉ frontmatter hoặc grep |
|---|---|---|---|
| scenario-labs, nhóm lõi | 92 | 27 | 65 (hướng dẫn gọi model theo hãng, quảng cáo, quản trị tài khoản) |
| scenario-labs, Godot + Unity | 28 | 28 | 0 |
| scenario-labs, Unreal + Roblox | 24 | 24 | 0 |
| scenario-labs, Blender + Maya + ZBrush | 35 | 35 | 0 |
| Claude-Code-Game-Studios | 74 | 16 trọn, 20 một phần | 28 (chỉ grep từ khóa số liệu) |
| **Tổng** | **253** | **130** | **123** |

Phần `references/` của các skill chỉ được đọc có chọn lọc. Số nào không dẫn được về một dòng cụ thể thì không nằm trong `numbers.md`.

## 3. Mức tin cậy của số liệu

| Nguồn | Đã chạy thật ở đâu | Chưa chạy |
|---|---|---|
| scenario-playable-ads | bot QA trong Chromium headless, playable ad dọc 720×1280, 35–45 s; một bản qua preview của AppLovin, Google HTML5 validator và Meta (2026-11-02) | chưa có người chơi thật |
| scenario-godot-* | Godot 4.7.2 trên macOS Apple Silicon; một phần kiểm trên runner Windows (khóa, job, chụp cửa sổ) | bộ test đầy đủ trên Windows; soak nhiệt; publish |
| scenario-unity-* | macOS Apple Silicon, Unity 6000.3.21f1 | **không có đường dẫn editor cho Windows** |
| scenario-roblox-* | Roblox Studio 0.743 trên macOS | Windows, điện thoại thật, nhiều client, publish, DataStore thật |
| scenario-unreal-* | **không có gì** — engine chưa cài, mọi lệnh ghi "not yet run in Unreal" | tất cả |
| scenario-blender-* | Blender 5.2.1; số import đo trên Unity 6000.3.21f1 và Godot 4.7.2 | Unreal, Roblox (chỉ đọc tài liệu) |
| scenario-maya-*, scenario-zbrush-* | **không có gì** — ghi "not yet run" | tất cả |
| Claude-Code-Game-Studios | không có số đo; bộ tự đo quy trình của mình (2 cấu hình, 2 reviewer mù, 1 playtest) | mọi số cảm giác chơi — bộ này không có |

Hệ quả cho `numbers.md`: số gắn `[đã kiểm]` phần lớn đo trên **macOS**, không phải Windows, và phần lớn trong **quảng cáo chơi được dài 35–45 giây**, không phải game dài. Đó là lý do mọi số đều phải đo lại.

## 4. Nguồn thứ cấp được hai repo dẫn lại

Các tên dưới đây xuất hiện trong hai repo như nguồn của một con số. `game-feel` dẫn lại qua repo, **chưa đối chiếu nguồn gốc**:

Jan Willem Nijman (hit-stop 20 ms) · Celeste (hit-stop 67 ms, 6 khung tới tốc tối đa) · Tarodev (coyote 0,15 s, buffer 0,2 s) · McNeill, thẻ ngân sách Roblox (draw call, tam giác, RAM) · Newman (tốc độ di chuyển "stylized player") · Naydenov, Gameloft (ngân sách tam giác nhân vật) · Lords of the Fallen (giới hạn 20 kẻ địch hoạt động) · Nordeus (~90% hiệu ứng là mesh + texture) · Apple Human Interface Guidelines (44 pt) · Android (48 dp) · WCAG (4,5:1).

Nhiều số khác trong hai repo được chính tác giả đánh dấu `[added]`, nghĩa là giá trị khởi điểm tự đặt, không có nguồn ngoài. Những số đó vào `numbers.md` với nhãn `[tham khảo]` và ghi "giá trị tự đặt".

## 5. Ý học được và chỗ dùng

| Ý | Nguồn | Dùng ở |
|---|---|---|
| Mã thoát 0 không phải bằng chứng; cần một dòng kết quả máy đọc được cộng quét log | scenario-godot-expert, scenario-unity-expert, scenario-blender-export | `SKILL.md` §5.1 |
| Kiểm ảnh bằng cờ số trước khi nhìn bằng mắt | scenario-godot-expert, scenario-roblox-expert | `playtest.md` §3 |
| Test phải thấy đỏ trước khi tin | scenario-godot-expert, scenario-godot-pipeline-automation | `playtest.md` §5 |
| Bot giỏi phải thắng, bot dở phải thua | scenario-playable-ads | `playtest.md` §2 |
| Một nguồn sự thật cho hằng số, game và bot cùng đọc | scenario-playable-ads, scenario-maya-pipeline-scripting | `SKILL.md` §4 |
| Chia tiêu chí theo cách kiểm; cảm giác thì `DEFERRED` | Claude-Code-Game-Studios story-done, dev-story | `playtest.md` §1 |
| `NOT ASSESSED` xếp trên `PASS`; không có đầu vào thì không được báo đạt | Claude-Code-Game-Studios perf-profile, asset-audit, team-qa | `playtest.md` §8 |
| Băm file code vào bằng chứng để biết ảnh đã lỗi thời | Claude-Code-Game-Studios dev-story, test-evidence-review | `playtest.md` §4 |
| Quan sát im lặng, 5 người, 3 người cùng vướng thì luật hỏng | Claude-Code-Game-Studios prototype | `playtest.md` §6 |
| Tự chơi thử sau 2–3 ngày nghỉ, quay OBS | Claude-Code-Game-Studios vertical-slice | `playtest.md` §7 |
| Chọn môi trường thử theo thể loại; trình duyệt nói dối về cảm giác tay | Claude-Code-Game-Studios prototype | `SKILL.md` §3 |
| Luật cắt lỗ: 1 ngày, 2–3 biến thể, kẹt 2 giờ thì đổi câu hỏi | Claude-Code-Game-Studios prototype, spike-mode | `SKILL.md` §6 |
| Sáu mục cố định cho file thể loại, có mục "Mistakes seen" | scenario-playable-ads | `archetype-TEMPLATE.md` |
| Âm mang thông tin thì phải có tín hiệu thị giác hoặc haptic | Claude-Code-Game-Studios team-audio | `numbers.md` §6 |
| Ngân sách HUD và hạng ưu tiên phần tử | Claude-Code-Game-Studios ux-review | `numbers.md` §8 |
| Độ khó tính từ sức mạnh người chơi, quét hệ số, lề 15% | scenario-playable-ads | `numbers.md` §7 |
| Lệch đường cong độ khó; ngân sách chú ý; chiến lược thống trị | Claude-Code-Game-Studios review-all-gdds | `balance.md` §3–§4 |
| Ngưỡng test chập chờn 25% / 5–25% / 1–5%, tối thiểu 3 lần chạy | Claude-Code-Game-Studios test-flakiness | `playtest.md` §5 |

## 6. Ý đã xem và không lấy

| Không lấy | Vì sao |
|---|---|
| 87 skill expert tools của Scenario (Unity, Unreal, Roblox, Maya, ZBrush) | Unity chỉ chạy macOS; Unreal, Maya, ZBrush chưa từng chạy thật; đòi thành thạo engine |
| Cấu trúc 1 skill lead + 13 skill chuyên | skill chuyên bắt buộc nạp lead, mỗi lần dùng tốn 8–9k token trước khi mở reference |
| `description` dài (trung bình 461 ký tự ở Scenario) | 85 skill × 461 ký tự là khoảng 10–11k token nạp thường trú |
| 49 agent, 3 tầng, 9 skill `team-*`, 15 hook, 6 núm cấu hình của Claude-Code-Game-Studios | chính repo đo được bản quy trình nặng bị xếp cuối; quá tải cho một người |
| Chuỗi tài liệu epic / story / sprint / ADR / changelog / release | `blueprint` và `plan-tracker` đã bao phần cần thiết |
| Toàn bộ phần gọi Scenario MCP | dịch vụ trả tiền; skill này không phụ thuộc dịch vụ nào |
| Phần kiếm tiền và live-ops của Roblox | gắn chặt nền tảng Roblox |
| Camera điện ảnh, previs, storyboard | không phục vụ cảm giác chơi |
| Dẫn nguồn kèm timestamp video | quá đắt để tự duy trì; thay bằng nhãn một từ |

## 7. Hai lượt đối chiếu độc lập

Hai lượt chỉ đọc đã grep từng con số về `đường dẫn:dòng` trong repo nguồn, kiểm ba việc: số có chép sai không, nhãn có gắn cao hơn mức nguồn cho phép không, và các khoảng trống có thật là không có nguồn không.

| | Lượt một | Lượt hai |
|---|---|---|
| Phạm vi | phần `numbers.md` dẫn `scenario-*` | phần `numbers.md` dẫn Claude-Code-Game-Studios, mục 9, toàn bộ `balance.md`, nguồn thứ cấp |
| Kết luận | FAIL | FAIL |
| Nhãn gắn quá mức | 7 | 0 |
| Số chép sai hoặc sai đơn vị | 2 | 0 |
| Dẫn sai nguồn hoặc sai engine | 3 | 2 |
| Khẳng định sai sự kiện | 0 | 1 |
| Thiếu điều kiện đo | 0 | 1 |
| Khoảng trống thật ra có nguồn | 0 | 4 |
| Khẳng định nguồn không có | 0 | 1 (`balance.md` ghi sáu kiểu hỏng, nguồn chỉ trùng ba) |

Tất cả đã sửa. Phân bố nhãn sau khi sửa: `numbers.md` 38 `[đã kiểm]` · 55 `[tham khảo]` · 4 `[suy luận]` · 8 `[chưa có nguồn]`; `balance.md` 2 `[đã kiểm]` · 18 `[tham khảo]` · 12 `[suy luận]`. Tỷ lệ `[suy luận]` cao ở `balance.md` là đúng bản chất: phần lớn file đó là phương pháp, không phải số của nguồn.

Vẫn chưa đối chiếu, không được coi là đúng:

- 44 pt của Apple và 48 dp của Android: mới tra qua kết quả tìm kiếm, chưa đọc được trang gốc.
- Các cách diễn đạt khác của từng mục `numbers.md` §9 (lượt hai grep rộng nhưng không toàn diện); hai mục kiểm ít nhất là số bản thu và dữ liệu stream.
- Thư mục `studio-tests/` của Claude-Code-Game-Studios.
- Tiểu sử nguồn "Newman" ngoài một dòng trong `expert-notes.md`.
- Coyote 6 bước và buffer 5 bước: đối chiếu ngày 2026-11-28 qua một trang sao lại SKILL.md của `scenario-godot-2d`, chưa đọc repo gốc.

## 8. Ranh giới với skill đã có

| Skill | Giữ phần nào |
|---|---|
| `blueprint` | cái gì phải có, khi nào là xong: màn hình và luồng bắt buộc, giai đoạn, cổng, `features.json`, phần game trình duyệt, quyết định save, checklist phát hành |
| skill về UI (nếu có) | bố cục, phân cấp, tỷ lệ, khoảng trống, thẩm mỹ |
| `plan-tracker` | `PLAN.md`, tiêu chí xong, PASS/FAIL |
| `game-feel` | cảm giác chơi quy thành số, và cách kiểm bằng máy |
