# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: Nguyễn Thị Khánh Huyền  Mã sinh viên: ...............

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Hai phần tử khớp liền nhau; phần tử khớp ở cuối (`tail`); xóa toàn bộ; bảng rỗng | `test_em_remove_all_lien_nhau`, `test_em_remove_all_o_cuoi`, `test_em_remove_all_tat_ca`, `test_em_remove_all_rong` | Đỏ ở `test_em_remove_all_lien_nhau` (`AssertionError: assert 1 == 2`, bỏ sót node thứ 2) và `test_em_remove_all_o_cuoi` (`AttributeError: 'NoneType' object has no attribute 'next'` và không cập nhật `board.tail`) | **sửa** | Dòng `prev = prev.next` chạy vô điều kiện sau khi xóa làm nhảy qua node kế tiếp và gây `prev = None` khi xóa `tail`; đồng thời thiếu cập nhật `board.tail`. Sửa bằng cách đưa `prev = prev.next` vào nhánh `else:` và gán `board.tail = prev` sau vòng lặp. | Xanh (4/4 test đạt) |
| `count_with_prefix` | Bảng rỗng, mọi phần tử đều khớp, không có phần tử khớp | `test_em_count_with_prefix_tat_ca` | Xanh | **giữ** | Không có lỗi, giữ nguyên. | Xanh |
| `oldest` | Bảng tin rỗng (`head = tail = None`) | `test_em_oldest_rong` | Đỏ (`AttributeError: 'NoneType' object has no attribute 'value'`) | **sửa** | Dòng `return board.tail.value` truy cập `.value` khi `board.tail` là `None`. Sửa bằng cách kiểm tra `if board.tail is None: return None` trước khi trả về. | Xanh |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: 10 passed

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

Vì 4 test AI viết chỉ kiểm tra các trường hợp thông thường (phần tử cần xóa không đứng liền nhau, không nằm ở cuối `tail`, và không gọi `oldest` trên bảng rỗng), đồng thời không kiểm tra lại thuộc tính `board.tail` sau khi xóa nên bỏ lọt toàn bộ lỗi trường hợp biên.

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh: (Nếu em tự làm thì ghi "Không dùng AI" hoặc điền câu lệnh đã gửi)
- Chỗ không đồng ý và bằng chứng: (Điền nếu có)
