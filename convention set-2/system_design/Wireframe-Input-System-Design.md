# Wireframe Input System Design

## 1. Mục đích

Tài liệu này đặc tả hệ thống input cho wireframe dựa trên node `57:892` trong file Figma `Design System (Community)`.

Phạm vi:

1. Chuẩn hóa cấu trúc input gồm `label`, `field`, `icon`, `placeholder/value`, `helper text`.
2. Dịch token và state từ Figma thành semantic guideline dễ áp dụng trong wireframe.
3. Tạo source of truth cho các màn có form, filter, search và data entry trong thư mục `analysis/wireframes/`.

## 2. Những gì Figma đang định nghĩa

Từ node `57:892`, hệ input đang được tổ chức theo 3 trục chính:

1. `Style`: `Outline`, `Filled`
2. `Size`: `Large`, `Medium`
3. `State`: `Default`, `Filled`, `Hover`, `Focus`, `Disabled`, `Success`, `Info`, `Warning`, `Error`

Ngoài ra, design context cho thấy component còn có các option cấu thành:

1. `label`: bật / tắt
2. `helperText`: bật / tắt
3. `leftIcon`: bật / tắt
4. `rightIcon`: bật / tắt

Điều này có nghĩa Figma đang xem input là một field hoàn chỉnh, không chỉ là phần ô nhập.

## 3. Token gốc đọc được từ Figma

### 3.1 Neutral / text / surface

- `Text Color/text-primary-black`: `#131927`
- `Text Color/text-grey`: `#9EA2AE`
- `Text Color/text-disabled`: `#9EA2AE`
- `Grey/50`: `#F9FAFB`
- `Grey/100`: `#F3F4F6`
- `Grey/200`: `#E5E7EA`
- `Grey/400`: `#9EA2AE`
- `Surface Color/surface-white`: `#FFFFFF`

### 3.2 Brand / focus

- `Primary/500`: `#4E61F6`
- `Primary/50`: `#EDEFFE`

### 3.3 Semantic state colors

- `Green/500`: `#43B75D`
- `Green/50`: `#ECF8EF`
- `Blue/500`: `#0095FF`
- `Blue/50`: `#E6F4FF`
- `Yellow/500`: `#FFAA00`
- `Yellow/50`: `#FFF7E6`
- `Red/500`: `#EE443F`
- `Red/50`: `#FDECEC`

### 3.4 Typography

- `Text Font/B2. Body`: `16 / 24 / 500`
- `Text Font/B1. Body`: `16 / 24 / 400`
- `Text Font/B3. Body`: `14 / 20 / 400`

### 3.5 Radius

- `Spacing System/radius-sm`: `12`
- `Spacing System/radius-xs`: `8`

## 4. Input anatomy

Một input trong Figma bao gồm:

1. `Label`
2. `Input container`
3. `Left icon` tùy chọn
4. `Text region`: placeholder, typed value hoặc trạng thái typing
5. `Right icon` tùy chọn
6. `Helper text`

Tách nghĩa:

1. `Label` dùng để đặt tên field.
2. `Text region` phản ánh trạng thái nhập liệu.
3. `Helper text` phản ánh hướng dẫn hoặc feedback state.
4. Border và background thể hiện state của field.

## 5. Size system

### 5.1 Kích thước tổng thể

Từ metadata và design context có thể suy ra:

| Size | Tổng height component | Field height | Radius | Text size |
| --- | --- | --- | --- | --- |
| `Large` | `108px` | `48px` | `12px` | `16 / 24` |
| `Medium` | `100px` | `40px` | `8px` | `14 / 20` trong field |

### 5.2 Spacing nội bộ field

| Size | Padding field |
| --- | --- |
| `Large` | `12px` all sides |
| `Medium` | `12px horizontal`, `8px vertical` |

### 5.3 Layout spacing ngoài field

| Thành phần | Khoảng cách |
| --- | --- |
| Label -> field | `8px` |
| Field -> helper text | `8px` |
| Khoảng cách giữa icon và text | `12px` |

### 5.4 Khuyến nghị dùng theo ngữ cảnh

| Size | Dùng cho |
| --- | --- |
| `Large` | Form chính, modal, màn nhập liệu trọng tâm |
| `Medium` | Filter bar, table toolbar, compact form, side panel |

Nếu không chắc, dùng `Medium` cho wireframe chung và `Large` cho flow nhập liệu chính.

## 6. Style variants

### 6.1 Outline

Đặc điểm:

1. Nền trong suốt hoặc trắng.
2. Nhấn state bằng border màu.
3. Phù hợp với form neutral, filter, dense layout.

Dùng khi:

1. Muốn field hòa vào layout wireframe neutral.
2. Cần nhiều field cùng lúc trên một màn.
3. Muốn nhấn chủ yếu bằng nội dung hơn là surface fill.

### 6.2 Filled

Đặc điểm:

1. Nền field có fill nhẹ theo trạng thái.
2. Border vẫn hiện diện nhưng surface góp phần thể hiện state.
3. Dễ scan nhanh hơn trong wireframe.

Dùng khi:

1. Field là vùng nhập liệu chính.
2. Muốn người review nhìn rõ khu vực data entry.
3. Muốn states như focus, success, warning, error dễ nhận biết hơn.

## 7. State system

## 7.1 Neutral states

| State | Filled style | Outline style | Ý nghĩa |
| --- | --- | --- | --- |
| `Default` | bg `Grey/50`, border `Grey/200` | bg `White`, border `Grey/200` | Chưa nhập, chưa tương tác |
| `Filled` | bg `Grey/50`, border `Grey/200`, text chính | border `Grey/200`, text chính | Đã có giá trị |
| `Hover` | bg `Grey/100`, border `Grey/400` | border `Grey/400` | Chuẩn bị tương tác |
| `Focus` | bg `Primary/50`, border `Primary/500` | border `Primary/500` | Đang active / typing |
| `Disabled` | bg `Grey/50` hoặc rất nhạt, border `Grey/200`, text disabled | border `Grey/200`, text disabled | Không thể thao tác |

Điều chỉnh khi áp dụng vào wireframe hiện tại:

1. Với field `editable`, kể cả khi đã có value, ưu tiên giữ nền trắng / surface thay vì nền xám.
2. Nền xám nhạt cho `Filled` chỉ nên giữ khi mô tả visual style từ Figma hoặc field mang tính read-only.
3. Nếu cần phân biệt editable với read-only, dùng label, helper, icon hoặc action context; không dùng nền xám cho field còn chỉnh sửa được.

### 7.2 Semantic feedback states

| State | Filled style | Outline style | Ý nghĩa |
| --- | --- | --- | --- |
| `Success` | bg `Green/50`, border `Green/500` | border `Green/500` | Hợp lệ / đã xác nhận |
| `Info` | bg `Blue/50`, border `Blue/500` | border `Blue/500` | Thông tin bổ sung |
| `Warning` | bg `Yellow/50`, border `Yellow/500` | border `Yellow/500` | Cảnh báo / cần chú ý |
| `Error` | bg `Red/50`, border `Red/500` | border `Red/500` | Lỗi / invalid |

### 7.3 Text behavior theo state

1. `Placeholder` ở `Default` và `Hover` dùng màu xám `#9EA2AE`.
2. `Filled` chuyển text sang màu chính `#131927`.
3. `Focus` hiển thị kiểu `|Typing` trong Figma, tức trạng thái nhập đang diễn ra.
4. `Disabled` dùng text disabled `#9EA2AE`.
5. Với `Success / Info / Warning / Error`, text value vẫn giữ màu chính `#131927`; semantic color chủ yếu nằm ở border, background và helper/icon.

### 7.4 Icon behavior theo state

Figma đang map icon màu theo state:

| State | Icon color |
| --- | --- |
| `Default / Filled / Hover` | neutral grey |
| `Focus` | primary feel |
| `Disabled` | light grey / disabled |
| `Success` | green |
| `Info` | blue |
| `Warning` | yellow |
| `Error` | red |

## 8. Label và helper text rules

### 8.1 Label

Figma dùng label:

1. Font `16 / 24 / 500`
2. Màu `#131927`
3. Luôn đặt phía trên field

Khuyến nghị:

1. Trong wireframe nghiệp vụ, ưu tiên luôn hiện label.
2. Chỉ ẩn label khi có ngữ cảnh cực rõ như search input độc lập trong toolbar.
3. Với field bắt buộc, thêm dấu `*` ngay sau label và tô riêng dấu này bằng màu đỏ semantic error qua class `.wf-required-mark`; không đổi màu toàn bộ label.

### 8.2 Helper text

Helper text trong component không phải chỉ để “hint”, mà còn là vùng feedback trạng thái.

Quy tắc:

1. `Default`: helper text trung tính, dùng để mô tả yêu cầu field.
2. `Focus`: helper có thể giữ neutral hoặc hướng dẫn nhập.
3. `Success / Info / Warning / Error`: helper text đổi sang màu semantic tương ứng.
4. `Disabled`: helper text cũng nên giảm prominence.

## 9. Semantic mapping đề xuất cho wireframe

### 9.1 Foundation tokens

```css
:root {
  --wf-input-text: #131927;
  --wf-input-placeholder: #9EA2AE;
  --wf-input-disabled-text: #9EA2AE;

  --wf-input-bg-filled: #F9FAFB;
  --wf-input-bg-hover: #F3F4F6;
  --wf-input-bg-focus: #EDEFFE;

  --wf-input-border-default: #E5E7EA;
  --wf-input-border-hover: #9EA2AE;
  --wf-input-border-focus: #4E61F6;

  --wf-input-success-bg: #ECF8EF;
  --wf-input-success-border: #43B75D;

  --wf-input-info-bg: #E6F4FF;
  --wf-input-info-border: #0095FF;

  --wf-input-warning-bg: #FFF7E6;
  --wf-input-warning-border: #FFAA00;

  --wf-input-error-bg: #FDECEC;
  --wf-input-error-border: #EE443F;

  --wf-input-radius-lg: 12px;
  --wf-input-radius-md: 8px;
}
```

### 9.2 Semantic naming

| Semantic name | Figma mapping |
| --- | --- |
| `Primary Form Input` | `Filled` hoặc `Outline` + `Large` |
| `Compact Filter Input` | `Outline` + `Medium` |
| `Status Input Success` | `Success` state |
| `Status Input Error` | `Error` state |
| `Read-only visual field` | `Disabled` hoặc neutral filled tùy ngữ cảnh |

## 10. Quy tắc áp dụng trong wireframe

1. Form nhập liệu chính: ưu tiên `Large`.
2. Toolbar, filter, search row: ưu tiên `Medium`.
3. Nếu màn có nhiều field liên tiếp, nên thống nhất một size trong cùng khối.
4. Nếu field có validation quan trọng, luôn hiển thị helper text.
5. Nếu chỉ cần trình bày cấu trúc, dùng `Outline + Default`.
6. Nếu muốn người review nhìn ra vùng nhập liệu nhanh hơn, dùng `Filled`.
7. Không lạm dụng semantic states; chỉ dùng khi state có ý nghĩa nghiệp vụ thật.

## 11. Mapping nhanh theo use case

| Use case | Gợi ý |
| --- | --- |
| Search trên header | `Medium + Outline`, có icon trái, có thể không cần label |
| Form tạo mới | `Large + Filled` hoặc `Large + Outline`, có label và helper; nếu field editable đã có dữ liệu thì vẫn giữ nền trắng / surface |
| Filter panel | `Medium + Outline` |
| Read-only summary field | `Medium + Filled + Disabled` hoặc neutral filled |
| Validation error | `Error` + helper text đỏ |
| Approved / valid value | `Success` |
| Cần nhắc người dùng kiểm tra | `Warning` |

## 12. Mở rộng cho các component liên quan

Node này hiện là base spec cho input text-like field. Khi mở rộng sang:

1. `Textarea`
2. `Search field`
3. `Select`
4. `Date picker`
5. `Password field`
6. `Number field`

nên giữ nguyên:

1. size scale
2. state color mapping
3. label/helper spacing
4. semantic rules cho icon, placeholder và feedback

và chỉ thay đổi phần control behavior riêng của từng loại field.
