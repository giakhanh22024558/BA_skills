# Wireframe Pop-Up System Design

## 1. Mục đích

Tài liệu này đặc tả hệ thống `pop-up` cho wireframe dựa trên node `221:1504` trong file Figma `Design System (Community)`.

Phạm vi:

1. Chuẩn hóa bố cục pop-up theo title, message, input và nhóm nút.
2. Xác định pattern nào phù hợp cho thông báo, xác nhận, nhập nhanh và cảnh báo thao tác.
3. Tạo source of truth cho modal/popup nhẹ trong thư mục `analysis/wireframes/`.

## 2. Những gì Figma đang định nghĩa

Từ node `221:1504`, component `Pop-Up` đang được tổ chức theo 2 trục chính:

1. `Button Layout`: `Horizontal Buttons`, `Vertical Buttons`
2. `Content`:
   - `Text + H-Buttons`
   - `Text + V-Buttons`
   - `Text + Input + H-Buttons`
   - `Text + Input + V-Buttons`

Ngoài ra Figma còn cho phép bật/tắt từng phần tử:

1. `title`
2. `message`
3. `input`
4. `leftButton`
5. `rightButton`
6. `topButton`
7. `bottomButton`

Điều này cho thấy pop-up được thiết kế theo kiểu `content assembly`, không phải chỉ có một layout cố định.

## 3. Token gốc đọc được từ Figma

### 3.1 Surface / border / text

- `Grey/50`: `#F9FAFB`
- `Grey/100`: `#F3F4F6`
- `Grey/200`: `#E5E7EA`
- `White/100%`: `#FFFFFF`
- `Text Color/text-primary-black`: `#131927`
- `Text Color/text-secondary-dark-grey`: `#6D717F`

### 3.2 Brand

- `Primary/500`: `#4E61F6`

### 3.3 Typography

- `H1`: `48 / 58 / 600` chỉ dùng cho trang docs Figma, không áp dụng cho popup thực tế
- `H5`: `24 / 28 / 600`
- `S2`: `16 / 24 / 600`
- `B1`: `16 / 24 / 400`
- `B3`: `14 / 20 / 400`
- `Button Large`: `16 / 20 / 600`

### 3.4 Radius / spacing

- `radius-sm`: `12px`
- spacing chính trong card popup: `24px`
- spacing giữa title và message: `4px`
- spacing giữa các nút: `16px`

## 4. Khung popup gốc

Theo design context, popup mặc định có:

1. nền `Grey/50`
2. viền `Grey/100`
3. bo góc `12px`
4. padding `24px`
5. width cố định `350px`
6. layout theo cột với khoảng cách `24px`

Quy đổi cho wireframe:

1. Đây là `compact modal / pop-up card`, không phải modal lớn dạng form đầy đủ.
2. Phù hợp nhất cho xác nhận thao tác, thông báo ngắn, nhập một trường đơn lẻ, hoặc chọn nhanh.

## 5. Anatomy

Một pop-up tiêu chuẩn trong Figma gồm 3 lớp:

1. `Content block`
2. `Optional input block`
3. `Action block`

### 5.1 Content block

Gồm:

1. `Title`
2. `Message`

Typography:

1. `Title`: `16 / 24 / 600`
2. `Message`: `14 / 20 / 400`

### 5.2 Input block

Gồm:

1. một input đơn
2. dùng style gần với `Input / Large`
3. placeholder `16 / 24 / 400`, màu disabled-like `#9EA2AE`

### 5.3 Action block

Gồm:

1. `Primary button`
2. `Secondary button`

Button trong popup đang map đúng với button system:

1. `Filled` cho nút chính
2. `Outline` cho nút phụ
3. chiều cao `48px`
4. text `16 / 20 / 600`

## 6. Các pattern nội dung từ Figma

### 6.1 Text + H-Buttons

Dùng khi:

1. popup xác nhận đơn giản
2. có 2 hành động song song
3. cần giữ chiều cao gọn

Ví dụ:

1. `Xác nhận xuất bản`
2. `Xóa bản nháp`
3. `Hủy thay đổi`

### 6.2 Text + V-Buttons

Dùng khi:

1. muốn tách mạnh nút chính và nút phụ
2. label nút dài
3. hành động cần nhấn mạnh tuần tự từ trên xuống

Ví dụ:

1. `Tiếp tục`
2. `Quay lại`

### 6.3 Text + Input + H-Buttons

Dùng khi:

1. cần nhập nhanh 1 trường
2. xác nhận bằng text ngắn
3. nhập tên, lý do, ghi chú ngắn

Ví dụ:

1. `Nhập tên danh mục`
2. `Nhập lý do từ chối`

### 6.4 Text + Input + V-Buttons

Dùng khi:

1. có input và cần nút rõ ràng hơn
2. màn hẹp hoặc label nút dài
3. hành động chính cần tách riêng

## 7. Button layout rules

### 7.1 Horizontal Buttons

Đặc điểm:

1. hai nút chia đều chiều ngang
2. hợp với hành động ngang cấp
3. tiết kiệm chiều cao

Dùng khi:

1. `Đồng ý / Hủy`
2. `Lưu / Đóng`
3. `Xóa / Giữ lại`

### 7.2 Vertical Buttons

Đặc điểm:

1. nút xếp chồng
2. nhấn mạnh thứ tự ưu tiên từ trên xuống
3. phù hợp label dài hoặc cảnh báo cần rõ

Dùng khi:

1. hành động chính cần nổi bật rõ ràng
2. nút phụ là phương án ít ưu tiên hơn

## 8. Kích thước và nhịp

| Thành phần | Giá trị từ Figma |
| --- | --- |
| Width popup | `350px` |
| Padding card | `24px` |
| Gap block lớn | `24px` |
| Gap title/message | `4px` |
| Gap giữa 2 nút | `16px` |
| Button height | `48px` |
| Input height | `48px` |
| Radius card | `12px` |

Khuyến nghị:

1. Giữ width `350px` cho popup chuẩn.
2. Chỉ mở rộng khi message dài hoặc input phức tạp hơn một field.
3. Nếu nội dung đã vượt quá một input và hai action, nên cân nhắc dùng `modal` thay vì `pop-up`.

## 9. Quy tắc nội dung

### 9.1 Title

Nên:

1. ngắn
2. nói đúng hành động
3. không mơ hồ

Ví dụ tốt:

1. `Xóa khóa học`
2. `Xuất bản khóa học`
3. `Tạo danh mục mới`

### 9.2 Message

Theo đúng tinh thần Figma:

1. message ngắn
2. đủ ngữ cảnh
3. không biến popup thành đoạn mô tả dài

Khuyến nghị:

1. tối đa 2 đến 3 dòng trong popup chuẩn
2. nếu cần giải thích dài hơn, chuyển sang modal đầy đủ hoặc trang riêng

### 9.3 Input

Chỉ dùng khi:

1. cần một giá trị ngắn
2. không cần nhiều trường
3. người dùng có thể hoàn thành rất nhanh

Không nên dùng popup input cho:

1. form nhiều trường
2. upload file
3. logic validation phức tạp

## 10. Mapping semantic cho wireframe

| Semantic name | Figma mapping |
| --- | --- |
| `Confirm Pop-Up` | `Text + H-Buttons` |
| `Alert Pop-Up` | `Text + V-Buttons` |
| `Quick Create Pop-Up` | `Text + Input + H-Buttons` |
| `Reason Input Pop-Up` | `Text + Input + V-Buttons` |

## 11. Mapping hành động

| Vai trò | Visual mapping |
| --- | --- |
| Nút chính | `Filled` |
| Nút phụ | `Outline` |
| Hành động hủy / quay lại | thường là nút phụ |
| Hành động xác nhận | thường là nút chính |

Trong wireframe:

1. luôn đặt thứ bậc hành động rõ
2. không để 2 nút cùng mức nhấn như nhau nếu không có lý do đặc biệt

## 12. Quy tắc dùng trong thư mục wireframe

1. Popup chỉ dùng cho tác vụ ngắn, rõ, ít quyết định.
2. Nếu có hơn 1 input hoặc cần giải thích dài, chuyển sang modal/trang riêng.
3. Với popup xác nhận xóa hoặc tác vụ rủi ro, message phải nêu rõ đối tượng bị tác động.
4. Không thêm note phụ trong popup nếu người dùng không yêu cầu, theo convention chung của wireframe.
5. Ngôn ngữ trên popup phải đồng bộ với ngôn ngữ toàn màn hình.

## 13. Token đề xuất cho tài liệu wireframe

```css
:root {
  --wf-popup-bg: #F9FAFB;
  --wf-popup-surface: #FFFFFF;
  --wf-popup-border: #F3F4F6;
  --wf-popup-text: #131927;
  --wf-popup-text-muted: #6D717F;
  --wf-popup-accent: #4E61F6;
  --wf-popup-radius: 12px;
  --wf-popup-padding: 24px;
  --wf-popup-gap: 24px;
}
```

## 14. Kết luận sử dụng

Nếu chưa chắc nên dùng pattern nào:

1. `Xác nhận đơn giản`: `Text + H-Buttons`
2. `Cảnh báo / lựa chọn rõ thứ tự`: `Text + V-Buttons`
3. `Nhập nhanh 1 trường`: `Text + Input + H-Buttons`
4. `Nhập nhanh nhưng cần nhấn mạnh hành động`: `Text + Input + V-Buttons`
