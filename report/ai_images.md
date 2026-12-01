# Ảnh sinh bằng AI

- Model / công cụ: `generate_image` (tích hợp trong môi trường Antigravity, xuất ảnh 16:9 `1376×768`).
- Prompt (ghi các prompt đã dùng):
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (`g1_01`–`g1_04`):** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, realistic, 16:9` (biến thể: học sinh mặc đồng phục đeo cặp, bé gái áo thun vàng, xe buýt TP.HCM/Hà Nội đỗ bên đường, buổi sáng nắng và chiều râm).
  - **G2 — Đêm mưa, người băng qua đường (`g2_01`–`g2_04`):** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, realistic, 16:9` (biến thể: người đi bộ cầm ô, mặc áo mưa/đội nón lá qua vạch sang đường ở phố cổ, xe buýt 09 Hà Nội và đèn pha phản chiếu mặt đường ướt).
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (`g3_01`–`g3_04`):** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, realistic, 16:9` (biến thể: ngõ dân cư Hà Nội/TP.HCM có quán tạp hóa, ô tô con/xe tải van đỗ sát lề, nhiều người đi bộ đội nón lá và xe máy).
  - **G4 — Sương mù hoặc ngược sáng (`g4_01`–`g4_04`):**
    - Sương mù (`g4_01`–`g4_03`): `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, realistic, 16:9` (đường ngoại ô, đường đèo, cao tốc sương mù dày với xe khách, SUV/sedan phía trước và người đi bộ ven đường).
    - Ngược sáng (`g4_04`): `dashcam photo, Vietnamese road with strong low afternoon sun glare backlighting, bus and cars ahead, pedestrian on roadside, realistic, 16:9`.
  - **G5 — Giờ tan tầm đông đúc (`g5_01`–`g5_04`):** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, realistic, 16:9` (biến thể: ngã tư đèn đỏ, trạm dừng xe buýt giờ tan tầm chiều tối với xe buýt Hà Nội/Vinabus, ô tô, xe máy và người đi bộ).
- Số ảnh sinh ra: `20` (G1: 4, G2: 4, G3: 4, G4: 4, G5: 4) — Số ảnh giữ lại: `20` (không có ảnh hỏng nặng phải loại; riêng một lần thử nghiệm chạy `stable-diffusion-v1-5` `float16` trên GPU GTX 1650 4 GB cục bộ bị lỗi NaN ra ảnh đen nên đã hủy bỏ và không tính vào tập giữ lại).
- Lỗi thường gặp ở ảnh AI:
  - Chữ trên biển hiệu và biển số xe bị méo hoặc sai chính tả tiếng Việt ở một số chi tiết nhỏ (ví dụ `KARAONG` thay vì `KARAOKE` ở `g2_02`, chữ tuyến xe buýt `259 BẢN THIẾT VÀ NHAN THNG BÒA` ở `g1_04`, `PHỞ` bị biến dạng ở `g5_04`).
  - Lệch địa danh trên xe buýt so với bối cảnh (ví dụ `g1_02` có biển hiệu TP.HCM nhưng xe buýt ghi `29B-516.48` và `BX. MIỀN TÂY`).
  - Một số ảnh tự chèn watermark thời gian/tốc độ/GPS giả ở góc khung hình (`DATE/TIME/SPEED`) hoặc bố cục quá chật ở rìa khung hình, làm tăng nguy cơ cắt xén đối tượng ở mép ảnh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** Bối cảnh Việt Nam rất chân thực (kiến trúc nhà ống, dây điện, biển hiệu tiếng Việt, xe máy, nón lá, xe buýt nội đô Việt Nam); hiệu ứng thời tiết (hạt mưa đêm, phản chiếu đèn trên mặt đường ướt ở G2, sương mù dày và ngược sáng chói ở G4) tự nhiên hơn nhiều so với CARLA; trang phục, lứa tuổi người đi bộ và mật độ giao thông đa dạng hơn hẳn lô CARLA.
  - **Kém:** Không có ground-truth tự động (bounding box, instance/semantic mask, visibility) nên phải gán nhãn thủ công toàn bộ; không kiểm soát được chính xác tham số vật lý/hình học (khoảng cách camera, góc pitch, mức độ che khuất chính xác theo từng frame liên tiếp) và dễ phát sinh chi tiết ảo (text lỗi, biển số trùng lặp).
