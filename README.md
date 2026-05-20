# Freelance Landing Page

Single-file portfolio site for **Senior .NET 8 + Angular** freelance positioning.

## 🎯 Quick Edit Checklist (5 phút)

Mở `index.html`, dùng Find & Replace (`Ctrl+H`) cho các placeholder sau:

| Placeholder | Thay bằng | Ghi chú |
|---|---|---|
| `[YOUR_NAME]` | Tên đầy đủ, vd: `Nguyen Van A` | Hiện ở tab title + footer |
| `[YOUR_HANDLE]` | Handle/nickname, vd: `quoctrung` | Logo nav, dùng tên ngắn |
| `[YOUR_EMAIL]` | Email liên hệ | Nút contact + mailto link |
| `[YOUR_LINKEDIN_URL]` | URL LinkedIn đầy đủ | Có thể bỏ nếu chưa có |
| `[YOUR_GITHUB_URL]` | URL GitHub đầy đủ | Có thể bỏ nếu chưa có |
| `[PROJECT_1_NAME]` → `[PROJECT_4_NAME]` | Tên 4 project tâm đắc | Có thể edit hoặc xóa bớt card |

**Description của 4 project** — sửa text trong `<p>...</p>` của mỗi `<article>`. Mỗi mô tả nên có 1 con số (`processing 2M+ tx/day`, `reduced load time by 60%`) — số khô = thuyết phục.

**Stats hero** (`7+`, `40+`, `15+`, `99%`) — chỉnh cho thật. Đừng phóng đại lố.

## 🚀 Deploy free (chọn 1 cách)

### Cách 1 — Vercel (khuyên dùng, 2 phút)
```bash
npm i -g vercel
cd C:\D\Project\Freelancer
vercel
```
Trả lời prompts → site live tại `https://[your-project].vercel.app`. Free forever, SSL, CDN.

### Cách 2 — Netlify Drop (cực nhanh, không cần CLI)
1. Mở https://app.netlify.com/drop
2. Kéo nguyên folder `C:\D\Project\Freelancer` vào
3. Site live trong 10 giây với URL random — đổi sau

### Cách 3 — GitHub Pages
1. Tạo repo public tên `[username].github.io`
2. Push `index.html` lên
3. Site live tại `https://[username].github.io`

## 💼 Cách dùng để bid job

Sau khi deploy, paste URL site này vào **mọi proposal** trên Freelancer/Upwork:

> *"Portfolio: https://[your-url] — case studies + full stack overview."*

Client thấy site sạch + content cụ thể → tỷ lệ trúng bid tăng đáng kể so với proposal không link.

## 🎨 Tùy chỉnh thêm (optional)

- **Đổi màu accent**: tìm `#ff6b35` trong `<script>tailwind.config` và đổi sang màu khác (xanh `#3b82f6`, tím `#a855f7`, etc.)
- **Đổi font**: thay link Google Fonts ở `<head>` và `fontFamily` trong tailwind config
- **Bớt card project**: xóa nguyên block `<article>...</article>` nào không cần
- **Thêm section blog/testimonial**: copy pattern từ section có sẵn
