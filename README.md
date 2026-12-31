# loves me, loves me not

15 bông cúc trắng được tung vào một bó hoa gói giấy xanh, thắt nơ vàng, vẽ hoàn toàn bằng chữ cái trên `<canvas>`.
Tất cả nằm trong một file `index.html`: không thư viện, không build step.

- **Click / chạm vào hoa**: camera phóng gần và bứt một cánh (hoặc bấm Tab tới khung hình rồi Enter). Click ra ngoài, bấm Esc hoặc đợi vài giây để lùi ra.
- **toss again**: tung lại một bó hoa mới.

Xem thử trên máy: mở thẳng `index.html` bằng trình duyệt.

## Đưa lên GitHub Pages

### Cách 1: chỉ dùng trình duyệt

1. Vào <https://github.com/new>, đặt tên repo (ví dụ `daisies`), chọn **Public**, bấm **Create repository**.
2. Ở trang repo vừa tạo, bấm **uploading an existing file**, kéo `index.html` và `README.md` vào, bấm **Commit changes**.
3. Vào **Settings → Pages**. Ở **Source** chọn **Deploy from a branch**; ở **Branch** chọn `main` và `/ (root)`, bấm **Save**.
4. Đợi khoảng 1 phút rồi tải lại trang đó. Địa chỉ web có dạng `https://<username>.github.io/daisies/`.

### Cách 2: dùng git

Tạo repo trống trên GitHub như bước 1 ở trên, rồi mở terminal trong thư mục này:

```bash
git init -b main
git add index.html README.md
git commit -m "Toss fifteen daisies"
git remote add origin https://github.com/<username>/daisies.git
git push -u origin main
```

Sau đó làm bước 3 và 4 ở trên. Từ lần sau, chỉ cần commit và `git push`, trang sẽ tự cập nhật.

Lưu ý: với tài khoản GitHub miễn phí, repo phải để **Public** thì mới bật được Pages.

## Tuỳ chỉnh

Các thông số nằm ở đầu thẻ `<script>` trong `index.html`:

| Tên | Ý nghĩa |
| --- | --- |
| `FPS` | Tốc độ khung hình, mặc định 30; đặt 60 nếu muốn mượt hơn |
| `GAP`, `AIR` | Khoảng cách giữa hai lần tung và thời gian bay (giây) |
| `ZOOM` | Độ phóng khi bứt cánh |
| `AT` | Điểm đáp `x, y` và bán kính của từng bông |
| `WORDS` | Từ dùng để vẽ từng phần: cánh, nhụy, giấy gói, lá, nơ |
# flower
