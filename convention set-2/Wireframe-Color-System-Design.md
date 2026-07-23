# Wireframe Color System Design

## 1. Mục đích

Tài liệu này định nghĩa hệ màu cho wireframe của dự án dựa trên palette Figma tại node `18:19` trong file `Design System (Community)`.

Mục tiêu:

1. Giữ wireframe đủ low-fidelity để phục vụ phân tích luồng, cấu trúc thông tin và ưu tiên nghiệp vụ.
2. Dùng đúng ngôn ngữ màu của design system ngay từ đầu để wireframe, UI spec và implementation không bị lệch nhau.
3. Tạo một chuẩn màu đủ rõ để những file wireframe mới trong thư mục này có thể tái sử dụng thống nhất.

## 2. Cấu trúc folder wireframe hiện tại

Tại thời điểm cập nhật tài liệu này, thư mục `FosEdu-Documentation/analysis/wireframes/` đang được tổ chức tối giản và đóng vai trò như nơi chứa các tài liệu chuẩn hệ thống cho wireframe.

Hiện có:

```text
analysis/wireframes/
  Wireframe-Color-System-Design.md
  Wireframe-Button-System-Design.md
```

Quy ước áp dụng:

1. Mỗi file `.md` trong thư mục này là một system design hoặc guideline độc lập cho một nhóm thành phần wireframe.
2. Khi thêm component guideline mới như `form`, `table`, `navigation`, `status`, nên tạo file riêng cùng cấp trong thư mục này.
3. Không giả định tồn tại `index.html`, `component/`, `courses/` hay các cấu trúc cũ nếu chúng chưa có trong repo hiện tại.

## 3. Nguyên tắc dùng màu trong wireframe

1. Màu trong wireframe là màu ngữ nghĩa, không phải visual polish cuối cùng.
2. Neutral và surface phải chiếm phần lớn màn hình.
3. `Primary` chỉ dùng để nhấn CTA chính, selected state, active state và focus quan trọng.
4. `Green`, `Red`, `Yellow`, `Blue` chỉ dùng cho trạng thái nghiệp vụ, không dùng để trang trí.
5. Một màn wireframe không nên dùng quá 1 màu nhấn chính và quá 2 màu trạng thái cùng lúc nếu không có lý do rõ ràng.
6. Khi nghi ngờ, ưu tiên dễ đọc, tương phản tốt và tính nhất quán hơn là “đẹp”.

## 4. Palette gốc từ Figma

### 4.1 Neutral / Text / Surface

| Token | Hex | Vai trò |
| --- | --- | --- |
| `Grey/900` | `#131927` | Text chính, heading, icon đậm |
| `Grey/800` | `#212936` | Text mạnh, panel đậm |
| `Grey/700` | `#394050` | Text phụ mạnh, border đậm |
| `Grey/600` | `#4D5461` | Text phụ |
| `Grey/500` | `#6D717F` | Muted text |
| `Grey/400` | `#9EA2AE` | Placeholder, border nhẹ |
| `Grey/300` | `#D2D5DB` | Divider, stroke mềm |
| `Grey/200` | `#E5E7EA` | Surface phân tầng nhẹ |
| `Grey/100` | `#F3F4F6` | Background phụ |
| `Grey/50` | `#F9FAFB` | Background tổng thể |
| `White/100%` | `#FFFFFF` | Card, modal, input |
| `Text Color/text-primary-black` | `#131927` | Text mặc định |
| `Text Color/text-primary-white` | `#FFFFFF` | Text trên nền đậm |
| `Surface Color/surface-white` | `#FFFFFF` | Surface mặc định |

### 4.2 Primary

| Token | Hex |
| --- | --- |
| `Primary/900` | `#212967` |
| `Primary/800` | `#2B3587` |
| `Primary/700` | `#3745AF` |
| `Primary/600` | `#4758E0` |
| `Primary/500` | `#4E61F6` |
| `Primary/400` | `#7181F8` |
| `Primary/300` | `#8895F9` |
| `Primary/200` | `#AEB6FB` |
| `Primary/100` | `#C8CEFC` |
| `Primary/50` | `#EDEFFE` |

### 4.3 Semantic colors

| Nhóm | 900 | 700 | 500 | 100 | 50 |
| --- | --- | --- | --- | --- | --- |
| `Green` | `#1C4D27` | `#308242` | `#43B75D` | `#C5E9CD` | `#ECF8EF` |
| `Red` | `#641D1A` | `#A9302D` | `#EE443F` | `#FAC5C3` | `#FDECEC` |
| `Yellow` | `#6B4700` | `#B57900` | `#FFAA00` | `#FFE5B0` | `#FFF7E6` |
| `Blue` | `#003F6B` | `#006AB5` | `#0095FF` | `#B0DEFF` | `#E6F4FF` |

## 5. Semantic mapping cho wireframe

### 5.1 Foundation tokens

| Semantic token | Màu đề xuất | Dùng cho |
| --- | --- | --- |
| `wf-bg` | `Grey/50` `#F9FAFB` | Nền tổng thể trang |
| `wf-surface` | `White/100%` `#FFFFFF` | Card, form, table, modal |
| `wf-surface-subtle` | `Grey/100` `#F3F4F6` | Panel phụ, section nhẹ |
| `wf-surface-muted` | `Grey/200` `#E5E7EA` | Header table, neutral chip, selected panel nhẹ |
| `wf-text` | `Grey/900` `#131927` | Text chính |
| `wf-text-muted` | `Grey/500` `#6D717F` | Subtitle, helper text |
| `wf-text-soft` | `Grey/400` `#9EA2AE` | Placeholder, meta yếu |
| `wf-border` | `Grey/300` `#D2D5DB` | Border mặc định |
| `wf-border-strong` | `Grey/700` `#394050` | Border nhấn, chia vùng rõ |

### 5.2 Brand / interactive tokens

| Semantic token | Màu đề xuất | Dùng cho |
| --- | --- | --- |
| `wf-primary` | `Primary/500` `#4E61F6` | CTA chính, active nav, selected state |
| `wf-primary-hover` | `Primary/700` `#3745AF` | Hover và press theo hướng dẫn button trong Figma |
| `wf-primary-soft` | `Primary/50` `#EDEFFE` | Active chip, selected row, emphasis nhẹ |
| `wf-primary-border` | `Primary/200` `#AEB6FB` | Focus border, selected border |
| `wf-primary-text` | `Primary/800` `#2B3587` | Text nhấn nhóm primary |

### 5.3 State tokens

| Semantic token | Màu đề xuất | Dùng cho |
| --- | --- | --- |
| `wf-success-bg` | `Green/50` `#ECF8EF` | Success badge / success area |
| `wf-success-border` | `Green/100` `#C5E9CD` | Border success |
| `wf-success-text` | `Green/800` `#256533` | Text success |
| `wf-danger-bg` | `Red/50` `#FDECEC` | Error / blocked / overdue |
| `wf-danger-border` | `Red/100` `#FAC5C3` | Border danger |
| `wf-danger-text` | `Red/800` `#832523` | Text danger |
| `wf-warning-bg` | `Yellow/50` `#FFF7E6` | Pending / warning |
| `wf-warning-border` | `Yellow/100` `#FFE5B0` | Border warning |
| `wf-warning-text` | `Yellow/800` `#8C5E00` | Text warning |
| `wf-info-bg` | `Blue/50` `#E6F4FF` | Info / draft / processing |
| `wf-info-border` | `Blue/100` `#B0DEFF` | Border info |
| `wf-info-text` | `Blue/800` `#00528C` | Text info |

## 6. Quy tắc áp dụng lên nhóm component wireframe

### 6.1 App shell

- Background trang: `wf-bg`
- Main card, dialog, form block: `wf-surface`
- Filter area, supporting panel, secondary group: `wf-surface-subtle`
- Divider và stroke cơ bản: `wf-border`

### 6.2 Typography

- Page title, section title, primary KPI: `wf-text`
- Subtitle, caption, breadcrumb, helper copy: `wf-text-muted`
- Placeholder, meta phụ, empty-state note: `wf-text-soft`

### 6.3 Navigation

- Item thường: nền `wf-surface`, text `wf-text`
- Item active: nền `wf-primary-soft`, text `wf-primary-text`, border `wf-primary-border`
- Hover nhẹ: `Grey/100`

### 6.4 Buttons

Button chi tiết được đặc tả riêng trong `Wireframe-Button-System-Design.md`. Ở mức hệ màu tổng quát:

| Loại | Background | Border | Text |
| --- | --- | --- | --- |
| Primary | `Primary/500` | `Primary/500` | `#FFFFFF` |
| Secondary / Outline | `#FFFFFF` | `Primary/500` hoặc `Grey/300` tùy mức ưu tiên | `Primary/500` hoặc `Grey/900` |
| Clear / Ghost | `transparent` hoặc `Primary/50` khi hover | `transparent` | `Primary/500` |
| Destructive | `Red/500` | `Red/500` | `#FFFFFF` |

### 6.5 Inputs và form

- Input nền `#FFFFFF`
- Border mặc định `Grey/300`
- Placeholder `Grey/400`
- Focus border `Primary/200`
- Focus background nhẹ nếu cần: `Primary/50`
- Disabled nền `Grey/100`, text `Grey/500`
- Error helper text `Red/800`

### 6.6 Tables và data cards

- Table header: `Grey/100`
- Row mặc định: `#FFFFFF`
- Row hover: `Grey/50`
- Row selected: `Primary/50`
- Giá trị cần nhấn nhẹ: `Primary/800`

### 6.7 Badges / status pills

| Trạng thái | Background | Border | Text |
| --- | --- | --- | --- |
| `Active / Published / Success` | `Green/50` | `Green/100` | `Green/800` |
| `Draft / In progress / Info` | `Blue/50` | `Blue/100` | `Blue/800` |
| `Pending / Warning` | `Yellow/50` | `Yellow/100` | `Yellow/800` |
| `Error / Rejected / Overdue` | `Red/50` | `Red/100` | `Red/800` |
| `Neutral / Archived` | `Grey/100` | `Grey/200` | `Grey/700` |

## 7. Mức độ "wireframe-safe"

Để wireframe vẫn đúng tinh thần phân tích thay vì thành mockup cuối:

1. Surface luôn ưu tiên trắng và xám sáng.
2. `Primary` chỉ nên chiếm dưới 10% diện tích nhìn thấy của màn.
3. Semantic colors chỉ nên xuất hiện ở badge, alert, status row, validation hoặc KPI state.
4. Không dùng gradient, shadow màu mạnh, overlay màu đậm hoặc decorative blocks ở giai đoạn wireframe.
5. Nếu màn bắt đầu có cảm giác quá polished, cần giảm bớt vùng primary và đưa nhiều khu vực quay lại neutral.

## 8. CSS variables đề xuất

```css
:root {
  --wf-bg: #F9FAFB;
  --wf-surface: #FFFFFF;
  --wf-surface-subtle: #F3F4F6;
  --wf-surface-muted: #E5E7EA;

  --wf-text: #131927;
  --wf-text-muted: #6D717F;
  --wf-text-soft: #9EA2AE;

  --wf-border: #D2D5DB;
  --wf-border-strong: #394050;

  --wf-primary: #4E61F6;
  --wf-primary-hover: #3745AF;
  --wf-primary-soft: #EDEFFE;
  --wf-primary-border: #AEB6FB;
  --wf-primary-text: #2B3587;

  --wf-success-bg: #ECF8EF;
  --wf-success-border: #C5E9CD;
  --wf-success-text: #256533;

  --wf-danger-bg: #FDECEC;
  --wf-danger-border: #FAC5C3;
  --wf-danger-text: #832523;

  --wf-warning-bg: #FFF7E6;
  --wf-warning-border: #FFE5B0;
  --wf-warning-text: #8C5E00;

  --wf-info-bg: #E6F4FF;
  --wf-info-border: #B0DEFF;
  --wf-info-text: #00528C;
}
```

## 9. Pattern mapping nhanh cho dự án

| Pattern | Màu khuyến nghị |
| --- | --- |
| Page background | `#F9FAFB` |
| Card / form / modal | `#FFFFFF` |
| Secondary panel | `#F3F4F6` |
| Header row / neutral chip | `#E5E7EA` |
| Primary action | `#4E61F6` |
| Hover / press primary | `#3745AF` |
| Active tab / selected row | `#EDEFFE` + text `#2B3587` |
| Focus border | `#AEB6FB` |
| Default border | `#D2D5DB` |
| Main text | `#131927` |
| Secondary text | `#6D717F` |
| Success state | green scale |
| Warning state | yellow scale |
| Error state | red scale |
| Info state | blue scale |

## 10. Quy tắc mở rộng tài liệu

Khi folder `wireframes` có thêm guideline mới:

1. Giữ mỗi chủ đề trong một file `.md` riêng.
2. Tránh nhồi tất cả component vào một tài liệu duy nhất.
3. Khi một component có state, size hoặc behavior phức tạp như button, form field, table, modal, nên có file system design riêng cùng cấp.
4. Nếu repo sau này có thêm source wireframe HTML/CSS hoặc prototype assets, có thể bổ sung section mapping ở tài liệu này, nhưng không nên giả định sẵn trước khi cấu trúc đó thực sự tồn tại.
