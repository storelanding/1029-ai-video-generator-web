# AI Video Generator — website

Trang tĩnh giới thiệu app Android AI Video Generator trên Google Play. Không có bước build: deploy thẳng thư mục gốc.

## Deploy

- **Vercel:** Add New → Project → import repo. Framework **Other**, để trống build command, output directory `.`. Thêm tên miền ở Settings → Domains.
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → chọn repo. Framework preset **None**, để trống build command, output directory `/`. Thêm tên miền ở Custom domains.

## Link khai báo trên Google Play

- **app-ads.txt:** `https://<tên miền>/app-ads.txt`. Tên miền phải trùng website nhà phát triển khai báo trên store.
- **Privacy Policy URL:** `https://<tên miền>/policies.html`
- **Data deletion URL:** `https://<tên miền>/policies.html#delete-data`

`site.json` lưu metadata, danh sách tính năng và nguồn ảnh để dùng khi cập nhật site.
