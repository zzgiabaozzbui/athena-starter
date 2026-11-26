# Athena Starter

### Bộ nhớ sống lâu hơn cuộc chat, quy trình agent không thể bỏ qua, và lịch sử làm việc mà agent nào cũng đọc tiếp được.

Đóng phiên, bị nén context, chuyển từ Claude Code sang Codex, tuần sau mở lại: agent vẫn biết **đang làm mục tiêu nào của dự án, đang chạy plan nào, task tiếp theo là gì, và vì sao các quyết định trước được chọn**. Mọi yêu cầu đều đi cùng một đường có kỷ luật: điều hướng → phạm vi → plan → test đỏ → review độc lập → commit.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757.svg)](#bắt-đầu-nhanh)
[![APM package](https://img.shields.io/badge/APM-package-6f42c1.svg)](#cài-bằng-apm-mọi-harness)
[![Latest release](https://img.shields.io/github/v/release/zzgiabaozzbui/athena-starter?label=desktop%20app)](https://github.com/zzgiabaozzbui/athena-starter/releases/latest)

[English](README.md) · Tiếng Việt

```
/plugin install athena-starter --marketplace zzgiabaozzbui/athena-starter
```

![Agent Observatory hiển thị toàn bộ plan 14 task](docs/images/observatory-full-plan.png)

*Không phải mockup: đây là plan 14 task thật đã dựng nên bộ kit này, hiển thị trong Agent Observatory. Mỗi thẻ là một task với trạng thái, agent và token đã dùng; cạnh nối là phụ thuộc.*

## Vì sao

Agent code rất giỏi trong hai mươi phút đầu rồi quên sạch. Plan nằm trong chat, chat bị nén, và agent "bắt đầu lại" một việc đã xong 60%. Đổi sang agent khác thì nó còn biết ít hơn. Trong lúc đó agent đầu tiên đã sửa mười hai file khi chưa ai chốt phạm vi, "sửa" bug mà không chứng minh, và tự review việc của chính mình.

Athena Starter xử lý cả ba:

| | **🧠 Bộ nhớ dài hạn** | **⚙️ Quy trình giữ vững** | **🔁 Mọi harness, chung bộ nhớ** |
|---|---|---|---|
| **Là gì** | Trạng thái dự án, plan, task và lịch sử làm việc, ghi vào Markdown và JSON trong repo | 30 luồng, 18 skill, 6 agent và các hook an toàn | Một gói cài qua APM; file bộ nhớ agent nào cũng đọc được |
| **Sống sót qua** | Nén context, phiên mới, máy khác, đồng đội khác | Prompt vội, "sửa nhanh cái này thôi", sự lạc quan của chính agent | Đổi từ Claude Code sang Codex, Antigravity, Copilot hay Cursor giữa chừng plan |
| **Bạn được** | "Đến đâu rồi? Còn gì? Gì chờ tôi? Vì sao làm thế này?" trả lời từ file, không đoán | Chốt phạm vi trước khi sửa, test đỏ trước khi fix, reviewer mắt mới trước khi "xong" | Bắt đầu plan ở harness này, làm tiếp ở harness khác, review ở harness thứ ba |
| **Bạn thấy** | Agent Observatory: đồ thị, Kanban, timeline, lộ trình | Mỗi yêu cầu một câu hỏi chọn luồng, phương án khuyên dùng đứng đầu | Cùng một bảng `progress.md`, ai ghi dòng cuối cũng vậy |

## Vì sao chọn Athena Starter thay vì plugin khác

Phần lớn plugin cho agent giải một mảnh: thư viện skill, kho bộ nhớ, danh sách task hoặc mẫu spec. Athena Starter nối các mảnh đó thành một vòng làm việc và giữ trạng thái của vòng đó ngay trong repo.

| Nếu bạn dùng… | Nó tập trung vào | Athena Starter thêm gì |
|---|---|---|
| [Superpowers](https://github.com/obra/superpowers) | Skill cho brainstorm, viết plan, TDD, làm việc với subagent | Một số skill đó được chuyển thể vào đây (xem [`NOTICE`](NOTICE)). Thêm vào: bộ điều hướng chọn skill cho từng yêu cầu, mức rủi ro, bảng trạng thái cho mỗi plan và dashboard. |
| Plugin nhớ phiên (ví dụ claude-mem) | Tự ghi lại hội thoại cũ và tìm kiếm lại sau | Bộ nhớ được **chọn lọc, không chụp tự động**: intent, plan, tiến độ và quyết định được ghi có chủ đích, bạn duyệt, commit cùng code. Không database, không dịch vụ chạy nền; đồng đội hay agent khác đọc cùng các file đó. |
| Trình quản lý task (ví dụ Task Master) | Biến PRD thành danh sách task cho agent làm dần | Mỗi task mang theo phạm vi, mức rủi ro, test đỏ và review độc lập; cổng commit kiểm các thứ đó. |
| [Spec Kit](https://github.com/github/spec-kit) | Spec → plan → task cho tính năng mới | Cùng ý tưởng nhưng co giãn: sửa lỗi chính tả không cần plan, sửa phân quyền đi đủ quy trình. Trạng thái và review nằm cùng thư mục với spec. |
| Bộ sưu tập lớn (ví dụ [ECC](https://github.com/affaan-m/ecc)) | Hàng trăm agent, skill, hook để tự chọn | Một bộ có chủ kiến, chạy cùng nhau ngay khi cài. Bạn không phải chọn skill; bộ điều hướng chọn, và bạn ghi đè bằng `Flow: #N`. |

**Chọn Athena Starter khi bạn muốn:**

1. **Bộ nhớ đọc được, diff được, commit được.** Không embedding, không cloud. Bộ nhớ của agent là chính các file reviewer của bạn đọc.
2. **Quy trình có mức rủi ro.** Việc nhỏ vẫn nhanh; việc rủi ro không thể bỏ qua plan, test đỏ hay reviewer.
3. **Một bộ kit cho mọi harness.** APM cài cùng bộ luật và skill cho từng agent bạn dùng; bạn chỉ bảo trì một nguồn.
4. **Chuyền việc giữa các agent.** Lập plan ở Claude Code, để Codex làm một task, quay lại Claude Code để review: mỗi agent đọc tiếp từ `progress.md`.
5. **Nhìn thấy được.** Agent Observatory cho thấy việc gì đang chạy, việc gì chờ bạn, mỗi task tốn bao nhiêu.
6. **Không gì rời khỏi máy bạn.** Không telemetry; dashboard chỉ nghe trên 127.0.0.1.

**Nên chọn công cụ khác khi** bạn muốn mọi cuộc hội thoại tự được ghi lại mà không cần bước viết, hoặc cần dashboard trên macOS / Linux ngay bây giờ (Observatory hiện chỉ có bản Windows).

## 🧠 Bộ nhớ: lịch sử làm việc chính là bộ nhớ của agent

Không database, không embedding, không cloud. Mỗi task có sửa file có một thư mục riêng, `docs/artifact/<YYYY-MM-DD-HHMM-tên>/`. Gộp lại, các thư mục này là lịch sử của dự án: đã yêu cầu gì, đã quyết gì, đã làm gì, còn gì dở. Agent đọc lịch sử đó thay vì đoán.

| Hỏi bằng lời thường | Cấp | Nhớ ở |
|---|---|---|
| "Dự án làm đến đâu rồi? Còn thiếu gì?" | **Dự án** | `docs/du-an/lo-trinh.json`: mục tiêu, rồi các hạng mục của từng mục tiêu, mỗi mục có trạng thái, người phụ trách, hạn và tiêu chí nghiệm thu |
| "Vì sao chọn cách này?" | **Dự án** | `docs/adr/` (quyết định kiến trúc) và `GLOSSARY.md` (thuật ngữ nghiệp vụ) |
| "Đã yêu cầu chính xác gì, được sửa file nào?" | **Task** | `intent.md`: yêu cầu, phạm vi đã chốt, mức rủi ro |
| "Đang ở bước nào trong plan?" | **Plan** | `plan.md`: các task và phụ thuộc giữa chúng |
| "Còn việc gì? Việc gì bị chặn? Việc gì chờ tôi?" | **Task** | `progress.md`: mỗi task một dòng, `TODO` · `DOING` · `CHỜ-USER` · `BLOCKED` · `DONE` · `SKIP` |
| "Bước tiếp theo là gì?" | **Task** | Các task sẵn sàng, xếp theo số task đang chờ phía sau |

- **Làm tiếp đúng chỗ đã dừng.** Sau khi nén context, hook phiên nhắc agent làm tiếp plan đang chạy từ `intent.md` và `progress.md` thay vì làm lại từ đầu. Phiên mới đọc cùng các file đó.
- **Ghi ra trước khi bắt đầu.** Việc nhiều bước có `plan.md` và `progress.md`, được bạn duyệt trước task 1; bảng cập nhật sau mỗi task.
- **Phạm vi cũng là bộ nhớ.** `intent.md` liệt kê các file agent được sửa. Ngoài danh sách phải được bạn đồng ý đích danh, kể cả ba phiên sau.
- **Lịch sử có phiên bản.** Các thư mục được commit cùng code, nên `git log docs/artifact/` là dòng thời gian của dự án và mỗi diff có intent nằm cạnh.

## 🔁 Một bộ kit, nhiều harness: làm tiếp phiên ở bất cứ đâu

Bộ nhớ là file thường, nên nó không thuộc về một agent nào. Harness nào đọc được repo đều làm tiếp được:

```
Claude Code:  ghi intent.md, plan.md, progress.md; bạn duyệt; T1–T3 DONE
Codex:        "Làm tiếp plan trong docs/artifact/2026-11-20-0930-xuat-bao-cao/"
              đọc progress.md → T4 sẵn sàng → làm → đánh dấu T4 DONE
Claude Code:  phiên mới → thấy T4 DONE → giao diff cho reviewer → T5
```

Mỗi bước để lại kết quả trong `progress.md`, nên agent, người hay phiên kế tiếp bắt đầu từ dữ kiện, không phải từ bản tóm tắt chat.

Bản thân bộ kit là một gói [APM](https://github.com/microsoft/apm), nên một nguồn phục vụ mọi harness. Hiện trạng từng phần:

| Phần | Claude Code | Harness khác qua APM (Codex, Antigravity, Copilot, Cursor…) |
|---|---|---|
| File bộ nhớ (`intent.md`, `plan.md`, `progress.md`, lộ trình, ADR) | ✅ | ✅ file thường; agent nào cũng đọc và cập nhật được |
| Luật lõi, skill, agent | ✅ | ✅ APM sinh theo các target trong `apm.yml` của bạn |
| Hook (đầu phiên, chặn `--no-verify`, bảo vệ config lint) | ✅ | 🚧 đang làm; hiện chỉ có trên Claude Code |
| Agent Observatory | ✅ | ✅ đọc cùng `progress.md`; đọc thêm transcript của agent khác nếu có |

Muốn thêm harness, chỉ cần bảo agent: *"cấu hình lại apm.yml để thêm target Codex rồi chạy apm install"*. Agent thêm target và cài lại; cùng bộ luật và skill sẽ xuất hiện theo định dạng của harness đó.

## ⚙️ Quy trình: mỗi yêu cầu đi đúng đường

Trước khi đọc hay sửa gì, agent nhắc lại yêu cầu và xếp nó vào một trong **30 luồng**. Hiểu sai chỉ tốn một cú click, không phải mười file đã sửa.

```
Bạn:    Người dùng xem được hồ sơ của phòng ban khác trên màn hình báo cáo.
Agent:  Bạn muốn người dùng chỉ thấy hồ sơ phòng mình. Chọn luồng nào?
          > Phân quyền · #12 (Khuyên dùng): CRITICAL, bạn duyệt đề xuất trước khi sửa, test thật bằng tài khoản thường
            Sửa bug · #6: viết test đỏ trước
            Sửa giao diện · #15: chỉ frontend
```

Mỗi luồng có mức rủi ro riêng: sửa một dòng phân quyền vẫn đi đủ quy trình, sửa một lỗi chính tả thì không.

```mermaid
flowchart LR
  R[Yêu cầu] --> F{Câu hỏi chọn luồng}
  F -->|Hỏi đáp, nghiên cứu| A[Trả lời]
  F -->|việc nhỏ| S[intent.md]
  F -->|nhiều bước hoặc rủi ro| P[intent.md + plan.md + progress.md]
  P -->|bạn duyệt| B[Làm từng task]
  S --> B
  B --> V[Review độc lập + chạy lại kiểm tra]
  V -->|bạn duyệt| C[Commit]
  B -. cập nhật .-> T[(progress.md)]
  T -. đọc bởi .-> O[Observatory]
```

1. **Điều hướng.** Nhắc lại yêu cầu, đề xuất một luồng, liệt kê phương án gần nhất.
2. **Phạm vi.** Ghi `intent.md` với các file được sửa.
3. **Plan.** Việc nhiều bước hoặc rủi ro có `plan.md` + `progress.md` để bạn duyệt.
4. **Làm.** Task giao cho đúng agent (`developer`, `quick-fix`...). Fix bắt đầu bằng test đỏ đúng lý do.
5. **Review và kiểm chứng.** Reviewer với context mới kiểm tra diff; agent chính tự chạy lại kiểm tra thay vì tin báo cáo.
6. **Commit.** Chỉ file được nêu tên, quét dữ liệu nhạy cảm trước, không push khi chưa có bạn đồng ý.

| Nhóm | Luồng |
|---|---|
| **Từ ý tưởng đến bàn giao** | Yêu cầu mơ hồ (làm rõ phạm vi trước) · Tính năng lớn một phía · Tính năng cả backend + frontend · Review code · Commit / push / release |
| **Việc rủi ro cao** | Sự cố production · Sửa bug · Module CRUD mới · Schema / migration · Ghi dữ liệu database · Phân quyền · Endpoint công khai · Config dùng chung |
| **Việc nhỏ, không cần plan** | Lỗi chính tả / format / đổi tên · Code backend thường · Viết test · Sửa giao diện |
| **Độc lập** | Hỏi đáp · Nghiên cứu nhiều file · Mockup / prototype · Tài liệu · Giải conflict · Nâng cấp lớn · Tiến độ plan · Thuật ngữ và ADR · Kiến trúc (C4) · Kiểm thử bảo mật · Lộ trình dự án |

Đã biết luồng? Gõ `Flow: #6` hoặc gọi tên skill, agent bỏ qua câu hỏi.

### Hàng rào an toàn

| Không có | Có Athena Starter |
|---|---|
| Agent sửa code khi chưa ai chốt phạm vi. | Mỗi yêu cầu mới có câu hỏi chọn luồng; phạm vi ghi vào `intent.md` trước khi sửa file. |
| Bug được "sửa" mà không có bằng chứng. | Bug fix và thay đổi hành vi bắt đầu bằng test đỏ. |
| Agent tự review rồi tự báo xong. | Thay đổi rủi ro qua reviewer riêng; "xong" phải có kết quả kiểm tra của chính lượt đó. |
| Plan và ghi chú rải rác khắp các cuộc chat. | Mỗi task một thư mục `docs/artifact/<ngày>-<tên>/`, dashboard đọc được. |
| `git commit --no-verify` lặng lẽ bỏ qua hook. | Hook chặn bỏ qua hook và các sửa đổi nới lỏng config lint. |

## 👀 Theo dõi trực tiếp: Agent Observatory

Các file bộ nhớ hiển thị trên dashboard chạy local: tổng quan, Kanban, danh sách mission, đồ thị plan, timeline, lộ trình, thống kê agent và skill.

- **Bộ đếm "Cần bạn"** trên tiêu đề tab cho task đang chờ bạn hoặc bị chặn, có thể bật thông báo trình duyệt.
- **Token và chi phí theo task**, cảnh báo khi token tăng vọt, vượt ngân sách hoặc agent đứng im.
- **Cảnh báo quy trình**: task báo xong mà không chạy kiểm tra sau lần sửa cuối, một file bị sửa đi sửa lại, lệnh lỗi chạy lại mà không đổi gì.
- **Export Summary** ghi báo cáo mission vào thư mục của nó.

**[Tải bản cài Windows mới nhất](https://github.com/zzgiabaozzbui/athena-starter/releases/latest)** (`Agent-Observatory-Setup-*.exe`), hoặc dùng ngay trong Claude Code:

```
/plugin install athena-observatory@athena
```

Chỉ đọc, chạy local trên 127.0.0.1, không gửi gì ra ngoài. Hiện chỉ có bản Windows; giao diện tiếng Việt. Ngoài phiên Claude Code, app còn đọc transcript của agent code khác và log điều hướng nếu có.

## Bắt đầu nhanh

### Plugin Claude Code

```
/plugin install athena-starter --marketplace zzgiabaozzbui/athena-starter
```

Mở phiên mới và yêu cầu bất cứ việc gì. Agent trả lời bằng câu hỏi chọn luồng, rồi làm theo skill tương ứng.

Claude Code trước 2.1.275 cần hai bước (marketplace tên `athena`):

```
/plugin marketplace add zzgiabaozzbui/athena-starter
/plugin install athena-starter@athena
```

### Cài bằng APM (mọi harness)

```
apm install zzgiabaozzbui/athena-starter
```

Sau đó khai các harness bạn dùng ở `targets:` trong `apm.yml` của project (hoặc bảo agent làm), rồi chạy lại `apm install`.

### Yêu cầu

Hook chạy bằng `node`: cần Node 18 trở lên trong PATH. Bản Claude Code cài native có thể không kèm Node; khi thiếu Node, hook im lặng và không làm gì.

Chi tiết 18 skill, 6 agent, 3 hook và cách tùy biến: xem [README tiếng Anh](README.md#whats-inside).

## Ghi công và giấy phép

MIT. Một số skill được chuyển thể từ [obra/superpowers](https://github.com/obra/superpowers), [mattpocock/skills](https://github.com/mattpocock/skills) và các nguồn khác; tất cả được ghi trong [`NOTICE`](NOTICE).
