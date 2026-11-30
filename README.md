# FAnRoC Robotics 2026-2027

Không gian Bảng Robotics — FAnRoC Robotics 2026-2027.

Đơn vị tổ chức: Trường TH, THCS & THPT FPT Hậu Giang.
Đối tượng: học sinh THCS (lớp 6–9). Nội dung chơi của bảng Nội bộ và bảng Mở rộng là như nhau.

## Nội dung đã làm

- **Hero**: tên trường + tiêu đề "FAnRoC Robotics 2026-2027" + tagline
  "4 đội hợp tác · Chữa cháy rừng · Gieo mầm xanh · Không đối kháng",
  rải xen kẽ hệ 3 màu FPT (xanh dương #0066B3, cam #F26522, xanh lá #16A34A).
- **Mô hình 3D sân đấu nổi bật đầu trang** (tự xoay, đổi góc nhìn): sân 2.400 × 2.400 mm,
  04 Ngọn Núi Xanh, Hộp Phân Phối, 02 thanh xà Leo Thang.
- **Con robot — 4 cơ cấu làm nên điểm số** (mục chủ lực, ảnh thật, ít chữ):
  **GẮP** (kèm khối "Lấy bóng không chỉ có một cách": kẹp, xúc, hút, lăn cuốn, đẩy/gạt —
  gợi ý tham khảo, đội tự sáng tạo), **NHẢ**, **CẮM CỜ** (40 điểm/lá cờ),
  **LEO THANG** — nhiệm vụ mới năm nay. Bảng hệ số nhân theo luật HO: bắt đầu từ ×1.0,
  cộng dồn 4 robot — Không đạt +0.00, TIẾP XÚC +0.05, KHU VỰC ĐẤT +0.10,
  KHU VỰC NƯỚC +0.20 mỗi robot, tối đa ×1.8; bắt buộc leo từ Khu vực Đất sang
  (bám thẳng Khu vực Nước = +0.00); Điểm trận = làm tròn lên (Tổng điểm × Hệ số).
  Thanh xà cặp theo vách sân, không chiếm không gian sân: 02 thanh dài 1.300 mm,
  cao 650 mm, chéo góc hai bên sân, nối cột cạnh Hộp Phân Phối với cột trên rào sân;
  Khu vực Đất ~430 mm, Khu vực Nước ~870 mm, ô vàng 375 × 375 mm bên dưới.
- **Thông số trình bày dạng dashboard** (thẻ số liệu lớn, bảng ngắn): robot bắt buộc,
  thanh xà, điểm nhiệm vụ, sân đấu, thời gian trận — hạn chế text dài.
- **Mini game 2D chơi thử**: robot là ảnh thật, nền sân là ảnh thật, 10 giây khởi động
  + 3 phút thi đấu, bảng điểm real-time theo thang điểm chính thức (5/10/15/20/40,
  hệ số nhân ×1.0–1.8, −3 điểm/bóng sai vị trí), nút Play/Pause.
- **Máy tính điểm tương tác** theo đúng công thức luật (làm tròn lên).
- **Lắp ráp robot từ bộ kit ThingBot**: mô hình tách rời tương tác 9 chi tiết chính thức
  bằng ảnh thật (khung xe, bánh xe, động cơ DC TT ≤4, servo ≤5, mạch ThingBot ×1,
  pin 18650 ×2, công tắc nguồn bắt buộc, cảm biến, tay cầm PS2 ×1).
  (Hướng dẫn lắp từng bước 1–8 đã bỏ vì chưa hiệu quả.)
- **Thiết bị bắt buộc + 9 slide** "Bộ thiết bị kỹ thuật bắt buộc Robotics FAnRoC"
  và link mua kit ThingBot (thingedges.com, 2.999.000 ₫).
- **Sổ tay Engineering Notebook** (nhật ký kỹ thuật) + hướng dẫn lắp kit.
- **Tải mô phỏng Robotics**: ThingBot FanRoc Game v0.1.0 (Mac .dmg, Windows .msi/.exe)
  từ release chính thức ThingEdu/thingbot-sim.
- **Luật đấu & tài liệu**: link luật chính thức của HO (Bảng Robotics, Bảng Drone Soccer).

Nguồn nội dung: 2 văn bản kế hoạch Mở rộng + Luật thi đấu Bảng Robotics của HO
+ site nội bộ FAnRoC2627. Ảnh: ảnh thật từ bản nội bộ và ảnh mùa 1 trên Drive.

## Cấu trúc repo

- `index.html` — toàn bộ không gian (1 file tự chứa, ảnh nhúng base64).
- `vercel.json` — cấu hình deploy tĩnh.
- `README.md` — file này.

## Triển khai

Import repo này lên Vercel (Framework Preset: Other, không cần build) là có link công khai.

## ⚠️ QUY ĐỊNH BẮT BUỘC CỦA NHÓM PHÁT TRIỂN REPO NÀY

1. **Mọi người trong nhóm phát triển repo này phải ĐỌC file README này trước khi làm việc.**
2. **Mỗi khi có commit mới, người commit phải CẬP NHẬT README này** cho khớp với
   nội dung thực tế vừa thay đổi (thêm/bớt/sửa mục nào thì ghi rõ vào phần
   "Nội dung đã làm" ở trên). Không để README cũ hơn code.
3. Nội dung thi đấu (luật, điểm số, thiết bị bắt buộc) chỉ lấy từ văn bản chính thức
   của HO — không tự bịa số liệu. Mọi thay đổi luật phải đối chiếu lại văn bản luật.

---

Designed by QuanLHK (with AI)
