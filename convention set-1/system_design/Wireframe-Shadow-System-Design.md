# Wireframe Shadow System Design

## 1. Mục đích

Tài liệu này định nghĩa shadow system cho wireframe và UI foundation của dự án dựa trên node `118:1723` trong file Figma `Design System (Community)`.

Mục tiêu:

1. Chuẩn hóa scale elevation từ `100` đến `800`.
2. Chỉ rõ khi nào nên dùng mỗi mức shadow.
3. Giữ wireframe đủ sạch để không biến thành mockup quá polished.
4. Tạo mapping rõ ràng cho card, modal, dropdown, drawer và floating surface.

## 2. Bản chất shadow trong Figma

Node `Shadow` đang định nghĩa một thang elevation gồm 8 mức:

- `100`
- `200`
- `300`
- `400`
- `500`
- `600`
- `700`
- `800`

Mỗi mức shadow là tổ hợp của `2 lớp drop shadow`:

1. Một lớp nhỏ hơn, gần vật thể hơn
2. Một lớp rộng hơn, mềm hơn để tạo chiều sâu

Tất cả đều dùng cùng màu gốc:

- `Text Color/text-primary-black`: `#131927`

Chỉ khác nhau ở:

1. alpha
2. offset Y
3. blur radius
4. spread âm

## 3. Shadow tokens đọc từ Figma

## 3.1 Shadow 100

```text
0 4px 4px -2px rgba(19, 25, 39, 0.08)
0 2px 4px -2px rgba(19, 25, 39, 0.12)
```

## 3.2 Shadow 200

```text
0 8px 8px -4px rgba(19, 25, 39, 0.08)
0 4px 6px -4px rgba(19, 25, 39, 0.12)
```

## 3.3 Shadow 300

```text
0 8px 16px -6px rgba(19, 25, 39, 0.08)
0 6px 8px -6px rgba(19, 25, 39, 0.12)
```

## 3.4 Shadow 400

```text
0 8px 24px -4px rgba(19, 25, 39, 0.08)
0 6px 12px -6px rgba(19, 25, 39, 0.12)
```

## 3.5 Shadow 500

```text
0 10px 32px -4px rgba(19, 25, 39, 0.10)
0 6px 14px -6px rgba(19, 25, 39, 0.12)
```

## 3.6 Shadow 600

```text
0 12px 42px -4px rgba(19, 25, 39, 0.12)
0 8px 18px -6px rgba(19, 25, 39, 0.12)
```

## 3.7 Shadow 700

```text
0 14px 64px -4px rgba(19, 25, 39, 0.12)
0 8px 22px -6px rgba(19, 25, 39, 0.12)
```

## 3.8 Shadow 800

```text
0 18px 88px -4px rgba(19, 25, 39, 0.14)
0 8px 28px -6px rgba(19, 25, 39, 0.12)
```

## 4. Quy luật của scale

Quan sát từ Figma:

1. Mức shadow càng cao thì blur lớn hơn và tầm rơi xa hơn.
2. Scale tăng dần khá đều, không nhảy ngẫu nhiên.
3. Spread âm giúp shadow gọn và “hiện đại”, không bị bệt.
4. Alpha tăng rất tiết chế, chủ yếu cảm giác sâu hơn đến từ blur và distance chứ không phải làm đậm màu.

Điều này cho thấy hệ shadow đang được thiết kế để:

1. giữ bề mặt sạch
2. ưu tiên soft elevation
3. tránh cảm giác material quá nặng

## 5. Semantic elevation mapping

Để team dùng dễ hơn, nên map các mức số sang vai trò semantic như sau.

| Semantic role | Token đề xuất | Dùng cho |
| --- | --- | --- |
| `shadow-xs` | `100` | surface nhô rất nhẹ |
| `shadow-sm` | `200` | card nhẹ, tab panel, toolbar container |
| `shadow-md` | `300` | card chính, popover nhẹ |
| `shadow-lg` | `400` | dropdown, sticky panel, floating card |
| `shadow-xl` | `500` | modal nhẹ, side panel nổi |
| `shadow-2xl` | `600` | modal chuẩn, dialog chính |
| `shadow-3xl` | `700` | drawer nổi mạnh, overlay card |
| `shadow-4xl` | `800` | spotlight surface, high-priority floating layer |

## 6. Nên dùng shadow nào ở vị trí nào

## 6.1 Trong wireframe

Vì wireframe phải giữ low-fidelity, shadow cần dùng tiết chế hơn UI final.

Khuyến nghị:

| Thành phần | Shadow nên dùng |
| --- | --- |
| Main page shell card | `100` hoặc `200` |
| Card thông thường | `100` |
| Active floating mini panel | `200` |
| Empty state card | `0` hoặc `100` |
| Table container | `0` hoặc `100` |
| Sidebar | `0` hoặc chỉ border |
| Modal wireframe | `300` hoặc `400` |
| Dropdown wireframe | `200` hoặc `300` |

Rule:

1. Với wireframe, phần lớn surface nên ưu tiên `border` trước, shadow sau.
2. Không nên dùng trên `300` cho layout wireframe thông thường.
3. Chỉ tăng lên `400+` nếu đó là modal, drawer hoặc lớp nổi thật sự.

## 6.2 Trong UI final / high-fidelity

| Thành phần | Shadow nên dùng |
| --- | --- |
| Card mặc định | `100` đến `200` |
| Floating card | `300` |
| Dropdown / popover | `300` đến `400` |
| Modal | `500` đến `600` |
| Drawer | `600` đến `700` |
| Spotlight / command palette | `700` đến `800` |

## 7. Quy tắc dùng shadow

1. Một màn hình không nên có quá nhiều mức shadow khác nhau.
2. Ưu tiên tối đa 2 mức shadow trong cùng một màn wireframe.
3. Nếu 2 thành phần có cùng cấp elevation, phải dùng cùng một token.
4. Không tăng shadow chỉ để “nhìn đẹp hơn”; phải có lý do về layer hoặc hierarchy.
5. Nếu component đã có nền trắng, border rõ và khoảng cách tốt, có thể không cần shadow.

## 8. Khi nào không nên dùng shadow

Không nên dùng shadow cho:

1. table grid thông thường
2. divider section
3. input field mặc định
4. button outline / clear mặc định
5. list item phẳng
6. sidebar tĩnh nếu đã có phân chia bằng border hoặc background

Trong các trường hợp đó, `border`, `surface color` và `spacing` thường hiệu quả hơn shadow.

## 9. Mapping thực tế cho wireframe hiện có

Áp dụng cho `Admin Course Operations Wireframe`:

| Thành phần | Shadow khuyến nghị |
| --- | --- |
| Outer shell card | `100` |
| Sidebar | `0` |
| Buttons | `0` mặc định |
| Filter row | `0` |
| Data table card | `0` hoặc `100` |
| Empty state box | `0` |

Lý do:

1. trang admin này đang thiên clean layout
2. hierarchy chính đến từ spacing, border, title và actions
3. dùng shadow quá nhiều sẽ làm wireframe bị “bóng bẩy” không cần thiết

## 10. CSS tokens đề xuất

```css
:root {
  --wf-shadow-100: 0 2px 4px -2px rgba(19, 25, 39, 0.12),
    0 4px 4px -2px rgba(19, 25, 39, 0.08);

  --wf-shadow-200: 0 4px 6px -4px rgba(19, 25, 39, 0.12),
    0 8px 8px -4px rgba(19, 25, 39, 0.08);

  --wf-shadow-300: 0 6px 8px -6px rgba(19, 25, 39, 0.12),
    0 8px 16px -6px rgba(19, 25, 39, 0.08);

  --wf-shadow-400: 0 6px 12px -6px rgba(19, 25, 39, 0.12),
    0 8px 24px -4px rgba(19, 25, 39, 0.08);

  --wf-shadow-500: 0 6px 14px -6px rgba(19, 25, 39, 0.12),
    0 10px 32px -4px rgba(19, 25, 39, 0.10);

  --wf-shadow-600: 0 8px 18px -6px rgba(19, 25, 39, 0.12),
    0 12px 42px -4px rgba(19, 25, 39, 0.12);

  --wf-shadow-700: 0 8px 22px -6px rgba(19, 25, 39, 0.12),
    0 14px 64px -4px rgba(19, 25, 39, 0.12);

  --wf-shadow-800: 0 8px 28px -6px rgba(19, 25, 39, 0.12),
    0 18px 88px -4px rgba(19, 25, 39, 0.14);
}
```

## 11. Recommendation nhanh cho team

Nếu chưa chắc nên dùng shadow nào:

1. Wireframe card bình thường: `100`
2. Card có thể bỏ shadow: bỏ luôn
3. Dropdown / popover: `300`
4. Modal: `500`
5. Drawer / command palette: `600` hoặc `700`

## 12. Anti-patterns cần tránh

1. Dùng shadow mạnh cho mọi card.
2. Dùng `500+` cho các component phẳng thông thường.
3. Dùng nhiều shadow level lộn xộn trong một màn.
4. Tăng opacity đậm lên thay vì dùng scale đúng.
5. Kết hợp shadow nặng với border đậm và background quá tương phản cùng lúc.
