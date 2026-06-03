# PHẦN 1 - PHÂN TÍCH LOGIC PHÂN QUYỀN NÂNG CAO

## 1. Bài toán

Hệ thống quản lý dự án yêu cầu:

* PO được tạo dự án.
* SM được quản lý sprint.
* DEV và QA được cập nhật trạng thái task của chính họ.
* Chỉ người tạo task hoặc PO được phép xóa task.

Yêu cầu cuối cùng không chỉ phụ thuộc vào role mà còn phụ thuộc vào dữ liệu của task.

---

## 2. So sánh @Secured và @PreAuthorize

### @Secured

Ví dụ:

```java
@Secured("ROLE_PO")
```

Đặc điểm:

* Chỉ kiểm tra role hoặc authority.
* Không truy cập được tham số của phương thức.
* Không gọi được service để kiểm tra dữ liệu trong database.
* Cú pháp đơn giản.

Ví dụ phù hợp:

```java
@Secured("ROLE_SM")
public void manageSprint() {}
```

---

### @PreAuthorize

Ví dụ:

```java
@PreAuthorize("hasRole('PO')")
```

Đặc điểm:

* Hỗ trợ biểu thức SpEL.
* Truy cập được tham số phương thức.
* Có thể gọi bean/service.
* Có thể kết hợp nhiều điều kiện.

Ví dụ:

```java
@PreAuthorize(
    "@taskService.isTaskOwner(#taskId, authentication.name)"
)
```

hoặc

```java
@PreAuthorize(
    "hasRole('PO') or " +
    "@taskService.isTaskOwner(#taskId, authentication.name)"
)
```

---

## 3. Annotation nên được ưu tiên

Trong yêu cầu:

"Chỉ người tạo ra một tác vụ mới được phép xóa tác vụ đó."

Quyền truy cập phụ thuộc vào:

* taskId được truyền vào phương thức.
* thông tin người tạo task trong database.
* người dùng hiện tại đang đăng nhập.

Do đó cần thực hiện kiểm tra động dựa trên dữ liệu nghiệp vụ.

@Secured không hỗ trợ kiểm tra loại điều kiện này.

Ngược lại, @PreAuthorize cho phép:

* truy cập tham số taskId.
* truy cập authentication.name.
* gọi TaskService để kiểm tra người tạo task.

Vì vậy @PreAuthorize là lựa chọn phù hợp và linh hoạt hơn.

---

## 4. Kết luận

Đối với các yêu cầu chỉ kiểm tra vai trò đơn thuần có thể sử dụng @Secured.

Tuy nhiên đối với các yêu cầu kiểm tra quyền dựa trên dữ liệu đầu vào hoặc dữ liệu trong cơ sở dữ liệu như "chỉ người tạo task được phép xóa task", nên ưu tiên sử dụng @PreAuthorize vì hỗ trợ SpEL và kiểm tra điều kiện động.
