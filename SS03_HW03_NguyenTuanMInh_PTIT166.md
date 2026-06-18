# Prompt Phân Tích Code & Sinh Business Rules – Module Cart

## 1. Vai trò (Role)

Act as a **Senior System Analyst kiêm Software Reviewer**, có kinh nghiệm phân tích code backend Java (Spring Boot) và chuyển đổi logic hệ thống thành tài liệu SRS chuẩn.

---

## 2. Mục tiêu (Objective)

Thực hiện đồng thời 2 nhiệm vụ:

1. **Phân tích và phát hiện lỗ hổng logic (logic flaws)** trong hàm `addToCart` của `CartService`.
2. **Chuyển hóa các vấn đề phát hiện được thành danh sách Business Rules (Quy tắc nghiệp vụ)** rõ ràng để đội Dev sử dụng làm căn cứ sửa lỗi.

---

## 3. Ngữ cảnh (Context)

* Hệ thống: Guai-api (Spring Boot)
* Module: Cart (Giỏ hàng)
* Chức năng: Thêm sản phẩm vào giỏ hàng
* Đã index toàn bộ codebase, bao gồm:

    * CartService
    * ProductRepository
    * CartRepository
* Đoạn code hiện tại KHÔNG có kiểm tra tồn kho (inventory)
* Biến `quantity` được truyền trực tiếp từ client

---

## 4. Ràng buộc (Constraints)

### 4.1. Phân tích lỗ hổng (BẮT BUỘC)

AI phải chỉ ra rõ các vấn đề sau:

* Không kiểm tra tồn kho sản phẩm
* Cho phép:

    * `quantity <= 0` (âm hoặc bằng 0)
    * `quantity` vượt quá số lượng tồn kho
* Không kiểm tra trạng thái sản phẩm (hết hàng, ngừng bán)
* Không xử lý race condition (nhiều request cùng lúc)

Mỗi lỗi phải có:

* Mô tả vấn đề
* Hệ quả (impact)
* Ví dụ tình huống thực tế

---

### 4.2. Sinh Business Rules (BẮT BUỘC)

Từ các lỗi trên, AI phải xây dựng **Business Rules chuẩn SRS**, đảm bảo:

* Viết ở mức nghiệp vụ (KHÔNG viết code)
* Có thể dùng trực tiếp để dev implement

---

## 5. Định dạng đầu ra (Output Format)

### 5.1. Logic Issues (Code Analysis)

* Issue 1: ...

    * Description:
    * Impact:
    * Example:

---

### 5.2. Business Rules (SRS Standard)

* **BR-01: Validate Quantity Input**

    * Quantity phải > 0
    * Nếu không hợp lệ → trả lỗi "Invalid quantity"

* **BR-02: Inventory Check**

    * Hệ thống phải kiểm tra tồn kho trước khi thêm vào giỏ
    * Nếu vượt quá tồn kho → từ chối

* **BR-03: Product Availability**

    * Chỉ cho phép thêm sản phẩm ở trạng thái "ACTIVE"

* **BR-04: Concurrency Control**

    * Hệ thống phải đảm bảo tính nhất quán khi nhiều request đồng thời

* **BR-05: Cart Update Logic**

    * Nếu sản phẩm đã tồn tại trong giỏ → cộng dồn nhưng vẫn phải validate inventory

---

### 5.3. Yêu cầu bổ sung

* Không bỏ sót edge case
* Ưu tiên tư duy nghiệp vụ hơn code
* Viết rõ ràng, có đánh số
* Output phải usable cho tài liệu SRS