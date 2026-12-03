# Jelly Orb

Quả cầu thạch tương tác cho landing page, dựng bằng Three.js (r170). Không cần build: mở `index.html` là chạy (cần mạng để tải Three.js và lil-gui từ cdn.jsdelivr.net).

## Cấu trúc
- `index.html` — landing một trang: orb toàn màn hình, nút âm thanh, bảng cài đặt (icon thanh trượt).
- `studio/` — Orb studio: công cụ look-dev, chế độ Trạng thái (Rest, Listen, Think, Speak, Done, Error) và chế độ Tương tác.
- `explorations/` — các hướng đã thử: glass-jelly, jelly-orb-states, grain-orb-states, bubble-orb-states.

## Tương tác trên landing
- Di chuột / chạm: nhân nhìn theo, vỏ phồng nhẹ về phía ngón tay.
- Chạm: vết lõm và sóng lan tại điểm chạm.
- Chạm giữ ~0,3 s rồi kéo: thạch dính theo tay, kéo quá xa thì đứt và bật về.
- Vuốt trên nền: xoay có quán tính. Lăn chuột: orb lăn và nảy.
- Gõ phím: gợn nhỏ. Không ai đụng ~10 s: orb ngủ, chạm lại thì giật mình tỉnh.

## Đổi look
- Trong bảng cài đặt: **Chất liệu** (Mochi / Glass mờ), **Bảng màu** (Gốc, Matcha, Sakura, Yuzu, Khoai môn, Soda), nhóm **Màu · vỏ & nhân** và các nhóm chi tiết.
- Look tự lưu trong trình duyệt. Muốn cố định cho mọi người: bấm **Sao chép JSON**, dán vào `const LOOK={...}` trong `index.html`.

## Chạy local
Mở thẳng `index.html`, hoặc chạy một server tĩnh:

```
npx serve .
```

## Đưa lên web
GitHub Pages: Settings → Pages → Source: `main` / root. Landing sẽ ở `https://minguyenn.github.io/jelly-orb/`.

## Việc nên làm trước khi lên production
- Ẩn bảng cài đặt và khóa look trong `LOOK`.
- Tự host Three.js thay vì CDN.
- Thêm nghiêng máy (gyro) trên điện thoại; iOS cần xin quyền bằng một lần chạm.
