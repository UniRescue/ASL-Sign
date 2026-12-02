# ASL AI – Nhận diện chữ cái ngôn ngữ ký hiệu (ASL)

Web chạy hoàn toàn trên trình duyệt, nhận diện bảng chữ cái ASL (A–Z, `space`, `del`) từ camera.

**Link web:** https://<ten-github>.github.io/Web_SignLanguage/  <!-- TODO: thay bằng link GitHub Pages của nhóm -->

## Nội dung trang web
1. **Giới thiệu** – tên AI, làm được gì, dành cho ai
2. **Khung dùng thử** – bật camera, hiện chữ AI đoán và tỉ lệ %
3. **Hướng dẫn dùng** – đưa tay thế nào, đứng cách bao xa, mẹo để AI đoán đúng
4. **AI sai khi nào?** – các trường hợp AI hay nhầm
5. **Thành viên nhóm**

## Công nghệ
- MediaPipe Hands: lấy 21 điểm mốc bàn tay
- TensorFlow.js: mô hình MLP (63 → 128 → 64 → 28) trong `mlp_web_model/`

## Chạy trên máy
Camera cần `https` hoặc `localhost`, nên không mở trực tiếp file bằng đúng đường dẫn `file://`:

```bash
python -m http.server 8000
# mở http://localhost:8000
```

## Thành viên
| Họ tên | MSSV | Vai trò |
|---|---|---|
| ... | ... | ... |

## Ảnh thành viên
Ảnh đại diện nằm trong thư mục `avatars/` (`member1.png` … `member5.png`). Hiện đang là ảnh mẫu,
mỗi bạn thay bằng ảnh của mình, giữ nguyên tên file. Nên dùng ảnh PNG vuông, khoảng 512×512 px.
