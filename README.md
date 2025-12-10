Sudoku Solver: Parallel Dancing Links (DLX)
Mô tả dự án: Giải quyết bài toán Sudoku kích thước lớn (9x9, 16x16, 25x25) bằng cách mô hình hóa thành bài toán Phủ Chính Xác (Exact Cover), sử dụng thuật toán Dancing Links và kỹ thuật Tính toán song song (Parallel Computing) để tối ưu hiệu năng.
1. Đặt vấn đề: Từ "Trò chơi" sang "Toán học"
Câu hỏi thường gặp: "Tại sao không dùng máy tính điền số ngẫu nhiên vào ô trống cho đến khi đúng?"
Trả lời: Cách làm đó có độ phức tạp giai thừa (
O
(
n
!
)
O(n!)
), sẽ tốn hàng thế kỷ với các bảng Sudoku lớn. Chúng ta cần một tiếp cận khoa học hơn: Biến Sudoku thành bài toán Phủ Chính Xác (Exact Cover).
Mô hình hóa bài toán
Máy tính không hiểu khái niệm "trò chơi". Nó cần một ma trận nhị phân (chỉ gồm số 0 và 1). Chúng ta xây dựng một ma trận khổng lồ dựa trên Quy tắc vàng: "Mỗi luật chỉ được thỏa mãn đúng 1 lần".
Cột (Columns): Đại diện cho các LUẬT (Ràng buộc).
Luật Ô: Ô 
(
r
,
c
)
(r,c)
 phải có số.
Luật Hàng/Cột/Hộp: Mỗi số phải xuất hiện đúng 1 lần.
Hàng (Rows): Đại diện cho các NƯỚC ĐI (Lựa chọn).
Ví dụ: "Đặt số 7 vào hàng 0, cột 1".
2. Chuẩn bị dữ liệu (Pre-processing)
Trước khi thuật toán chạy, hệ thống thực hiện 2 bước xử lý trên dữ liệu đầu vào.
Input ví dụ:
code
Text
3 0 4 0 6 9 0 5 0
...
Bước 2.1: Chốt các số đã có (Givens)
Máy đọc ô (0,0) thấy số 3. Đây là bất di bất dịch.
Máy tính sẽ "gạch tên" (loại bỏ) tất cả các cột luật liên quan đến số 3 tại Hàng 0, Cột 0, và Hộp 0 ra khỏi ma trận.
Bước 2.2: Liệt kê khả năng (Generate Options) - Ví dụ thực tế
Đây là bước tạo ra các hàng cho ma trận Exact Cover.
Ví dụ 1: Xét ô trống (0,1)
Nhìn Hàng 0: Đang có {3, 4, 6, 9, 5} 
→
→
 Thiếu {1, 2, 7, 8}.
Nhìn Cột 1: Đang có {2, 1, 4} 
→
→
 Cấm điền {1, 2, 4}.
Nhìn Hộp 0: Đang có {3, 4, 9, 2} 
→
→
 Cấm điền {2, 3, 4, 9}.
Phép giao: Hàng cho phép {1, 2, 7, 8} trừ đi các số cấm 
→
→
 Chỉ còn 7 và 8.
⇒
⇒
 Hành động: Tạo 2 Hàng trong ma trận bài toán (Phương án điền 7 và Phương án điền 8).
Ví dụ 2: Xét ô trống (0,3)
Phân tích: Dựa trên các số đã có của Hàng 0 và Cột 3 (đã có 2, 7, 8), chỉ còn duy nhất số 1 là hợp lệ.
⇒
⇒
 Hành động: Tạo duy nhất 1 Hàng trong ma trận (Phương án điền 1).
3. Thuật toán Dancing Links (DLX)
Dancing Links là kỹ thuật cài đặt Algorithm X sử dụng danh sách liên kết. Nó hoạt động như một quá trình "Thử và Sai" siêu tốc.
Nguyên lý hoạt động
Heuristic (Chiến thuật): Luôn chọn cột ràng buộc có ít lựa chọn nhất để xử lý trước.
Ví dụ: Giữa ô (0,1) (2 lựa chọn) và ô (0,3) (1 lựa chọn), máy sẽ điền ô (0,3) trước để giảm độ phức tạp.
Cover (Cắt dây): Khi chọn một phương án (ví dụ điền số 1), máy "cắt" các liên kết để loại bỏ tất cả các phương án mâu thuẫn khác khỏi ma trận.
Backtrack (Nối dây): Nếu đi đến ngõ cụt (Conflict), máy thực hiện Uncover - khôi phục lại toàn bộ trạng thái cũ như chưa hề có cuộc chia ly, và thử phương án khác.
4. Chiến lược Song song hóa (Parallelization)
Với các bài toán lớn (
25
×
25
25×25
), cây tìm kiếm rất sâu. Chúng ta sử dụng mô hình Chia để trị (Divide and Conquer).
Ý tưởng cốt lõi: Mê cung và Phân thân
Thay vì một người đi dò đường trong mê cung (Tuần tự), chúng ta phân thân ra nhiều người tại các ngã rẽ để đi cùng lúc.
Quy trình kỹ thuật (Technical Workflow)
Tìm điểm phân nhánh (Split Point):
Luồng chính (Master Thread) tìm thấy ô (0,1) là "ngã ba đường" với 2 lựa chọn: 7 hoặc 8.
Nhân bản thế giới (Deep Copy):
Vấn đề: DLX sử dụng con trỏ chằng chịt. Nếu dùng chung bộ nhớ, các luồng sẽ dẫm chân nhau (Race Condition).
Giải pháp: Cấp cho Luồng 1 và Luồng 2 mỗi người một bản sao riêng biệt của bảng Sudoku và cấu trúc DLX.
Thực thi song song (Parallel Execution):
Luồng 1: Ép điền số 7, sau đó tự chạy DLX tiếp.
Luồng 2: Ép điền số 8, sau đó tự chạy DLX tiếp.
Hai luồng chạy đua trên CPU.
Dừng sớm (Early Termination):
Sử dụng biến cờ foundSolution.
Nếu Luồng 2 tìm ra nghiệm (điền kín bảng), nó bật cờ foundSolution = true.
Luồng 1 thấy cờ bật sẽ lập tức tự hủy để tiết kiệm tài nguyên.
5. Đánh giá hiệu năng & Kết luận
Tại sao Sudoku 9x9 chạy Song song lại CHẬM HƠN?
Lý do: Chi phí khởi tạo luồng và Copy dữ liệu (Overhead) lớn hơn thời gian giải bài toán.
Ví dụ: Giống như nhờ 10 người khiêng 1 cái ghế nhựa. Thời gian gọi người và phân công lâu hơn là tự cầm ghế đi.
Khi nào Song song tỏa sáng?
Với Sudoku 16x16 hoặc 25x25, khối lượng tính toán cực lớn ("cái ghế nặng 1 tấn"). Lúc này, việc chia việc cho nhiều luồng giúp giảm thời gian đáng kể (10-20% hoặc hơn).
Tổng kết (Takeaway Message)
Quy trình giải quyết bài toán gồm 4 bước:
Đọc đề: Loại bỏ ràng buộc từ các số đã cho (Givens).
Lập ma trận: Biến đổi các lựa chọn khả thi thành hàng của ma trận Exact Cover.
Chiến thuật: Luôn điền ô có ít lựa chọn nhất trước (Heuristic).
Song song hóa: Nhân bản dữ liệu và chia nhánh tìm kiếm để tận dụng sức mạnh đa nhân của CPU.
