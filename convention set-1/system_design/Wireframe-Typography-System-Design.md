# Wireframe Typography System Design

## 1. Mục đích

Tài liệu này định nghĩa typography system cho wireframe và UI foundation của dự án dựa trên node `7:4` trong file Figma `Design System (Community)`.

Mục tiêu:

1. Chuẩn hóa scale chữ toàn hệ thống.
2. Chỉ rõ khi nào nên dùng từng cỡ chữ, từng weight, từng cấp heading/body/caption.
3. Giảm tình trạng mỗi màn dùng một kiểu typography khác nhau.
4. Tạo nền thống nhất cho wireframe, UI spec và implementation.

## 2. Typeface và nguyên tắc chung

### 2.1 Typeface gốc

Figma đang dùng:

- `Inter`

### 2.2 Màu text foundation

Token text chính đọc được:

- `Text Color/text-primary-black`: `#131927`

Khuyến nghị map semantic:

- Text chính: `#131927`
- Text phụ: dùng nhóm grey của color system, thường là `#6D717F`
- Text yếu / placeholder / meta: `#9EA2AE`

### 2.3 Nguyên tắc chung

1. Chỉ dùng một scale đã định nghĩa, không tự chèn size lẻ nếu chưa có lý do thật sự rõ.
2. Heading dùng `Semi Bold`.
3. Body dùng `Regular` hoặc `Medium` tùy mức nhấn.
4. Caption dùng cho thông tin phụ, không dùng để thay body chính.
5. Label cần nhất quán vì ảnh hưởng trực tiếp đến readability của form và table.
6. Trong wireframe, ưu tiên rõ hierarchy hơn là “trông đẹp”.

## 3. Typography scale đọc từ Figma

## 3.1 Headlines

| Token | Weight | Size | Line height | Letter spacing |
| --- | --- | --- | --- | --- |
| `H1` | `600` | `48` | `58` | `0` |
| `H2` | `600` | `40` | `48` | `0` |
| `H3` | `600` | `32` | `38` | `0` |
| `H4` | `600` | `28` | `34` | `0` |
| `H5` | `600` | `24` | `28` | `0` |

## 3.2 Subtitles

| Token | Weight | Size | Line height | Letter spacing |
| --- | --- | --- | --- | --- |
| `S1. Subtitle` | `600` | `18` | `28` | `0` |
| `S2. Subtitle` | `600` | `16` | `24` | `0` |

## 3.3 Body

| Token | Weight | Size | Line height | Letter spacing |
| --- | --- | --- | --- | --- |
| `B1. Body` | `400` | `16` | `24` | `0` |
| `B2. Body` | `500` | `16` | `24` | `0` |
| `B3. Body` | `400` | `14` | `20` | `0` |
| `B4. Body` | `500` | `14` | `20` | `0` |

## 3.4 Captions

| Token | Weight | Size | Line height | Letter spacing |
| --- | --- | --- | --- | --- |
| `C1. Caption` | `400` | `12` | `16` | `0` |
| `C2. Caption` | `500` | `12` | `16` | `0` |
| `C3. Caption` | `500` | `10` | `14` | `0` |

## 3.5 Labels

| Token | Weight | Size | Line height | Letter spacing |
| --- | --- | --- | --- | --- |
| `LABEL` | `500` | `12` | `16` | `0` |

## 3.6 Button fonts

| Token | Weight | Size | Line height | Letter spacing |
| --- | --- | --- | --- | --- |
| `Button Font/Giant` | `600` | `18` | `24` | `0` |
| `Button Font/Large` | `600` | `16` | `20` | `0` |
| `Button Font/Medium` | `600` | `14` | `16` | `0` |
| `Button Font/Small` | `600` | `12` | `16` | `0` |
| `Button Font/Tiny` | `600` | `10` | `12` | `0` |

## 4. Semantic use rules

Thay vì chỉ đọc token như “H3” hay “B4”, team nên dùng theo semantic role bên dưới.

## 4.1 Page-level hierarchy

| Semantic role | Token nên dùng | Dùng cho |
| --- | --- | --- |
| `Page Hero Title` | `H1` | Landing nội bộ, dashboard hero, màn intro lớn |
| `Primary Page Title` | `H3` hoặc `H4` | Title chính của màn admin, management page, module page |
| `Secondary Page Title` | `H5` | Title của trang con, panel lớn, drawer lớn |
| `Page Subtitle` | `B1` | Dòng mô tả ngay dưới page title |
| `Page Eyebrow` | `LABEL` hoặc `C2` | Module tag như `Academic Operations`, `System`, `Audit` |

Khuyến nghị thực tế cho admin system:

1. Phần lớn màn CRUD/admin nên dùng `H4` hoặc `H5` cho page title.
2. `H1` và `H2` chỉ dùng ở các màn rất lớn hoặc overview quan trọng.
3. Nếu trang có card shell như trang `Course operations`, `H4` là phù hợp nhất.

## 4.2 Section-level hierarchy

| Semantic role | Token nên dùng | Dùng cho |
| --- | --- | --- |
| `Section Title - Strong` | `H5` | Tiêu đề khối lớn trong page |
| `Section Title - Standard` | `S1` | Tiêu đề card, khối table, khối form |
| `Section Subtitle` | `S2` hoặc `B1` | Mô tả ngắn cho section |
| `Group Label` | `LABEL` | Tên nhóm field, tên cụm control, eyebrow nhỏ |

Quy tắc:

1. Nếu section là block nội dung chính, dùng `S1`.
2. Nếu section chỉ là block phụ hoặc lặp nhiều lần, dùng `S2`.
3. Không dùng `H3+` cho card title thông thường trong admin page.

## 4.3 Content hierarchy

| Semantic role | Token nên dùng | Dùng cho |
| --- | --- | --- |
| `Body Primary` | `B1` | Đoạn mô tả chuẩn, text đọc chính |
| `Body Primary Emphasis` | `B2` | Text cần nhấn nhẹ, selected text, row quan trọng |
| `Body Compact` | `B3` | Table cell, compact lists, panel dày thông tin |
| `Body Compact Emphasis` | `B4` | Giá trị quan trọng trong compact layout |

Quy tắc:

1. `B1` là default cho mô tả và nội dung đọc.
2. `B2` dùng để tăng weight, không dùng để thay heading.
3. `B3` là default tốt cho table và dense admin UI.
4. `B4` dùng khi cần nhấn trong table, form summary, card meta.

## 4.4 Support hierarchy

| Semantic role | Token nên dùng | Dùng cho |
| --- | --- | --- |
| `Caption Standard` | `C1` | Helper text, metadata phụ |
| `Caption Emphasis` | `C2` | Table header nhỏ, badge text, overline phụ |
| `Caption Tiny` | `C3` | Timestamp rất phụ, supershort meta, tiny utility note |
| `Field Label` | `LABEL` | Label cho input, filter, select, textarea |

Quy tắc:

1. `C1` dùng cho helper text mặc định.
2. `C2` dùng khi cần caption nhưng có nhấn.
3. `C3` chỉ dùng rất hạn chế vì dễ mất readability.
4. `LABEL` không nên thay bằng `C2` trong form nếu muốn toàn hệ thống đồng nhất.

## 5. Nên dùng cỡ chữ nào ở vị trí nào

Đây là phần quan trọng nhất để team áp dụng thống nhất.

## 5.1 Trên trang admin / management page

| Vị trí | Typography khuyến nghị |
| --- | --- |
| Eyebrow module | `LABEL` hoặc `C2` |
| Page title chính | `H4` |
| Page subtitle / description | `B1` |
| Tab label | `B2` hoặc `B1` |
| Filter label | `LABEL` |
| Filter input text | `B3` hoặc `B1` tùy size component |
| Table header | `C2` hoặc `LABEL` |
| Table cell mặc định | `B3` |
| Table cell cần nhấn | `B4` |
| Empty state text | `B1` |
| Footer note | `C1` |

## 5.2 Trong form

| Vị trí | Typography khuyến nghị |
| --- | --- |
| Form title | `S1` |
| Form intro text | `B1` |
| Section title trong form | `S2` |
| Field label | `LABEL` |
| Input value large | `B1` |
| Input value medium | `B3` |
| Helper text | `C1` |
| Error / warning helper | `C1` cùng semantic color |

## 5.3 Trong card, list và summary

| Vị trí | Typography khuyến nghị |
| --- | --- |
| Card title | `S1` hoặc `S2` |
| Card description | `B3` hoặc `B1` |
| KPI number lớn | `H4`, `H5` hoặc `S1` tùy mức nhấn |
| KPI label | `C2` hoặc `LABEL` |
| Meta item label | `C1` |
| Meta item value | `B3` hoặc `B4` |

## 5.4 Trong action và navigation

| Vị trí | Typography khuyến nghị |
| --- | --- |
| Sidebar nav item | `B2` hoặc `B1` |
| Primary button | dùng `Button Font` đúng size |
| Secondary button | dùng `Button Font` đúng size |
| Inline text action | `B3`, `B4` hoặc `C2` |

## 6. Decision rules nhanh

Nếu team phân vân giữa các token, dùng các rule sau:

1. Nếu đó là title của cả màn: ưu tiên `H4`.
2. Nếu đó là title của một khối/card: ưu tiên `S1`.
3. Nếu đó là đoạn mô tả chuẩn: ưu tiên `B1`.
4. Nếu đó là nội dung dày thông tin trong table/list: ưu tiên `B3`.
5. Nếu đó là label của field: luôn dùng `LABEL`.
6. Nếu đó là helper/meta nhỏ: ưu tiên `C1`.
7. Nếu cần nhấn nhưng chưa đủ cấp heading: dùng bản `Medium` tương ứng như `B2`, `B4`, `C2`.

## 7. Anti-patterns cần tránh

1. Dùng `H1` đến `H3` cho mọi page admin thông thường.
2. Dùng `B2` hoặc `B4` thay cho heading chỉ để làm chữ đậm hơn.
3. Dùng `Caption` cho nội dung chính cần đọc nhiều.
4. Trộn `LABEL`, `C2`, `B4` lung tung cho cùng một vai trò field label.
5. Dùng `C3` cho nội dung quan trọng hoặc text cần người dùng scan nhanh.
6. Tạo size trung gian như `15px`, `13px`, `22px` nếu chưa có trong system.

## 8. Mapping thực tế cho wireframe đã có

Áp dụng lên trang `Admin Course Operations Wireframe`:

| Thành phần | Typography nên dùng |
| --- | --- |
| `Academic Operations` | `LABEL` hoặc `C2` |
| `Course operations` | `H4` |
| `Manage courses, categories...` | `B1` |
| `Courses / Categories / Ownership Requests` | `B2` |
| `Search courses`, `Status`, `Format` | `LABEL` |
| Input text | `B3` |
| Table header | `C2` hoặc `LABEL` |
| `No data available` | `B1` |
| Ghi chú cuối trang | `C1` |

## 9. CSS tokens đề xuất

```css
:root {
  --wf-font-family: "Inter", "Segoe UI", Arial, sans-serif;

  --wf-h1: 600 48px/58px var(--wf-font-family);
  --wf-h2: 600 40px/48px var(--wf-font-family);
  --wf-h3: 600 32px/38px var(--wf-font-family);
  --wf-h4: 600 28px/34px var(--wf-font-family);
  --wf-h5: 600 24px/28px var(--wf-font-family);

  --wf-s1: 600 18px/28px var(--wf-font-family);
  --wf-s2: 600 16px/24px var(--wf-font-family);

  --wf-b1: 400 16px/24px var(--wf-font-family);
  --wf-b2: 500 16px/24px var(--wf-font-family);
  --wf-b3: 400 14px/20px var(--wf-font-family);
  --wf-b4: 500 14px/20px var(--wf-font-family);

  --wf-c1: 400 12px/16px var(--wf-font-family);
  --wf-c2: 500 12px/16px var(--wf-font-family);
  --wf-c3: 500 10px/14px var(--wf-font-family);

  --wf-label: 500 12px/16px var(--wf-font-family);
}
```

## 10. Quy tắc mở rộng

Khi tạo thêm system design hoặc wireframe mới trong thư mục `analysis/wireframes/`:

1. Page title mặc định bắt đầu từ `H4`, chỉ tăng lên nếu màn thực sự cần mức nhấn lớn hơn.
2. Card title mặc định bắt đầu từ `S1`.
3. Form labels luôn bám `LABEL`.
4. Table/list content mặc định bám `B3`.
5. Notes, helper, metadata mặc định bám `C1`.
6. Button không dùng body text mà luôn dùng nhóm `Button Font` theo spec button.
