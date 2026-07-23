# Wireframe Pagination System Design

## 1. Mục đích

Tài liệu này đặc tả hệ thống `pagination` cho wireframe dựa trên node `235:6281` trong file Figma `Design System (Community)`.

Phạm vi:

1. Chuẩn hóa cấu trúc item phân trang gồm số trang và nút điều hướng.
2. Dịch token từ Figma sang semantic guideline dễ áp dụng cho table/list trong wireframe.
3. Tạo source of truth cho các màn danh sách nhiều bản ghi trong thư mục `analysis/wireframes/`.

## 2. Những gì Figma đang định nghĩa

Từ node `235:6281`, pagination đang được tổ chức theo:

1. `Pagination (Item)` cho từng phần tử đơn lẻ.
2. `Content`: `Text` hoặc `Icon`
3. Trang ví dụ cho thấy các trạng thái:
   - `Default`
   - `Hover`
   - `Focus`
   - `Selected`
   - `Disabled`

Design context code trả về chủ yếu render `Default` và `Selected`. Các state `Hover`, `Focus`, `Disabled` được thể hiện trong board Figma, nên phần mapping dưới đây có một phần là suy luận trực tiếp từ pattern màu và component behavior của hệ design system.

## 3. Token gốc đọc được từ Figma

### 3.1 Màu sắc

- `Grey/900`: `#131927`
- `White/100%`: `#FFFFFF`
- `Primary/500`: `#4E61F6`
- `Primary/50`: `#EDEFFE`

### 3.2 Typography

- `Text Font/B1. Body`: `16 / 24 / 400`

### 3.3 Kích thước và spacing

Từ design context:

1. Mỗi item có `size 48px`
2. `padding 12px`
3. `radius 24px`
4. `gap` giữa các item là `8px`
5. Text/arrow content nằm trong vùng `24px`

## 4. Anatomy

Một pagination hoàn chỉnh trong Figma gồm:

1. `Arrow Left`
2. `Page items`
3. `Arrow Right`

Mỗi `Pagination Item` gồm:

1. container tròn bo hoàn toàn
2. nội dung là số trang hoặc icon mũi tên

## 5. Item system

### 5.1 Text item

Dùng cho:

1. số trang cụ thể
2. trang hiện tại
3. trang có thể click để chuyển

Typography:

1. `16 / 24 / 400`
2. text centered

### 5.2 Icon item

Dùng cho:

1. previous page
2. next page

Quy ước trong wireframe:

1. icon trái/phải chỉ dùng cho điều hướng tuần tự
2. không thay thế số trang bằng icon nếu người dùng vẫn cần nhận biết vị trí hiện tại

## 6. Size system

| Thành phần | Giá trị |
| --- | --- |
| Item width | `48px` |
| Item height | `48px` |
| Radius | `24px` |
| Padding | `12px` |
| Content box | `24px` |
| Gap giữa item | `8px` |

Khuyến nghị:

1. Đây là size mặc định cho mọi wireframe hiện tại.
2. Không cần tạo biến thể nhỏ hơn nếu chưa có yêu cầu mật độ rất cao.
3. Với mobile wireframe, có thể giữ nguyên `48px` để đảm bảo vùng click rõ ràng.

## 7. State system

## 7.1 Default

Đặc điểm đọc được từ Figma:

1. nền trong suốt hoặc trắng
2. text/icon màu `Primary/500`
3. không có fill nhấn mạnh

Semantic:

1. trang có thể chọn
2. nút điều hướng đang khả dụng

## 7.2 Hover

Suy luận từ pattern chung của design system:

1. nền `Primary/50`
2. text/icon giữ `Primary/500` hoặc đậm hơn nhẹ

Semantic:

1. người dùng đang trỏ vào một page item

## 7.3 Focus

Suy luận từ pattern button/input trong cùng design system:

1. nền `Primary/50`
2. viền hoặc emphasis quanh item theo tông `Primary/500`

Semantic:

1. item đang được focus bằng keyboard hoặc active ring

## 7.4 Selected

Đọc trực tiếp từ Figma:

1. nền `Primary/500`
2. text màu trắng
3. item vẫn giữ size `48px`, radius `24px`

Semantic:

1. trang hiện tại
2. trạng thái active mạnh nhất trong pagination

## 7.5 Disabled

Suy luận từ hệ component chung:

1. nền trong suốt hoặc rất nhạt
2. text/icon giảm prominence
3. không nên trông clickable

Semantic:

1. arrow trái ở trang đầu
2. arrow phải ở trang cuối

## 8. Semantic rules cho wireframe

### 8.1 Khi nào cần pagination

Pagination nên dùng khi:

1. danh sách có nhiều hơn một page dữ liệu
2. table admin cần điều hướng theo page
3. cần nhìn rõ current page trong flow quản trị

Không cần pagination khi:

1. chỉ có một page dữ liệu
2. màn đang ở empty state
3. đang dùng infinite scroll làm pattern chính

### 8.2 Số lượng item hiển thị

Trong wireframe:

1. ưu tiên hiển thị `previous`, `1..n`, `next`
2. nếu số trang nhiều, có thể rút gọn bằng `...`
3. luôn giữ rõ `selected page`

### 8.3 Vị trí đặt pagination

Khuyến nghị:

1. đặt dưới bảng dữ liệu
2. căn phải hoặc căn giữa tùy layout tổng
3. nếu có summary `Hiển thị x-y / tổng z`, summary nên ở cùng hàng với pagination

## 9. Mapping semantic cho wireframe

| Semantic name | Figma mapping |
| --- | --- |
| `Pagination / Page Item` | `Text item` |
| `Pagination / Previous` | `Icon item left` |
| `Pagination / Next` | `Icon item right` |
| `Pagination / Current Page` | `Selected` |
| `Pagination / Available Page` | `Default` |
| `Pagination / Disabled Arrow` | `Disabled` |

## 10. Token đề xuất cho tài liệu wireframe

```css
:root {
  --wf-pagination-size: 48px;
  --wf-pagination-radius: 24px;
  --wf-pagination-gap: 8px;

  --wf-pagination-text: #4E61F6;
  --wf-pagination-text-active: #FFFFFF;

  --wf-pagination-bg-hover: #EDEFFE;
  --wf-pagination-bg-active: #4E61F6;
  --wf-pagination-bg-default: transparent;
}
```

## 11. Cách dùng trong folder wireframe

Trong các màn thuộc `courses/` hoặc các folder page khác:

1. dùng pagination cho bảng có nhiều page dữ liệu
2. active page phải luôn đọc được ngay
3. previous/next nên dùng icon, còn page number nên dùng text
4. nếu wireframe đã có horizontal scroll cho table, pagination vẫn nên tách riêng thành một hàng bên dưới bảng

## 12. Kết luận sử dụng

Nếu chưa chắc nên vẽ pagination thế nào:

1. Dùng item `48x48`
2. `Selected` = nền `Primary/500`, chữ trắng
3. `Default` = text `Primary/500`, nền trong suốt
4. có `arrow left` và `arrow right`
5. đặt ngay dưới bảng danh sách như pattern mặc định cho admin wireframe
