# Wireframe Badge And Chip System Design

## 1. Mục đích

Tài liệu này đặc tả hệ thống `badge` và `chip` cho wireframe dựa trên node `94:1632` trong file Figma `Design System (Community)`.

Phạm vi:

1. Chuẩn hóa `style`, `size`, `state` và `content mode` của badge/chip.
2. Tách rõ khi nào nên dùng `badge` như nhãn trạng thái và khi nào nên dùng `chip` như phần tử lọc hoặc token chọn.
3. Tạo source of truth cho các màn danh sách, trạng thái, filter bar, tag chọn và compact metadata trong thư mục `analysis/wireframes/`.

## 2. Những gì Figma đang định nghĩa

Từ node `94:1632`, component đang được tổ chức theo 4 trục:

1. `Style`: `Filled`, `Outline`
2. `Content`: `Icons + Text`, `Only Icons`
3. `Size`: `Medium`, `Small`, `Tiny`
4. `State`: `Default`, `Success`, `Info`, `Warning`, `Error`

Điểm quan trọng:

1. Figma đang dùng chung một component cho cả `badge` và `chip`.
2. `Only Icons` là biến thể compact để hiển thị icon trạng thái hoặc action token rất nhỏ.
3. `Icons + Text` là biến thể nên dùng mặc định trong wireframe vì rõ nghĩa hơn.

## 3. Token gốc đọc được từ Figma

### 3.1 Brand / neutral

- `Primary/500`: `#4E61F6`
- `Primary/50`: `#EDEFFE`
- `Grey/50`: `#F9FAFB`
- `Grey/100`: `#F3F4F6`
- `Grey/200`: `#E5E7EA`
- `Text Color/text-primary-black`: `#131927`
- `Text Color/text-accent`: `#4E61F6`

### 3.2 Semantic colors

- `Green/500`: `#43B75D`
- `Green/50`: `#ECF8EF`
- `Blue/500`: `#0095FF`
- `Blue/50`: `#E6F4FF`
- `Yellow/500`: `#FFAA00`
- `Yellow/50`: `#FFF7E6`
- `Red/500`: `#EE443F`
- `Red/50`: `#FDECEC`

### 3.3 Radius

- `Spacing System/radius-sm`: `12`
- `Spacing System/radius-xs`: `8`
- icon close có corner nhỏ hơn, nhưng trong wireframe có thể thống nhất theo radius chính của component

### 3.4 Typography

- `Medium`: `14 / 16 / 600`
- `Small`: `12 / 16 / 600`
- `Tiny`: `10 / 12 / 600`

## 4. Phân biệt badge và chip trong wireframe

### 4.1 Badge

`Badge` là nhãn trạng thái hoặc nhãn phân loại, thường:

1. không thao tác trực tiếp
2. gắn với một bản ghi
3. dùng để đọc nhanh trạng thái

Ví dụ:

1. `Đã xuất bản`
2. `Chờ duyệt`
3. `Lỗi`
4. `Nội bộ`

### 4.2 Chip

`Chip` là token có tính tương tác hoặc bán tương tác, thường:

1. nằm trong filter bar
2. là lựa chọn đang chọn
3. có thể có icon trái hoặc icon đóng bên phải

Ví dụ:

1. `Có giảng viên`
2. `Tự học`
3. `Đã chọn`
4. `Marketing x`

### 4.3 Quy ước áp dụng

1. Nếu mục tiêu là hiển thị trạng thái dữ liệu, gọi là `badge`.
2. Nếu mục tiêu là chọn, bỏ chọn, lọc hoặc biểu diễn token đã chọn, gọi là `chip`.
3. Cùng một visual foundation nhưng ý nghĩa nghiệp vụ phải ghi đúng trong tài liệu màn hình.

## 5. Content modes

| Content mode | Ý nghĩa | Dùng khi nào |
| --- | --- | --- |
| `Icons + Text` | Có icon trái, text giữa, có thể có icon phải | Mặc định cho badge/chip trong wireframe |
| `Only Icons` | Chỉ icon | Chỉ dùng cho trạng thái cực compact hoặc utility token rất nhỏ |

Quy tắc:

1. Trong wireframe nghiệp vụ, ưu tiên `Icons + Text`.
2. `Only Icons` không nên dùng để thay thế trạng thái chính của bảng nếu không có chú giải rõ.
3. Nếu có icon phải dạng `x`, component nên được hiểu là `chip` thay vì `badge`.

## 6. Size system

### 6.1 Kích thước từ Figma

| Size | Height | Radius | Text token |
| --- | --- | --- | --- |
| `Medium` | `40px` | `12px` | `14 / 16 / 600` |
| `Small` | `32px` | `8px` | `12 / 16 / 600` |
| `Tiny` | `24px` | `8px` | `10 / 12 / 600` |

### 6.2 Nhịp padding suy ra từ design context

| Size | Padding tổng quát |
| --- | --- |
| `Medium` | `12px` xung quanh, text block có inset nội bộ `8px` |
| `Small` | `12px horizontal`, `8px vertical` |
| `Tiny` | `8px horizontal`, `6px vertical` |

### 6.3 Khuyến nghị dùng theo ngữ cảnh

| Size | Dùng cho |
| --- | --- |
| `Medium` | Chip filter chính, token chọn trong form, trạng thái nổi bật |
| `Small` | Badge trong bảng, card metadata, trạng thái phụ |
| `Tiny` | Dense list, compact tag, secondary metadata |

Mặc định:

1. Bảng dữ liệu: ưu tiên `Small`
2. Filter bar / selected filters: ưu tiên `Medium`
3. Compact meta: ưu tiên `Tiny`

## 7. Style variants

### 7.1 Filled

Đặc điểm:

1. Có nền semantic rõ.
2. Dễ scan nhanh.
3. Phù hợp nhất cho `badge trạng thái`.

### 7.2 Outline

Đặc điểm:

1. Viền semantic rõ, nền rất nhẹ.
2. Nhìn giống token điều hướng hoặc filter hơn.
3. Phù hợp cho `chip lọc`, `chip đã chọn`, hoặc `badge phụ`.

### 7.3 Quy ước semantic

| Pattern | Style khuyến nghị |
| --- | --- |
| Trạng thái record trong bảng | `Filled` |
| Chip filter đang chọn | `Outline` hoặc `Filled` tùy mức nhấn |
| Tag phân loại phụ | `Outline` |
| Token đã chọn có thể gỡ | `Outline` + icon phải |

## 8. State system

### 8.1 Default

| Style | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Filled` | `#EDEFFE` | `#EDEFFE` | `#4E61F6` |
| `Outline` | `#EDEFFE` rất nhẹ theo context Figma | `#4E61F6` | `#4E61F6` |

Ý nghĩa:

1. neutral brand
2. tag thường
3. selected token chung

### 8.2 Success

| Style | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Filled` | `#ECF8EF` | `#ECF8EF` | `#43B75D` |
| `Outline` | `#ECF8EF` | `#43B75D` | `#43B75D` |

Dùng cho:

1. `Đã xuất bản`
2. `Hoạt động`
3. `Thành công`

### 8.3 Info

| Style | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Filled` | `#E6F4FF` | `#E6F4FF` | `#0095FF` |
| `Outline` | `#E6F4FF` | `#0095FF` | `#0095FF` |

Dùng cho:

1. `Đang xử lý`
2. `Thông tin`
3. `Chờ duyệt`

### 8.4 Warning

| Style | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Filled` | `#FFF7E6` | `#FFF7E6` | `#FFAA00` |
| `Outline` | `#FFF7E6` | `#FFAA00` | `#FFAA00` |

Dùng cho:

1. `Bản nháp`
2. `Cần chú ý`
3. `Sắp hết hạn`

### 8.5 Error

| Style | Background | Border | Text/Icon |
| --- | --- | --- | --- |
| `Filled` | `#FDECEC` | `#FDECEC` | `#EE443F` |
| `Outline` | `#FDECEC` | `#EE443F` | `#EE443F` |

Dùng cho:

1. `Lỗi`
2. `Từ chối`
3. `Lưu trữ` nếu muốn nhấn mạnh tình trạng ngừng sử dụng

## 9. Cấu trúc thành phần

Một badge/chip đầy đủ trong Figma có thể gồm:

1. `Left icon`
2. `Text`
3. `Right icon`

Giải nghĩa:

1. `Left icon` thường là semantic cue
2. `Text` là phần bắt buộc nếu muốn đọc nhanh trong wireframe
3. `Right icon` thường là `close/remove`, vì vậy nếu có icon này thì component nghiêng về `chip`

## 10. Mapping semantic cho wireframe

| Semantic name | Figma mapping |
| --- | --- |
| `Status Badge / Success` | `Filled + Success + Small` |
| `Status Badge / Info` | `Filled + Info + Small` |
| `Status Badge / Warning` | `Filled + Warning + Small` |
| `Status Badge / Error` | `Filled + Error + Small` |
| `Filter Chip / Selected` | `Outline + Default + Medium` |
| `Filter Chip / Semantic` | `Outline + state tương ứng + Medium` |
| `Compact Meta Tag` | `Outline + state tương ứng + Tiny` |
| `Icon Token` | `Only Icons + state tương ứng + Small/Tiny` |

## 11. Quy tắc dùng trong màn hình wireframe

1. Trong bảng dữ liệu, không dùng quá nhiều màu trạng thái trên cùng một hàng nếu không có lý do nghiệp vụ rõ.
2. Một record chỉ nên có 1 badge trạng thái chính; các badge còn lại nên là phân loại phụ.
3. Chip filter nên đặt ở phía trên bảng hoặc trong thanh lọc, không trộn lẫn với badge trạng thái của record.
4. Nếu chip có thể xóa, luôn giữ icon phải theo tinh thần component gốc.
5. Với wireframe quản trị, ưu tiên text tiếng Việt rõ nghĩa hơn là label quá ngắn.

## 12. Token đề xuất cho tài liệu wireframe

```css
:root {
  --wf-badge-primary-bg: #EDEFFE;
  --wf-badge-primary-text: #4E61F6;
  --wf-badge-primary-border: #4E61F6;

  --wf-badge-success-bg: #ECF8EF;
  --wf-badge-success-text: #43B75D;
  --wf-badge-success-border: #43B75D;

  --wf-badge-info-bg: #E6F4FF;
  --wf-badge-info-text: #0095FF;
  --wf-badge-info-border: #0095FF;

  --wf-badge-warning-bg: #FFF7E6;
  --wf-badge-warning-text: #FFAA00;
  --wf-badge-warning-border: #FFAA00;

  --wf-badge-error-bg: #FDECEC;
  --wf-badge-error-text: #EE443F;
  --wf-badge-error-border: #EE443F;

  --wf-badge-radius-md: 12px;
  --wf-badge-radius-sm: 8px;
}
```

## 13. Kết luận sử dụng

Nếu chưa chắc nên dùng biến thể nào:

1. `Badge trạng thái trong bảng`: `Small + Filled`
2. `Chip lọc`: `Medium + Outline`
3. `Tag compact`: `Tiny + Outline`
4. `Only Icons`: chỉ dùng khi không làm giảm độ rõ của nghiệp vụ
