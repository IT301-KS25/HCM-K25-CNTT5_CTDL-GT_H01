# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lê Tuấn Anh
- **Lớp:** CNTT5
- **Link repository:**https://github.com/IT301-KS25/HCM-K25-CNTT5_CTDL-GT_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://claude.ai/chat/18c43025-23da-3ab2-813a-8a57e1541883

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
PS C:\Users\ASUS\OneDrive\Máy tính\TaiLieu\01_HocTap\09_DSA\Hackathon\Hackathon\starter-kit\phonedoc> python -m pytest -q test_roi_hang.py                       
..                                                                                                                         [100%]
2 passed in 0.06s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("BH-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có BH-111, máy đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng BH-111, BH-222, BH-333; máy cuối rời hàng, sau đó thêm BH-444
   roi_hang trả True; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm BH-444: to_list() = ['BH-111', 'BH-222', 'BH-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng BH-111, BH-222; gọi roi_hang("BH-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng | Đúng | |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | Đúng | |
| TH4. Mã bảo hành không có trong hàng | Đúng | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Xấu nhất phải duyệt hết n node (value ở cuối hàng hoặc không có). |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ đổi một vài con trỏ (`truoc.next`, `head`/`tail`), không phụ thuộc n. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, vẫn là O(n). Danh sách liên kết đôi chỉ giúp bước gỡ không cần biết node đứng trước, nhưng bước gỡ vốn đã O(1), còn bước tìm theo value vẫn phải duyệt từ đầu nên là O(n) và quyết định độ phức tạp của cả phương thức.