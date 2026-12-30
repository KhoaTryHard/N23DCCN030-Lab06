# Bài thực hành 06 – Quorum-Based Key-Value Store

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

Mô phỏng kho khóa–giá trị có N bản sao. Xác định số phiếu đọc NR và ghi NW cần thiết để các thao tác vẫn trả về dữ liệu nhất quán khi có sự cố.

## 3. Cách thực hiện

Kiểm tra NR và NW nằm trong [1, N], sau đó yêu cầu đồng thời `NR + NW > N` và `2 × NW > N`. Điều kiện đầu bảo đảm tập đọc giao tập ghi. Điều kiện sau bảo đảm hai tập ghi giao nhau. Mỗi lần ghi thành công tạo phiên bản mới. Khi đọc, bộ điều phối chọn phiên bản lớn nhất trong các phản hồi.

[Nhật ký bảy kịch bản](evidence/trace.txt)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12 và thư viện chuẩn. Chạy trong PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 -m replication_lab
```

Để thử một cấu hình riêng, chạy `py -3.12 -m replication_lab validate --n 5 --nr 3 --nw 3`.

## 5. Kết quả thực hiện

Với N = 5 có 12/25 cấu hình hợp lệ. Cặp (2, 3) thiếu giao đọc–ghi, còn (4, 2) thiếu đa số ghi. Với (3, 3), khi hai bản sao dừng, ba bản sao còn lại vẫn ghi được Bob ở v2. Khi ba bản sao dừng, cả GET và PUT đều thiếu phiếu.

![Cấu hình hợp lệ và hai trường hợp bị từ chối](screenshots/quorum.png)

![Mất hai hoặc ba bản sao và phục hồi](screenshots/failure.png)

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
```

7/7 kiểm thử đạt. Bộ kiểm thử duyệt cả 25 cặp NR và NW khi N = 5.
