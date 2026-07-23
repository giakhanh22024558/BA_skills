# Wireframe Conventions

## 1. Mục đích

Tài liệu này lưu các quy ước bắt buộc khi vẽ wireframe trong thư mục `FosEdu-Documentation/analysis/wireframes/`.

## 2. Quy ước hiện hành

### 2.1 Bộ icon bắt buộc

Trên wireframe:

1. Luôn sử dụng `Font Awesome` từ CDN cho các wireframe HTML hiện tại.
2. Ưu tiên các icon thuộc bộ `free` và dùng class `fa-solid` để tránh lỗi không hiển thị icon.
3. Không trộn icon từ nhiều bộ khác nhau trên cùng một wireframe.
4. Nếu cần icon mới, ưu tiên tìm icon tương đương ngay trong bộ `Font Awesome Free` trước khi dùng phương án khác.
5. Nếu chưa có icon phù hợp trong `Font Awesome Free`, cần hỏi lại hoặc ghi rõ trong tài liệu mô tả, không tự chuyển sang bộ icon khác.

### 2.2 Cách nhúng icon trong HTML wireframe

Trên wireframe HTML:

1. Import CDN trong thẻ `head`:

```html
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css"
  referrerpolicy="no-referrer"
/>
```

2. Dùng thẻ `<i>` với class icon, ví dụ:

```html
<i class="fa-solid fa-house"></i>
<i class="fa-solid fa-gear"></i>
<i class="fa-solid fa-ellipsis"></i>
```

3. Không dùng inline SVG cho icon nếu wireframe đã theo convention Font Awesome.
4. Khi chọn icon, ưu tiên icon đơn giản, dễ đọc, đúng nghĩa nghiệp vụ hơn là icon trang trí.

### 2.3 Không thêm note mặc định trên wireframe

Trên wireframe:

1. Không thêm các dòng note, helper note, chú thích diễn giải, hay dòng giải thích bổ sung ở bất kỳ vị trí nào trên màn hình.
2. Chỉ được thêm note nếu người dùng hoặc người review chỉ định rõ là cần note đó xuất hiện trên wireframe.
3. Nếu cần truyền đạt logic cho team nội bộ mà không phải là nội dung UI thật, hãy đặt trong file `.md` mô tả hoặc convention, không đặt trực tiếp trên wireframe.

### 2.4 Phân biệt nội dung UI và nội dung chú thích

Được giữ trên wireframe:

1. Label thật của field
2. Tên tab
3. Tên button
4. Empty state text
5. Dữ liệu mẫu hoặc placeholder nếu đó là một phần của UI

Không giữ trên wireframe mặc định:

1. Ghi chú kiểu "dùng để..."
2. Dòng giải thích semantic state
3. Chú thích implementation
4. Ghi chú mô tả component cho team thiết kế/dev

### 2.5 Required field marker

Trên wireframe form:

1. Với field bắt buộc, giữ dấu `*` ngay sau label field.
2. Chỉ dấu `*` dùng màu đỏ để phân biệt required state; phần text của label vẫn giữ màu label mặc định.
3. Ưu tiên dùng class chung `.wf-required-mark` thay vì hardcode màu inline để bảo đảm đồng nhất giữa các màn.
4. Rule này áp dụng cho các màn create/edit có form nhập liệu, bao gồm màn tạo mới khóa học.

### 2.6 Không dùng page subtitle mang tính chú thích nội bộ

Trên wireframe:

1. Không thêm `wf-page-subtitle` nếu nội dung chỉ nhằm giải thích màn hình cho team nội bộ.
2. Các câu như "màn này dùng để...", "được mở từ...", "người dùng được phép..." không phải UI thật thì không hiển thị trên wireframe.
3. Nếu cần lưu ngữ cảnh cho BA, design hoặc dev, đặt trong file mô tả `.md` hoặc convention, không đặt dưới page title.

### 2.7 Editable input không dùng nền xám

Trên wireframe form:

1. Các input hoặc textarea còn cho phép chỉnh sửa phải giữ nền trắng / màu surface mặc định, không dùng nền xám chỉ vì field đang có dữ liệu.
2. Nền xám nhạt chỉ dùng cho trạng thái read-only, disabled hoặc visual field không thể thao tác.
3. Nếu field editable đang ở trạng thái có sẵn dữ liệu, chỉ thể hiện bằng value đã điền; không dùng background xám để phân biệt.

## 3. Áp dụng

Khi tạo mới hoặc chỉnh sửa wireframe:

1. Kiểm tra và loại bỏ toàn bộ các dòng note không phải là UI thật.
2. Nếu người dùng yêu cầu giữ note, chỉ thêm đúng các note đã được chỉ định.
3. Kiểm tra lại toàn bộ icon để bảo đảm chúng cùng thuộc `Font Awesome Free`.
4. Ưu tiên dùng `fa-solid` nếu không có lý do rõ ràng để chọn style khác.
