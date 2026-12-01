# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ảnh chụp lúc chập tối, mặt đường có phản chiếu ánh đèn nhưng không thấy hạt mưa rơi hay sương mù rõ (chưa đạt mức mưa 42 / sương 12 của S-01). Xe buýt Mitsubishi Fuso Rosa đỗ chắn ngang giữa đường, phần bánh sau hơi hẫng trên mặt đường do đổ bóng chưa thật; người đi bộ (nữ mặc đồ nâu) đi ngay phía trước thân xe buýt thay vì ló ra từ sau xe. Không thấy xe khác dù có 14 object bị che khuất (`null`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và bounding box bám sát, đúng lớp. Không có nhãn rác hay vật thể nhìn thấy bị thiếu nhãn.
- Cần cải thiện kịch bản: Đặt người đi bộ ở vị trí khuất một phần phía sau đầu/đuôi xe buýt rồi tiến ra; bật hiệu ứng hạt mưa và thêm ít nhất 1–2 xe khác trong khung hình thay vì để tất cả bị che sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ảnh tối trên đoạn đường sát tường chắn bên phải và vỉa hè bên trái. Lỗi vật lý nặng: thân xe buýt đâm xuyên qua thân cây trên vỉa hè trái, bánh sau nằm hẳn trên vỉa hè. Người đi bộ vẫn là cùng một nhân vật mặc đồ nâu đứng sát đầu xe buýt (`vis=1.00`), không thấy mưa rơi và không có xe con nào hiển thị (39 object `null`).
- Nhận xét nhãn: Mask `bus #1` (`vis=0.94`) tách được phần tán lá che phía trước, nhưng box vẫn bao hết phần đuôi xe phía sau thân cây. `person #3` (`vis=1.00`) box sát, chuẩn.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision check) khi spawn xe buýt để không đè lên vỉa hè và xuyên qua cây; đa dạng hóa trang phục/giới tính người đi bộ và đặt xe khác ở làn đối diện.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng lúc chập tối, mặt đường ướt phản chiếu đèn đường nhưng không thấy vệt mưa rơi. Xe buýt nằm ngang qua vạch kẻ đường giữa giao lộ, cùng nhân vật đi bộ mặc đồ nâu đi ngay trước thân xe (`vis=1.00`). Mật độ giao thông rất thưa, không có xe con nào trong khung hình (chỉ có 5 object `null`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box chính xác, sát viền. Không phát hiện thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy tự do quanh giao lộ (đúng mức tối đa 40 xe của S-01) và cho người đi bộ xuất hiện ở rìa xe buýt với mức độ che khuất thay đổi.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường cong có tường chắn và vỉa hè bên trái, ánh sáng chập tối, mặt đường ướt nhưng không thấy hạt mưa. Xe buýt đậu ngang đường, đuôi xe lấn lên vỉa hè trái; cây bên trái che nhẹ phần góc trên đuôi xe. Có thêm một xe con màu đỏ (`car #16`) chạy ở nhánh đường bên phải, đúng hơn với S-01. Người đi bộ vẫn là cùng một mẫu nhân vật đi phía trước xe buýt.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều bám sát đối tượng, không bị nhiễu. Tuy nhiên `person #3` vẫn chưa bị xe buýt che khuất chút nào.
- Cần cải thiện kịch bản: Di chuyển xe buýt vào đúng lòng đường (không leo vỉa hè) và bố trí người đi bộ bước ra từ sau xe buýt hoặc từ phía sau gốc cây để tạo ca che khuất thật sự.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố tối, bên phải là vỉa hè lát gạch có chậu hoa. Đầu xe buýt và bánh trước bên phải đè lên mép vỉa hè phải. Mặt đường bóng ướt nhưng thiếu hạt mưa và sương mù. Người đi bộ mặc đồ nâu đi ngang trước mặt xe buýt. Dưới gầm xe buýt có một chiếc xe con bị che gần như hoàn toàn, chỉ ló một vệt rất mảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box chuẩn. Tuy nhiên `car #4` chỉ có kích thước `77×5` px với `vis=0.01` (chỉ là một vệt gầm xe dưới bụng xe buýt) — đây là nhãn quá mảnh, nên lọc bỏ theo ngưỡng visibility/chiều cao tối thiểu khi huấn luyện.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn `visibility < 0.05` hoặc chiều cao `< 10` px; đặt xe buýt đúng làn đường để không leo lề chạm chậu hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã ba/ngã tư khu nhà ở, ánh sáng tối, mặt đường ướt nhưng không có hạt mưa. Xe buýt nằm ngang đường, đầu xe sát mép vỉa hè và hàng rào bên phải. Không có xe con hay người đi bộ nào khác ngoài `person #3` đi ngay trước cửa xe buýt (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và bounding box sát đối tượng, không sót nhãn nào nhìn thấy được.
- Cần cải thiện kịch bản: Bổ sung thêm xe con ở làn đối diện hoặc phía sau xe buýt và thay đổi tư thế/vị trí người đi bộ để tránh lặp lại đúng một góc nhìn.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường phố buổi tối có dải phân cách bên trái, mặt đường ướt nhưng chưa thấy rõ mưa rơi. Xe buýt đỗ chắn ngang, bánh sau nằm trên vỉa hè/dải phân cách trái. Bên trái có một xe con màu xanh đậm (`car #12`) đang chạy tới, phía dưới gầm xe buýt có thêm một xe khác bị che gần hết. Người đi bộ mặc đồ nâu vẫn đi ngay trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) được gán sát và đúng. Riêng `car #7` (`82×18` px, `vis=0.18`) chỉ lộ phần cản/gầm dưới bụng xe buýt, nên cân nhắc lọc hoặc đánh dấu `occluded` nghiêm ngặt vì quá khó nhận diện từ RGB.
- Cần cải thiện kịch bản: Đặt xe buýt gọn trong làn đường; điều chỉnh vị trí `car #7` lệch ra ngoài hơn để lộ tối thiểu 30–40% thân xe nếu muốn giữ làm mẫu che khuất.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong đường hầm có tường gạch trắng bên phải, cột bê tông lớn bên trái và đèn trần sáng gắt — sai lệch hoàn toàn với kịch bản ngoài trời chập tối có mưa 42 / mây 66 / sương 12 của S-01. Mặt đường phản chiếu ánh đèn hầm, không có mưa. Xe buýt nằm ngang chiếm trọn lòng đường hầm, sát cột trụ và tường.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát viền. Nhãn `car #2` (`38×9` px, `vis=0.03`) chỉ là một vệt nhỏ 9 px dưới gầm đuôi xe buýt, hầu như không thấy được bằng mắt thường, cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong đường hầm khi chạy kịch bản mưa/chập tối; lọc các object có `visibility < 0.1` trong pipeline sinh nhãn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố buổi tối cạnh tòa nhà trắng có cục nóng điều hòa, mặt đường hơi ướt nhưng không thấy hạt mưa. Xe buýt đỗ ngang, bánh trước bên phải leo hẳn lên vỉa hè. Không có xe cộ lưu thông xung quanh, chỉ có `person #3` đi ngang trước đầu xe buýt (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Chỉnh lại khoảng cách và góc xe buýt so với lòng đường để bánh trước không leo vỉa hè; thêm người đi bộ trên vỉa hè hoặc phía sau xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư tối, mặt đường hơi bóng nhưng không thấy mưa hay sương mù rõ. Xe buýt chắn ngang góc cua, bánh trước phải chạm hẳn lên mép cỏ/vỉa hè bên phải. Người đi bộ mặc đồ nâu đi ngang trước thân xe (`vis=1.00`), không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát đối tượng, không có nhãn lỗi.
- Cần cải thiện kịch bản: Tránh spawn kịch bản xe buýt chắn ngang ngay tại đoạn đường cong hẹp; bổ sung thêm xe chạy tự do và bật hiệu ứng hạt mưa rõ hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường nhiều làn tối, bên phải có tường gạch và hàng cây, mặt đường có độ bóng ướt nhưng không có hạt mưa rơi. Xe buýt nằm ngang đường, đầu xe sát mép vỉa hè phải; `person #3` đi trước xe buýt (`vis=1.00`). Chỉ có 1 object `null`, chứng tỏ mật độ xe xung quanh cực thấp (không đạt tối đa 40 xe / 20 người của S-01).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box rất sát, không bỏ sót vật thể nào.
- Cần cải thiện kịch bản: Tăng số lượng xe và người đi bộ ngẫu nhiên trên bản đồ; đặt người đi bộ chính ở phía khuất sau xe buýt rồi mới bước ra.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu phố có tòa nhà cao tầng bên phải, ánh sáng tối, mặt đường phẳng hơi ướt nhưng thiếu hạt mưa và sương mù. Xe buýt đỗ ngang giữa đường, `person #3` đi sát phía bánh sau của xe buýt (`vis=1.00`). Có tới 34 object `null` nhưng không có xe nào lọt vào vùng nhìn thấy.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) được gán chuẩn, box sát. Không có vật thể nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Giảm số xe bị spawn trùng sau thân xe buýt bằng cách phân bố xe ở các làn bên cạnh hoặc phía trước tầm nhìn camera; thêm đa dạng nhân vật đi bộ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đoạn đường sát bức tường chắn cao bên phải, lỗi bố cục nghiêm trọng: đầu xe buýt húc sát vào bức tường với đèn pha chiếu thẳng lên tường, đuôi xe lấn lên vỉa hè trái. Người đi bộ mặc đồ nâu đi phía trước xe buýt, ngoài ra phía sau đuôi xe bên trái có một xe con ló ra một phần.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #17` (`23×29` px, `vis=0.27`) ở rìa trái hơi mờ nhưng vẫn nhận ra đầu xe; ngược lại `car #2` (`80×6` px, `vis=0.03`) chỉ là vệt mảnh dưới gầm xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt vuông góc sát tường chắn; bổ sung kiểm tra khoảng trống phía trước đầu xe buýt tối thiểu 2–3 m và lọc nhãn có `visibility < 0.1`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Vẫn ở khu vực tường chắn bên phải (cảnh lặp lại gần giống ảnh 02, 04, 13), xe buýt nằm ngang đường với đuôi xe chạm vỉa hè trái. Bên phải có một xe thể thao màu đỏ (`car #14`) chạy qua, gần với yêu cầu có xe khác của S-01. Tuy nhiên trời vẫn thiếu hạt mưa rơi và người đi bộ vẫn lặp lại đúng một nhân vật.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`) đều có mask và box bám sát, sạch sẽ.
- Cần cải thiện kịch bản: Giảm tần suất spawn tại đoạn đường tường chắn Town03 để tránh lặp cảnh; cho người đi bộ xuất hiện ở phía đầu xe buýt đang bị khuất tầm nhìn hơn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường chắn bên phải; bánh sau xe buýt bị lún nhẹ vào mép vỉa hè trái, đầu xe hướng sát vào tường chắn. `person #3` đi gần đầu xe buýt (`vis=1.00`). Có tới 41 object `null` nhưng không một xe con nào hiện diện trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Chỉnh độ cao/vị trí spawn xe buýt để bánh xe không lún vào vỉa hè; phân tán vị trí spawn sang các tuyến phố khác trong Town03.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư buổi tối, mặt đường hơi ướt nhưng không thấy mưa. Xe buýt nằm ngang đường, bánh trước chạm mép vỉa hè phải. Điểm tích cực: có thêm một người đi bộ thứ hai (`person #7`, nữ mặc áo xanh) đứng trên vỉa hè bên phải gần ghế đá, tạo bối cảnh tự nhiên hơn. Tuy nhiên `person #3` vẫn đi phía trước xe buýt nên không bị che khuất.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều có mask và bounding box bám sát, đúng lớp.
- Cần cải thiện kịch bản: Tăng các frame có nhiều người đi bộ với trang phục đa dạng như ảnh này, nhưng cần cho người đi bộ chính bước ra từ sau xe buýt và bổ sung xe cộ lưu thông.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường lớn nhiều làn, phía xa bên trái có cầu vượt, bên phải có tường gạch. Ánh sáng tối, mặt đường ướt loang lổ nhưng không thấy hạt mưa rơi. Xe buýt đỗ ngang giữa đường, `person #3` đi gần bánh sau (`vis=1.00`), không có xe cộ nào khác trong cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát, không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Bổ sung thêm xe chạy tự do ở làn bên cạnh và phía xa để khung cảnh đỡ trống trải; bật hiệu ứng mưa rơi thực tế hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn phố nhỏ có hàng rào trắng bên phải và vỉa hè rộng bên trái. Xe buýt chiếm hết lòng đường, phần đuôi chờm hẳn lên vỉa hè trái. `person #3` đi ngang trước thân xe (`vis=1.00`), không thấy mưa rơi và không có xe khác xuất hiện (dù có 26 object `null`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) được gán nhãn chuẩn xác, sát đường viền.
- Cần cải thiện kịch bản: Không đặt xe buýt ngang ở đường hai làn hẹp khiến đuôi xe đè lên vỉa hè; điều chỉnh góc đặt xe buýt hơi chéo hoặc đỗ sát lề phải tự nhiên hơn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông và các tòa nhà gạch hai bên, mặt đường phản chiếu ánh đèn nhưng thiếu vệt mưa rơi. Xe buýt nằm ngang qua giao lộ, `person #3` đi ở chính giữa phía trước xe buýt (`vis=1.00`). Không có xe nào khác trong tầm nhìn.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và bounding box bám sát, không có lỗi nhãn.
- Cần cải thiện kịch bản: Cho thêm xe dừng đèn đỏ ở các hướng giao lộ và bố trí người đi bộ băng qua tại vạch sang đường hoặc ló ra từ phía sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu vượt bằng thép/bê tông. Đầu xe buýt đỗ sát/chạm vào cột trụ cầu lớn bên phải, ánh sáng tối nhưng không thấy mưa (do dưới gầm cầu và do hiệu ứng mưa yếu). `person #3` đi gần đầu xe buýt (`vis=1.00`), không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask sát; phần mép gương/đầu xe hơi sát cột trụ nhưng tách mask vẫn đúng.
- Cần cải thiện kịch bản: Kiểm tra vật cản (trụ cầu) trước khi đặt xe buýt; nếu giữ bối cảnh gầm cầu thì nên cho thấy rõ mưa rơi ở phần ngoài gầm cầu và thêm xe lưu thông.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư dưới cầu vượt, ánh sáng tối, mặt đường ướt nhưng không thấy hạt mưa. Xe buýt chắn ngang giao lộ, phía sau đuôi xe bên trái có một xe con xanh đậm (`car #4`) bị che một nửa, khá sát ý đồ S-01. Người đi bộ mặc đồ nâu vẫn đi ở phía trước xe buýt (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) đều được gán sát, đúng. Tuy nhiên có nhãn rác `car #2` kích thước chỉ `6×2` px (`vis=0.00`) ở gần bánh sau xe buýt — cần lọc bỏ triệt để.
- Cần cải thiện kịch bản: Lọc mọi object có `visibility == 0` hoặc diện tích `< 20×20` px; cho `person #3` xuất hiện ở đầu xe đối diện với `car #4` để tăng độ khó tình huống.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Ảnh chụp trong đường hầm (lặp lại lỗi bối cảnh như ảnh 08), đèn trần sáng trắng và không có mưa hay sương mù ngoài trời. Cột trụ hầm lớn bên trái che khuất một phần đuôi xe buýt, bánh sau sát vạch vàng. `person #3` đi trước thân xe (`vis=1.00`), không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.86`) được cắt mask đúng theo đường viền cột trụ hầm, box bao phần nhìn thấy. `person #3` (`vis=1.00`) chuẩn.
- Cần cải thiện kịch bản: Loại bỏ các vị trí trong đường hầm khỏi danh sách điểm spawn cho kịch bản trời mưa ngoài trời S-01.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt có hàng rào cây xanh và ghế đá bên trái. Xe buýt chắn ngang đường, bánh trước phải leo lên vỉa hè phải. Ánh sáng tối, không thấy hạt mưa rơi. Chỉ có `person #3` đi trước xe buýt (`vis=1.00`), không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box bám sát, không có sai sót nhãn.
- Cần cải thiện kịch bản: Đưa xe buýt về đúng phần đường xe chạy; thêm người đi bộ khác hoặc xe con ở phía trước/sau xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nghiêm trọng trong đường hầm: xe buýt đâm xuyên hẳn qua một cột trụ bê tông khổng lồ ở giữa hầm, chia thân xe làm hai nửa! Người đi bộ `person #3` đứng sát cột trụ trong vùng bóng tối rất khó nhìn trên ảnh RGB. Bối cảnh trong hầm cũng sai với kịch bản đêm mưa ngoài trời.
- Nhận xét nhãn: Dù `bus #1` (`vis=0.66`) được tách mask theo 2 phần ló ra hai bên cột, bounding box lớn vẫn trùm qua cả cột trụ. `person #3` (`vis=1.00`) vẫn bám sát người nhưng ảnh gốc bị lỗi vật lý xuyên tường nên không dùng huấn luyện được.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm với tĩnh vật (static meshes/pillars) trước khi spawn xe buýt và loại hoàn toàn đường hầm khỏi kịch bản S-01.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch kẻ sang đường cho người đi bộ — bối cảnh hợp lý nhất với kịch bản băng qua đường. Trời tối, mặt đường ướt nhưng vẫn chưa thấy hạt mưa. Có một xe con đỏ (`car #6`) bị đầu xe buýt che một nửa ở phía sau. Tuy nhiên `person #3` vẫn đi phía trước xe buýt thay vì bị xe buýt che khuất.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`) đều bám sát và đúng lớp. Có một nhãn rác `car #2` kích thước `3×3` px (`vis=0.00`) ngay cạnh bánh sau xe buýt, cần xóa bỏ.
- Cần cải thiện kịch bản: Tăng tỷ lệ spawn tại các vạch sang đường như ảnh này; đặt người đi bộ khuất sau đầu/đuôi xe buýt và lọc bỏ box `< 20×20` px hoặc `vis < 0.05`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường dưới cầu vượt, bánh trước xe buýt chạm mép vỉa hè phải. Mặt đường hơi ướt, không thấy mưa rơi. `person #3` đi ngang trước xe buýt (`vis=1.00`). Phía xa tít bên trái dưới gầm cầu có một chấm sáng nhỏ của xe con `car #4`.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. Riêng `car #4` ở quá xa nên box chỉ có `9×4` px (dù `vis=1.00` do không bị che), quá nhỏ để nhận diện, nên lọc bỏ theo ngưỡng kích thước tối thiểu.
- Cần cải thiện kịch bản: Áp dụng bộ lọc kích thước tối thiểu (`width >= 20` hoặc `height >= 20` px) cho nhãn sinh tự động; thêm xe ở khoảng cách trung bình 15–30 m.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Khu vực cửa hầm/tường chắn cực tối, mảng tường lớn bên trái che khuất phần đuôi xe buýt. `person #3` đứng sát mảng tường tối nên độ tương phản rất thấp, khó phân biệt bằng mắt thường. Không thấy mưa, không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`) có mask và box bám sát, đúng. Tuy nhiên chất lượng ánh sáng quá tối ở góc trái.
- Cần cải thiện kịch bản: Tránh đặt nhân vật sát mảng tường tối không có đèn đường; bổ sung ánh sáng đèn xe/đèn đường hợp lý và tránh vị trí cửa hầm hẹp.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư đô thị buổi tối có nhà cao tầng, mặt đường ướt nhưng không thấy hạt mưa. Ngoài `person #3` đi gần đầu xe buýt (`vis=1.00`), trên vỉa hè bên phải có thêm `person #29` (nam mặc áo sơ mi kẻ, quay lưng) giúp cảnh đa dạng hơn. Không có xe con nào xuất hiện dù có 35 object `null`.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều chính xác, sát viền, không sót vật thể.
- Cần cải thiện kịch bản: Giữ mật độ người đi bộ đa dạng như ảnh này, đồng thời thêm xe cộ chạy quanh ngã tư và tạo tình huống người băng qua bị xe buýt che một phần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và cây xanh, trời tối, mặt đường hơi ướt nhưng thiếu hạt mưa. Xe buýt nằm ngang đường, bánh trước leo nhẹ lên vỉa hè sát cột đèn giao thông. `person #3` đi phía trước xe buýt (`vis=1.00`), không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box bám sát, không có lỗi nhãn.
- Cần cải thiện kịch bản: Đưa xe buýt lùi vào lòng đường tránh sát cột đèn; tăng mật độ xe giao thông tại giao lộ.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đúng đoạn đường tường chắn cao bên phải như các ảnh 02, 13, 14, 15. Đầu xe buýt húc sát vào bức tường, đèn pha rọi thẳng lên tường. Người đi bộ `person #3` vẫn đi phía trước xe buýt (`vis=1.00`). Dưới gầm đuôi xe buýt có một phần xe con lộ ra rất hẹp.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chuẩn. Nhãn `car #2` (`81×11` px, `vis=0.09`) chỉ thấy dải gầm xe mỏng dưới đuôi xe buýt, nên lọc bỏ vì không đủ thông tin nhận diện.
- Cần cải thiện kịch bản: Loại bỏ các vị trí spawn đâm đầu vào tường chắn; thêm bộ lọc hậu kỳ loại bỏ nhãn bị che khuất nặng (`vis < 0.15` và chiều cao `< 15` px).

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Vị trí và vật lý xe buýt bất hợp lý:** Ở rất nhiều ảnh, xe buýt đỗ chắn ngang đường một cách cứng nhắc, bánh xe leo lên vỉa hè (`097fbf54`, `1ec8b76a`, `2b359456`, `3c3a5540`, `4cdef839`, `506e3c94`, `72f550e0`, `96ed17c4`, `b5167bd2`, `e2d4c819`), húc sát đầu vào tường chắn (`659549ba`, `72f550e0`, `f49a4e3a`), hoặc xuyên hẳn qua cây và cột trụ hầm (`097fbf54`, `ba18d40f`).
  2. **Sai lệch kịch bản người đi bộ và thời tiết:** Tất cả 30/30 ảnh đều dùng đúng một mẫu nhân vật mặc đồ nâu (`person #3`) đi hoàn toàn lộ thiên phía trước xe buýt (`visibility = 1.00`), chưa hề có ca người đi bộ bị xe buýt che khuất một phần rồi ló ra như mục tiêu kịch bản S-01. Đồng thời, dù thông số mưa là 42 và sương 12, ảnh chỉ có mặt đường hơi bóng chứ không thấy hạt mưa rơi hay sương mù rõ rệt; một số ảnh lại chụp trong đường hầm (`40394169`, `aa16401a`, `ba18d40f`) hoàn toàn sai bối cảnh.
  3. **Nhiễu nhãn và mật độ giao thông thấp:** Nhiều ảnh hầu như trống trơn dù `objects.json` ghi nhận hàng chục xe `null` bị che hoàn toàn sau xe buýt (chỉ có 6/30 ảnh thực sự thấy xe con). Bên cạnh đó, pipeline tự động giữ lại nhiều nhãn `car` quá nhỏ hoặc bị che gần như tuyệt đối dưới gầm xe buýt (`3×3` px `vis=0.00` ở `cac46a37`, `6×2` px `vis=0.00` ở `a3cc7d29`, `77×5` px `vis=0.01` ở `2b359456`, `38×9` px `vis=0.03` ở `40394169`, `9×4` px ở `d5f2d73a`).
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em, người mặc áo mưa, người đi xe máy) bị xe buýt đang đỗ che khuất một phần (visibility 0.2–0.7) rồi mới bước ra lòng đường.
  - Bối cảnh giao thông Việt Nam thực tế: ngõ hẹp ban ngày có xe đỗ hai bên, đường phố đông đúc giờ tan tầm với xe buýt, ô tô và nhiều người qua lại.
  - Điều kiện thời tiết khắc nghiệt thấy rõ trên ảnh: mưa nặng hạt kèm ánh đèn phản chiếu ban đêm, sương mù dày đặc hoặc ngược sáng chói.
- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa spawn & va chạm:** Chỉ đặt xe buýt song song hoặc hơi chéo ở làn ngoài cùng trên đường thẳng/ngã tư rộng (cấm spawn trong hầm, đường cong hẹp hoặc sát tường chắn), bật kiểm tra collision với cây cối, cột trụ và vỉa hè.
  - **Đa dạng hóa người & xe:** Ngẫu nhiên hóa nhiều model người đi bộ (tuổi, trang phục, hành vi) và cho chuỗi frame liên tiếp khi người bước từ sau đầu/đuôi xe buýt ra (`visibility` tăng dần từ 0.2 lên 1.0); phân bổ thêm xe chạy tự do ở các làn không bị xe buýt chắn hết tầm nhìn.
  - **Hiệu ứng thời tiết & lọc nhãn:** Tăng cường hiệu ứng hạt mưa/nước bắn và sương mù trên camera; tự động lọc bỏ các bounding box có `visibility < 0.15` hoặc kích thước `< 20×20` px để tránh nhãn rác làm nhiễu mô hình.
