# tudien-vietnhat-data

Kho dữ liệu động (100% tự biên soạn, sạch bản quyền) cho ứng dụng Android **Từ Điển Ngữ Pháp Việt Nhật** (`com.longnguyenit1989.tudienvietnhat`).

## Cách triển khai miễn phí 100% trên Cloudflare Pages (không dùng R2)
1. Tạo repo GitHub mới tên **`tudien-vietnhat-data`** và push thư mục này lên nhánh `main`.
2. Vào **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
3. Chọn repo `tudien-vietnhat-data`, để trống Build command, Build output directory là `/` → bấm **Save and Deploy**.
4. Cloudflare sẽ cấp domain miễn phí `https://tudien-vietnhat-data.pages.dev` (HTTPS + băng thông không giới hạn).
