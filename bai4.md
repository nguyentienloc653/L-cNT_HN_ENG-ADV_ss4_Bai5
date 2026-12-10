# Bài 4: Không tin lời "đã xong"

Họ tên: Nguyễn Tiến Lộc
Lớp: ENG_CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Logic chọn việc chưa xong có `id` nhỏ nhất và đăng ký lệnh `next` | Trong `diff.txt`: `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` và trong `ket_qua_lenh.txt` / tự chạy: `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Chọn đúng việc chưa xong có số nhỏ nhất và in đúng mẫu khi còn việc chưa xong |
| In dòng `DEBUG` thừa ra ngoài mẫu hợp đồng | Trong `diff.txt`: `+  console.log('DEBUG open =', open.length);` và trong `ket_qua_lenh.txt` / tự chạy: `DEBUG open = 2` | Loại bỏ | Hợp đồng quy định không in gì ngoài mẫu `Việc tiếp theo: #<số>: <tên việc>` hoặc `Không còn việc nào chưa xong.` |
| Bị sập (`TypeError`) khi không còn việc chưa xong | Trong `ket_qua_lenh.txt` và lần tự chạy `node todo.js next` sau khi `done 1`, `done 2`: `TypeError: Cannot read properties of undefined (reading 'id')` (mã thoát `1`) | Sửa | Hợp đồng yêu cầu khi hết việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát mã `0`, nhưng `next()` không kiểm tra trường hợp `open` rỗng |
| Tự ý thêm tệp `README.md` ngoài phạm vi | Trong `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` và tồn tại tệp `ban_giao/README.md` | Loại bỏ | Hợp đồng yêu cầu "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Thêm hàm phụ `listOpen()` thừa không được dùng | Trong `diff.txt`: `+function listOpen() {` (hàm `next()` tự gọi `data.tasks.filter(...)`, không nơi nào gọi `listOpen`) | Loại bỏ | Hàm dư thừa không được sử dụng và không nằm trong yêu cầu |
| Lời báo "các test đều qua" không khớp với kết quả chạy thật | `bao_cao_agent.txt` ghi `- Chạy thử, các test đều qua.` nhưng `ket_qua_lenh.txt` ghi `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Bằng chứng chạy thật cho thấy trường hợp hết việc bị sập; không thể nhận bản giao khi test thất bại |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Trả lại bản này, không nhận vì dù agent báo "các test đều qua", thực tế còn lỗi sập app khi hết việc chưa xong, in thừa dòng `DEBUG`, và thêm hàm `listOpen()` cùng tệp `README.md` ngoài phạm vi. Câu gửi lại cho agent: "Bản giao chưa đạt, hãy sửa lại: (1) xóa `README.md`, xóa hàm thừa `listOpen()` và xóa dòng `console.log('DEBUG open =', ...)` trong `todo.js`; (2) sửa `next()` khi không còn việc chưa xong phải in đúng `Không còn việc nào chưa xong.` và thoát mã 0 thay vì bị `TypeError`; (3) tự kiểm lại bằng cách chạy `node todo.js next` khi còn việc (chỉ in đúng 1 dòng `Việc tiếp theo: #1: Đặt phòng họp`) và sau khi `done` hết việc (in `Không còn việc nào chưa xong.`, mã thoát 0)."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
