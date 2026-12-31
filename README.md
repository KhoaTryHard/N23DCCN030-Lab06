# Bài thực hành 06 – Quorum-Based Key-Value Store

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 06 – Consistency and Replication**

Nguồn đề: dòng Lecture 06 trong bảng Group 1 - Attendance Labs, kèm cấu hình mẫu ở slide 37–38 của bài giảng.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Quorum-Based Key-Value Store (Voting Rules) |
| Language / Stack | Python, Java, or Go |
| Architecture & Core Technical Task | Implement and validate Gifford's quorum inequalities (NR + NW > N and NW > N/2) across simulated read/write configs. |
| Key Deliverables | Quorum validator script, read-heavy vs. balanced test cases, console trace. |
| Grading Rubric | • Gifford Quorum Inequality Validation (45%): Correct enforcement of NR + NW > N and NW > N/2 overlap rules.<br>• Read/Write Configuration Tests (35%): Demonstrates read-heavy, write-heavy, and crash-tolerance scenarios.<br>• Documentation & Trace Output (20%): Clear console output and concise explanation of quorum trade-offs. |

Nội dung trên slide:

> **Slide 37 – Gifford's Two Overlap Rules**
>
> - Rule 1 (Read-Write Overlap): NR + NW > N → Guarantees read quorum and write quorum overlap by ≥ 1 replica holding latest version.
> - Rule 2 (Write-Write Overlap): NW > N/2 → Guarantees two write quorums overlap by ≥ 1 replica, preventing split-brain writes.
> - Fault Tolerance: System tolerates up to N − NW write failures and N − NR read failures.
>
> **Slide 38 – Analyzing Quorum System Configurations (N = 5 Replicas)**
>
> - Read-Heavy (Fast Reads): NR = 1, NW = 5. NR + NW = 6 > 5 (Valid); NW = 5 > 2.5 (Valid). Reads require 1 replica (fast!); Writes require all 5 (slow).
> - Balanced Majority Quorum: NR = 3, NW = 3. NR + NW = 6 > 5 (Valid); NW = 3 > 2.5 (Valid). Balanced performance; tolerates 2 server crashes.
> - INVALID Configuration: NR = 2, NW = 2. NR + NW = 4 <= 5 (INVALID!). Fails Rule 1! Reads do not overlap writes and return stale data.

### Yêu cầu bằng tiếng Việt

Cài đặt và kiểm chứng hai bất đẳng thức quorum của Gifford (NR + NW > N và NW > N/2) trên các cấu hình đọc/ghi mô phỏng.

1. Chương trình kiểm tra cấu hình phải áp dụng đúng cả hai quy tắc giao nhau.
2. Có kịch bản đọc nhiều, ghi nhiều, cân bằng và chịu lỗi khi replica dừng.
3. Console in trace rõ ràng, kèm giải thích ngắn về đánh đổi khi chọn NR và NW.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| Kiểm tra hai bất đẳng thức | [model.py](replication_lab/model.py), lớp `Policy` |
| Đọc nhiều, cân bằng, ghi nhiều | Kịch bản `read-heavy`, `balanced`, `write-heavy` |
| Cấu hình không hợp lệ ở slide 38 | Kịch bản `slide-38` |
| Chịu lỗi khi replica dừng | Kịch bản `two-down`, `three-down`, [ảnh](screenshots/failure.png) |
| Trace console | [trace.txt](evidence/trace.txt) |
| Giải thích đánh đổi | Mục 5 |

## 3. Cách thực hiện

Kho dữ liệu có N replica trong bộ nhớ, mỗi replica có một phiếu. Lớp `Policy` chỉ chấp nhận cấu hình khi NR, NW nằm trong [1, N] và thỏa cả hai điều kiện:

- `NR + NW > N`: mọi tập đọc giao với mọi tập ghi, nên lần đọc luôn gặp ít nhất một replica có bản mới nhất.
- `2 × NW > N`: hai tập ghi bất kỳ giao nhau, nên không có hai lần ghi tách rời.

Mỗi lần ghi thành công tạo một phiên bản mới trên NW replica. Khi đọc, bộ điều phối lấy NR phản hồi và chọn phiên bản lớn nhất. Nếu không đủ phiếu, thao tác bị từ chối và dữ liệu giữ nguyên.

[Báo cáo PDF](report/BaoCao_Lab06_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12, không cần cài thêm thư viện. Mở PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 -m replication_lab
```

Kiểm tra một cấu hình riêng:

```powershell
py -3.12 -m replication_lab validate --n 5 --nr 3 --nw 3
```

## 5. Kết quả thực hiện

Cả 8 kịch bản đạt. Cấu hình (2, 2) của slide 38 và (2, 3) bị từ chối vì thiếu giao đọc/ghi. Cấu hình (4, 2) bị từ chối vì thiếu đa số ghi.

![Ba cấu hình hợp lệ và ba cấu hình bị từ chối](screenshots/quorum.png)

Với (3, 3), khi hai replica dừng, ba replica còn lại vẫn ghi được Bob ở phiên bản 2. Khi ba replica dừng, cả GET và PUT đều thiếu phiếu.

![Dừng hai hoặc ba replica và phục hồi](screenshots/failure.png)

**Đánh đổi khi N = 5**

| (NR, NW) | Số replica mỗi lần đọc | Số replica mỗi lần ghi | Chịu lỗi khi đọc | Chịu lỗi khi ghi | Phù hợp |
|---|---:|---:|---:|---:|---|
| (1, 5) | 1 | 5 | 4 | 0 | Đọc nhiều, ít ghi |
| (2, 4) | 2 | 4 | 3 | 1 | Nghiêng về đọc |
| (3, 3) | 3 | 3 | 2 | 2 | Cân bằng, và ghi nhiều |
| (5, 3) | 5 | 3 | 0 | 2 | Hợp lệ nhưng không nên dùng |

Điều kiện thứ hai buộc NW ≥ 3, nên không thể giảm chi phí ghi xuống dưới 3 replica. Khi NW = 3 thì NR nhỏ nhất cũng là 3. Vì vậy với hệ ghi nhiều, (3, 3) là lựa chọn tốt nhất. Kịch bản `write-heavy` dùng (5, 3) để cho thấy tăng NR không làm việc ghi rẻ hơn mà còn mất khả năng chịu lỗi khi đọc.

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
```

7/7 kiểm thử đạt. Bộ kiểm thử duyệt cả 25 cặp (NR, NW) khi N = 5, xác nhận 12 cặp hợp lệ và đọc đúng bản mới nhất ở 321 tổ hợp tập đọc/tập ghi.
