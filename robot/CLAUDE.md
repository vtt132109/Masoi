# Robot nhận diện người thân + SLAM

Dự án **để học**, độc lập với game Ma Sói ở phần còn lại của repo.
Mục tiêu: robot chạy lòng vòng, nhận ra 4–5 người thân, báo "người lạ" với người khác, và tự biết vị trí bằng camera + IMU.

Ký hiệu: **[Chốt]** = người dùng đã quyết định · **[Đề xuất]** = chưa được xác nhận, sửa được.

## Cách làm việc

- Trả lời bằng tiếng Việt, dễ hiểu. Không hiểu gì thì hỏi, không tự đoán.
- [Chốt] Thứ tự: **Python → SystemC → C → KV260** (KV260 là tương lai). Không nhảy bước.
- [Chốt] Không clone dự án trên mạng về dùng. Tự viết; mã nguồn mở chỉ để so sánh kết quả.
- [Đề xuất] Ngoại lệ: dùng model khuôn mặt đã train sẵn, vì ảnh của 4–5 người không đủ để train.
- "Chạy trước, đọc hiểu sau": code phải chạy được ngay và có chú thích từng bước.
- [Đề xuất] Làm phần khuôn mặt đi hết Python → SystemC → C, rồi lặp lại với SLAM.

## Chia phần cứng / phần mềm

HW = FPGA (khối HLS hoặc DPU). SW = ARM. Đây là **giả thuyết ban đầu [Đề xuất]**, chỉ chốt sau khi đo bằng Python và mô phỏng SystemC.

### Nhận diện khuôn mặt

| Khối                        | Chạy ở   | Lý do                                        |
| --------------------------- | -------- | -------------------------------------------- |
| Đọc camera                  | SW       | Dùng driver Linux                            |
| Đổi cỡ, đổi màu ảnh         | HW (HLS) | Lặp trên từng pixel, dễ song song            |
| Tìm mặt (CNN)               | HW (DPU) | Rất nhiều phép nhân-cộng                     |
| Lọc khung trùng (NMS)       | SW       | Ít dữ liệu, nhiều rẽ nhánh                   |
| Xoay, cắt thẳng mặt         | SW       | Ảnh nhỏ; chỉ chuyển sang HW nếu đo thấy chậm |
| Khuôn mặt → embedding (CNN) | HW (DPU) | Dùng chung DPU với khối tìm mặt              |
| So với người thân, ngưỡng   | SW       | Tối đa 100 vector, tính rất nhanh            |
| Đăng ký người mới           | SW       | Hiếm khi chạy                                |

### SLAM camera + IMU

| Khối                          | Chạy ở         | Lý do                                  |
| ----------------------------- | -------------- | -------------------------------------- |
| Ảnh xám, làm mờ, thu nhỏ tầng | HW (HLS)       | Lặp trên từng pixel                    |
| Tìm góc (FAST), mô tả (ORB)   | HW (HLS)       | Phép tính trên bit, song song tốt      |
| So khớp (khoảng cách Hamming) | HW nếu còn chỗ | Phép tính đều; thiếu tài nguyên thì SW |
| Đọc và tích phân IMU          | SW             | Ít dữ liệu                             |
| Loại điểm sai (RANSAC)        | SW             | Số vòng lặp thay đổi                   |
| Ước lượng vị trí (EKF)        | SW             | Ma trận đổi kích thước, cần chính xác  |
| Bản đồ điểm                   | SW             | Truy cập bộ nhớ không đều              |

### Robot

| Khối                        | Chạy ở              | Lý do                                  |
| --------------------------- | ------------------- | -------------------------------------- |
| Quyết định hướng đi         | SW                  | Logic                                  |
| PWM, encoder, dừng khẩn cấp | Vi điều khiển riêng | Phải dừng được kể cả khi Linux bị treo |

Khối HW đầu tiên nên tự làm: **đổi ảnh xám + làm mờ**, vì nhỏ và dễ so kết quả.

## Ràng buộc

### Cảm biến

- [Chốt] SLAM chỉ dùng camera + IMU, **không LiDAR**.
- [Đề xuất] Cảm biến khoảng cách rẻ tiền chỉ để tránh va chạm, không đưa vào SLAM.
- Camera và IMU phải có dấu thời gian trên **cùng một đồng hồ**, và phải hiệu chuẩn trước khi dùng.
- Lúc chưa có robot: dùng bộ dữ liệu EuRoC (camera 20 Hz, IMU 200 Hz).

### Thời gian [Đề xuất]

| SLAM: ≤ 50 ms mỗi khung (20 Hz) | ms  | Khuôn mặt: ≤ 100 ms mỗi lượt (10 Hz) | ms  |
| ------------------------------- | --- | ------------------------------------ | --- |
| Xử lý ảnh + đặc trưng           | 10  | Đổi cỡ ảnh                           | 5   |
| So khớp                         | 5   | Tìm mặt                              | 30  |
| IMU + RANSAC + EKF              | 20  | NMS + cắt mặt                        | 10  |
| Bản đồ                          | 5   | Embedding, tối đa 5 mặt × 8 ms       | 40  |
| Dự phòng                        | 10  | So sánh + dự phòng                   | 15  |

Hai phần chạy đồng thời trên cùng ARM, nên phải đo cả lúc chạy chung.

### Tài nguyên KV260 (chip K26)

| Tài nguyên | Có       | Trần 75% [Đề xuất] |
| ---------- | -------- | ------------------ |
| LUT        | ~117.000 | ~88.000            |
| DSP        | 1.248    | 936                |
| BRAM       | 144      | 108                |
| UltraRAM   | 64       | 48                 |
| DDR4       | 4 GB     | —                  |

- Số LUT **chưa xác minh**: kiểm tra trong datasheet DS987 trước khi dùng để quyết định.
- DPU và các khối HLS dùng chung bảng này. Thiết kế mẫu KV260 có DPU B3136 đã dùng khoảng 66,5% LUT, 70,5% BRAM, 81% UltraRAM (vượt trần UltraRAM), nên cần **DPU nhỏ hơn B3136**.
- DPU B4096 mẫu trên ZCU102 dùng 257 BRAM, nhiều hơn 144 BRAM của K26.

### Kích thước tối đa (mảng cố định) [Đề xuất]

- Ảnh SLAM 752×480 xám; ảnh khuôn mặt 640×480 màu.
- 500 điểm đặc trưng mỗi khung, mô tả 256 bit.
- 5 mặt mỗi khung; 5 người × 20 ảnh mẫu = 100 embedding.

### Viết code

- **Python:** mỗi khối là một hàm, đầu vào/đầu ra rõ ràng. Khối dự định làm HLS phải tự viết phép tính; hàm OpenCV chỉ để đối chiếu. Lưu dữ liệu mẫu vào/ra của từng khối.
- **SystemC:** chỉ để mô phỏng và chọn cách chia HW/SW. Vitis HLS **không nhận** SystemC. CNN mô phỏng như một khối có độ trễ, không viết lại cả mạng.
- **C cho ARM:** C thường, được dùng số thực.
- **C cho FPGA:** file `.cpp` viết theo lối C, dùng fixed-point `ap_fixed`. Không `malloc`, không đệ quy, không STL; vòng lặp phải có giới hạn.

### Chất lượng [Đề xuất]

- Gọi đúng tên người thân ≥ 95%; nhầm người lạ thành người thân ≤ 2%.
- Nhận mặt ở 0,5–2 m, đủ sáng. Không chắc thì báo "người lạ".
- Ngưỡng giống nhau phải chỉnh bằng ảnh thật (0,363 của OpenCV SFace chỉ là điểm bắt đầu).
- Ảnh dùng để kiểm tra không được trùng ảnh đăng ký, và phải có cả người lạ.

### Riêng tư

- Repo này **công khai**. Không commit ảnh khuôn mặt, embedding hay tên thật của người thân; thêm thư mục dữ liệu vào `.gitignore` **trước khi** lưu ảnh đầu tiên.
- Xin phép từng người trước khi chụp. Dữ liệu chỉ nằm trên máy, không gửi lên dịch vụ ngoài.

## Điều kiện qua bước

1. **Python → SystemC:** đạt mục Chất lượng, có dữ liệu mẫu và thời gian chạy của từng khối.
2. **SystemC → C:** kết quả khớp Python; thời gian và tài nguyên ước lượng nằm trong ràng buộc; chốt lại bảng HW/SW.
3. **C → KV260:** sai lệch so với Python ≤ 1% [Đề xuất]; khối HLS tổng hợp được và không vượt trần.

Nếu không đạt, thử theo thứ tự: giảm kích thước ảnh → giảm số điểm đặc trưng → DPU nhỏ hơn → chuyển khối về SW.

## Chưa chốt

- Hệ điều hành laptop, có webcam không.
- Code để trong repo này hay repo mới.
- Loại camera, IMU, khung robot, vi điều khiển.
- "Fessi file" trong ghi chép gốc: tạm hiểu là _feasible_ (tính khả thi).
