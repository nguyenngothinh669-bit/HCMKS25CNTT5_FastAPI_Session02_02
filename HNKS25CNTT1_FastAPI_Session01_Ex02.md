# [Vận dụng cơ bản 2] Phân tích lỗi khi lấy thông tin sinh viên theo ID

**Môn học:** Web Backend – FastAPI  
**Session:** 01 | **Bài:** Ex02  
**GitHub repo:** `HNKS25CNTT5_FastAPI_Session02_Ex02`

---

## Mã nguồn hiện tại (Legacy Code)

```python
from fastapi import FastAPI

app = FastAPI()

students = [
    {"id": 1, "name": "An"},
    {"id": 2, "name": "Binh"},
    {"id": 3, "name": "Cuong"},
]

@app.get("/student")
def get_student():
    return students[0]
```

---

## Phần 1: Phân tích lỗi

### Câu 1 – Endpoint hiện tại trong source code là gì?

Endpoint hiện tại được khai báo là:

```
GET /student
```

Cụ thể tại dòng 9:

```python
@app.get("/student")
```

---

### Câu 2 – Vì sao khi gọi `GET /students` lại bị lỗi 404 Not Found?

Vì trong source code **không có route nào được đăng ký với đường dẫn `/students`**.

FastAPI chỉ nhận diện đúng URL được khai báo trong decorator `@app.get(...)`. Khi client gọi `GET /students`, FastAPI tìm kiếm trong danh sách route nhưng không tìm thấy kết quả khớp → trả về lỗi `404 Not Found`.

```
Client gọi: GET /students
    → FastAPI duyệt danh sách route
    → Chỉ tìm thấy: GET /student  (thiếu chữ "s")
    → Không khớp bất kỳ route nào
    → Trả về: 404 Not Found ❌
```

> **Nguyên nhân cốt lõi:** URL phân biệt chính xác từng ký tự. `/student` và `/students` là hai route hoàn toàn khác nhau.

---

### Câu 3 – Vì sao tên endpoint `/student` chưa phù hợp với yêu cầu lấy danh sách sinh viên?

Có hai lý do:

**Lý do 1 – Sai ngữ nghĩa (số ít vs số nhiều):**

| Endpoint     | Ý nghĩa ngầm định         | Dùng khi nào                    |
|--------------|---------------------------|---------------------------------|
| `/student`   | Một sinh viên cụ thể      | Lấy thông tin 1 sinh viên       |
| `/students`  | Toàn bộ danh sách sinh viên | Lấy danh sách tất cả sinh viên |

Yêu cầu khách hàng là lấy **toàn bộ danh sách** → phải dùng **số nhiều** `/students`.

**Lý do 2 – Vi phạm chuẩn RESTful:**

Theo quy tắc REST, URL đại diện cho **tập hợp resource** phải dùng danh từ số nhiều:

```
GET /students      → lấy danh sách tất cả sinh viên  ✅
GET /students/1    → lấy sinh viên có ID = 1          ✅
GET /student       → không rõ nghĩa, không chuẩn REST ❌
```

---

### Câu 4 – Vì sao dòng `return students[0]` chưa đúng với yêu cầu nghiệp vụ?

`students[0]` chỉ lấy **phần tử đầu tiên** (index 0) trong danh sách, tức là chỉ trả về duy nhất sinh viên **"An"**:

```python
students[0]  →  {"id": 1, "name": "An"}   # chỉ 1 sinh viên ❌
```

Trong khi yêu cầu nghiệp vụ là trả về **toàn bộ danh sách**:

```python
students     →  [
                  {"id": 1, "name": "An"},
                  {"id": 2, "name": "Binh"},
                  {"id": 3, "name": "Cuong"}
                ]                            # đủ 3 sinh viên ✅
```

> Nếu sau này danh sách có thêm sinh viên mới, `students[0]` vẫn chỉ trả về mỗi "An" → dữ liệu luôn sai với thực tế.

---

### Câu 5 – API đúng theo yêu cầu khách hàng nên có đường dẫn là gì?

```
GET /students
```

Đây là đường dẫn chuẩn RESTful để lấy toàn bộ danh sách sinh viên, đúng với yêu cầu khách hàng đã đặt ra.

---

## Tổng kết lỗi

| # | Lỗi phát hiện                            | Mức độ        | Cách sửa                                  |
|---|------------------------------------------|---------------|-------------------------------------------|
| 1 | Endpoint `/student` không khớp `/students` | 🔴 Cao       | Đổi thành `@app.get("/students")`         |
| 2 | Tên endpoint dùng số ít, sai ngữ nghĩa  | 🟡 Trung bình | Dùng số nhiều `/students` theo chuẩn REST |
| 3 | `return students[0]` chỉ trả 1 sinh viên | 🔴 Cao       | Đổi thành `return students`               |
| 4 | Tên hàm `get_student` không rõ nghĩa    | 🟡 Trung bình | Đổi thành `get_all_students`              |

---

## Phần 2: Code sau khi sửa

```python
from fastapi import FastAPI

app = FastAPI()

students = [
    {"id": 1, "name": "An"},
    {"id": 2, "name": "Binh"},
    {"id": 3, "name": "Cuong"},
]

@app.get("/students") 
def get_all_students():
    return students
```

### Kết quả khi gọi `GET /students`

```json
[
  {"id": 1, "name": "An"},
  {"id": 2, "name": "Binh"},
  {"id": 3, "name": "Cuong"}
]
```
