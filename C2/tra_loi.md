# C2 – Mở lại việc đã xong

## Phân tích từng dòng của bản agent

| Dòng | Chức năng | Đánh giá |
|---|---|---|
| `function reopen(list, id) {` | Khai báo hàm nhận danh sách công việc và mã công việc. | Đúng. |
| `const task = list.find(t => t.id === id);` | Tìm công việc có mã trùng với `id`. | Đúng về mục đích tìm kiếm, nhưng cần xử lý trường hợp không tìm thấy. |
| `task.done = false;` | Đổi trạng thái công việc thành chưa hoàn thành. | Sai yêu cầu giữ nguyên danh sách gốc vì sửa trực tiếp đối tượng trong danh sách ban đầu; đồng thời gây lỗi nếu không tìm thấy mã. |
| `return list;` | Trả về danh sách ban đầu. | Sai yêu cầu vì trả về chính danh sách gốc thay vì tạo danh sách mới. |
| `}` | Kết thúc hàm. | Đúng. |

## Cách sửa

```js
function reopen(list, id) {
  return list.map(t =>
    t.id === id ? { ...t, done: false } : t
  );
}
```

## Kết quả mong đợi

| Lời gọi | Bản trả về | Danh sách gốc sau lời gọi |
|---|---|---|
| `reopen(tasks, 'T3')` | 8 việc, T3 chưa xong | T3 vẫn đã xong |
| `reopen(tasks, 'T9')` | 8 việc như cũ, không báo lỗi | Không đổi |

**Kết luận:** Sử dụng `map()` kết hợp toán tử spread để tạo danh sách và đối tượng mới, giúp mở lại công việc mà không làm thay đổi dữ liệu gốc. Nếu mã không tồn tại, hàm vẫn hoạt động bình thường.