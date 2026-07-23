# Wireframe Button System Design

## 1. Mục đích

Tài liệu này đặc tả hệ thống button cho wireframe dựa trên node `32:2` trong file Figma `Design System (Community)`.

Phạm vi tài liệu:

1. Chuẩn hóa `style`, `size`, `state` và `content mode` của button.
2. Dịch design token từ Figma sang semantic guideline dễ dùng cho wireframe.
3. Giữ button đủ nhất quán để sau này map sang UI component thật mà không phải thiết kế lại từ đầu.

## 2. Những gì Figma đang định nghĩa

Từ node `32:2`, hệ button đang được tổ chức theo 4 trục chính:

1. `Style`: `Filled`, `Outline`, `Clear`
2. `Content`: `Icons + Text`, `Only Icons`
3. `Size`: `Giant`, `Large`, `Medium`, `Small`, `Tiny`
4. `State`: `Default`, `Hover`, `Focus`, `Press`, `Disabled`

Token gốc đọc được từ Figma:

- `Primary/500`: `#4E61F6`
- `Primary/700`: `#3745AF`
- `Primary/800`: `#2B3587`
- `Primary/200`: `#AEB6FB`
- `Primary/100`: `#C8CEFC`
- `Primary/50`: `#EDEFFE`
- `Grey/200`: `#E5E7EA`
- `Text Color/text-primary-white`: `#FFFFFF`
- `Text Color/text-primary-black`: `#131927`
- `Text Color/text-accent`: `#4E61F6`
- `Text Color/text-disabled`: `#9EA2AE`
- `Icon Color/icon-white`: `#FFFFFF`
- `Icon Color/icon-accent`: `#4E61F6`
- `Icon Color/icon-grey`: `#9EA2AE`
- `Spacing System/radius-sm`: `12`
- `Spacing System/radius-xs`: `8`

Typography token cho label:

- `Button Font/Giant`: `18 / 24 / 600`
- `Button Font/Large`: `16 / 20 / 600`
- `Button Font/Medium`: `14 / 16 / 600`
- `Button Font/Small`: `12 / 16 / 600`
- `Button Font/Tiny`: `10 / 12 / 600`

## 3. Button architecture

### 3.1 Style variants

| Style | Vai trò | Mức nhấn |
| --- | --- | --- |
| `Filled` | CTA chính, hành động xác nhận, submit | Cao |
| `Outline` | CTA phụ nhưng vẫn quan trọng | Trung bình |
| `Clear` | Hành động hỗ trợ, toolbar action, link-like action | Thấp |

### 3.2 Content modes

| Content mode | Dùng khi nào |
| --- | --- |
| `Icons + Text` | Hầu hết action có ý nghĩa nghiệp vụ rõ |
| `Only Icons` | Toolbar, compact controls, actions rất quen thuộc |

Quy tắc:

1. Trong wireframe nghiệp vụ, ưu tiên `Icons + Text`.
2. `Only Icons` chỉ dùng khi ngữ cảnh đủ rõ hoặc đi kèm tooltip/label vùng.
3. Không dùng icon-only cho action rủi ro cao nếu không có text bổ trợ.

## 4. Size system

### 4.1 Kích thước lấy từ Figma

| Size | Height | Radius | Label token |
| --- | --- | --- | --- |
| `Giant` | `56px` | `12px` | `18 / 24 / 600` |
| `Large` | `48px` | `12px` | `16 / 20 / 600` |
| `Medium` | `40px` | `12px` | `14 / 16 / 600` |
| `Small` | `32px` | `8px` | `12 / 16 / 600` |
| `Tiny` | `24px` | `8px` | `10 / 12 / 600` |

### 4.2 Padding suy ra từ design context

| Size | Horizontal padding | Vertical padding |
| --- | --- | --- |
| `Giant` | `24px` | `16px` |
| `Large` | `20px` | `14px` |
| `Medium` | `16px` | `12px` |
| `Small` | `12px` | `8px` |
| `Tiny` | compact theo chiều cao `24px`, dùng cho icon-only hoặc text ngắn |

### 4.3 Khuyến nghị dùng theo ngữ cảnh

| Size | Dùng cho |
| --- | --- |
| `Giant` | Hero action, onboarding, màn xác nhận lớn |
| `Large` | CTA chính ở page/form |
| `Medium` | Mặc định cho hầu hết wireframe |
| `Small` | Dense table toolbar, inline action |
| `Tiny` | Utility action, compact control, chip-like button |

## 5. State system

### 5.1 Filled

| State | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Default` | `Primary/500` `#4E61F6` | cùng màu nền | `#FFFFFF` |
| `Hover` | `Primary/700` `#3745AF` | cùng màu nền | `#FFFFFF` |
| `Focus` | `Primary/500` `#4E61F6` | `Primary/200` `#AEB6FB` |
| `Press` | `Primary/700` `#3745AF` | cùng màu nền | `#FFFFFF` |
| `Disabled` | `Grey/200` hoặc `Primary/100` nhìn rất nhạt trong tinh thần design system | không nhấn | `Text Disabled` `#9EA2AE` |

Lưu ý:

1. Figma cho thấy `Hover` và `Press` cùng đi về tông đậm `Primary/700`.
2. `Focus` dùng viền nhấn `Primary/200` thay vì thêm shadow.

### 5.2 Outline

| State | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Default` | `#FFFFFF` | `Primary/500` | `Primary/500` |
| `Hover` | `Primary/50` | `Primary/500` hoặc `Primary/700` | `Primary/700` |
| `Focus` | `#FFFFFF` | `Primary/200` outer emphasis + `Primary/500` core feel | `Primary/500` |
| `Press` | `Primary/50` hoặc rất nhạt | `Primary/700` | `Primary/700` |
| `Disabled` | `#FFFFFF` hoặc transparent | `Grey/200` | `#9EA2AE` |

### 5.3 Clear

| State | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Default` | `transparent` | `transparent` | `Primary/500` |
| `Hover` | `Primary/50` | `transparent` | `Primary/700` |
| `Focus` | `Primary/50` + focus outline `Primary/200` | `transparent` | `Primary/500` |
| `Press` | `Primary/100` hoặc gần `Primary/50` nhưng đậm hơn | `transparent` | `Primary/700` |
| `Disabled` | `transparent` | `transparent` | `#9EA2AE` |

## 6. Semantic rules cho wireframe

### 6.1 Chọn style theo mức ưu tiên

1. Mỗi vùng nội dung chỉ nên có 1 `Filled` button nổi bật nhất.
2. Nếu cần action thứ hai cùng hàng, dùng `Outline`.
3. Action thứ ba hoặc action phụ trong card/table nên dùng `Clear`.

### 6.2 Chọn size theo density

1. Form page hoặc modal chính: ưu tiên `Large` hoặc `Medium`.
2. Toolbar, table row, card compact: ưu tiên `Small`.
3. `Tiny` chỉ dùng khi thật sự cần mật độ cao.
4. Nếu không chắc, chọn `Medium`.

### 6.3 Chọn content mode

1. `Icons + Text` là mặc định.
2. `Only Icons` chỉ dùng khi icon đủ quen và vùng sử dụng không mơ hồ.
3. Với wireframe phân tích nghiệp vụ, text rõ nghĩa luôn tốt hơn icon-only.

## 7. Button tokens đề xuất cho tài liệu wireframe

```css
:root {
  --wf-button-primary-bg: #4E61F6;
  --wf-button-primary-hover: #3745AF;
  --wf-button-primary-focus: #AEB6FB;
  --wf-button-primary-soft: #EDEFFE;

  --wf-button-text-on-primary: #FFFFFF;
  --wf-button-text-accent: #4E61F6;
  --wf-button-text-accent-strong: #2B3587;
  --wf-button-text-disabled: #9EA2AE;

  --wf-button-border-neutral: #E5E7EA;
  --wf-button-radius-md: 12px;
  --wf-button-radius-sm: 8px;
}
```

## 8. Mapping spec theo component name

| Semantic name | Figma style gợi ý |
| --- | --- |
| `Primary Action Button` | `Filled` |
| `Secondary Action Button` | `Outline` |
| `Tertiary Action Button` | `Clear` |
| `Toolbar Icon Button` | `Only Icons` + `Clear` hoặc `Outline` |
| `Compact Row Action` | `Small` + `Clear` hoặc `Outline` |
| `Hero CTA` | `Giant` + `Filled` |

## 9. Accessibility và readability cho wireframe

1. Text button luôn dùng weight `600` như Figma.
2. Không giảm contrast để “nhẹ nhàng” hơn; wireframe phải dễ scan.
3. Focus state phải thấy rõ bằng border hoặc focus outline.
4. Disabled phải khác bằng cả màu và cảm giác tương tác, không chỉ giảm opacity.

## 10. Quy tắc dùng trong folder wireframe

Trong thư mục `analysis/wireframes/`, khi tài liệu hoặc prototype khác cần nhắc đến button:

1. Tham chiếu `Filled / Outline / Clear` thay vì mô tả mơ hồ kiểu “nút xanh”, “nút viền”.
2. Ghi rõ size nếu layout có ý nghĩa về mật độ.
3. Nếu có state quan trọng như `disabled`, `focus`, `loading`, nên note rõ trong tài liệu màn hình.
4. Nếu sau này repo bổ sung HTML/CSS wireframe assets, giữ mapping này làm source of truth cho button.
