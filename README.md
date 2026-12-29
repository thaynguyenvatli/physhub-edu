# PHYSHUB-EDU

Thư viện mô phỏng Vật lí THPT lớp 10, 11, 12, xếp theo khối lớp và chủ đề, chạy trực tiếp trên trình duyệt.

Trang web: https://thaynguyenvatli.github.io/physhub-edu/

## Cấu trúc

- `index.html`: trang chính (Trang chủ, Mô phỏng, Ngân hàng câu hỏi)
- `sims.json`: danh sách mô phỏng
- `sims/`: mỗi mô phỏng là một tệp HTML
- `thumbs/`: ảnh thẻ mô phỏng (720×480, WebP)

## Thêm mô phỏng

Thêm tệp vào `sims/`, một dòng vào `sims.json` và ảnh `thumbs/<id>.webp`.

## Chạy trên máy

```
python3 -m http.server
```

rồi mở http://localhost:8000. Các mô phỏng 3D tải three.js từ CDN nên cần có mạng.
