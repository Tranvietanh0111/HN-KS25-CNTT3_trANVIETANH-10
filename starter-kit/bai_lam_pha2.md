# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:Trần Việt Anh**
- **Lớp:*CNTT3*
- **Link repository:https://github.com/Tranvietanh0111/HN-KS25-CNTT3_trANVIETANH-10**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Claude**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://claude.ai/share/98a73b97-af08-409b-9892-c5239462aed5**

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [X]  roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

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

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
(Dán toàn bộ kết quả vào đây – xoá dòng này)

```


| Trường hợp                                          | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| ------------------------------------------------------ | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                       | Đúng                      | Không có         |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng       | Đúng                      | Không có         |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | Đúng                      | Không có         |
| TH4. Mã bảo hành không có trong hàng             | Đúng                      | Không có         |

### b) Độ phức tạp của roi_hang


| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                                           |
| ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Tìm node có giá trị value                                       | O(n)                         | Phải duyệt lần lượt từ head, xấu nhất (máy ở cuối hàng hoặc không có) là đi qua cả n node. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1)                         | Chỉ đổi vài tham chiếu (next, head, tail) và giảm\_size, không phụ thuộc n.                        |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, roi\_hang vẫn là O(n) trong trường hợp xấu nhất vì vẫn phải duyệt tuần tự để tìm node có giá trị value. Liên kết đôi chỉ giúp biết ngay node đứng trước khi đã có node cần gỡ, mà bước gỡ vốn đã là O(1).(Viết 1-2 câu – xoá dòng này
