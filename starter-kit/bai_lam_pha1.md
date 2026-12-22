# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:Trần Việt Anh**
- **Lớp:CNTT3**
- **Link repository:https://github.com/Tranvietanh0111/HN-KS25-CNTT3_trANVIETANH-10**
- **Hệ điều hành (Windows/macOS):Windows**
- **Phiên bản Python (gõ `python --version`):Python 3.15.2**

## 4.1. Phân tích độ phức tạp


| Hàm      | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                |
| --------- | --------------------------------------- | ------------------------------------------------- |
| tim_may   | O(n)                                    | vì phải duyệt qua toàn bộ  danh sách máy |
| loc_trung | O(n)                                    | vì phải duyệt qua toàn bộ  danh sách máy |
| goi_het   | O(n)                                    | vì phải duyệt qua toàn bộ  danh sách máy |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X]  enqueue
- [X]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X]  size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [X]  huy_bao_hanh
- [X]  hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [X]  hoan_tac đẩy thao tác vào _lam_lai
- [X]  lam_lai
- [X]  dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
ABBA

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

Trường hợp cơ sở chỉ xét len(ma) == 1, nên chuỗi độ dài chẵn (hoặc rỗng) bị thu về "" rồi truy cập ma[0] gây lỗi
