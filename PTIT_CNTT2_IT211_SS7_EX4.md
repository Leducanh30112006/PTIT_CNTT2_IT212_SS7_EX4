# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

---

### 1. Đáp án lựa chọn
**Đáp án: Phương án B**

---

### 2. Phân tích chi tiết lý do Phương án B tối ưu nhất

Phương án B thể hiện trọn vẹn kỹ năng đặt prompt kiểm thử logic cao cấp nhờ việc thiết lập vai trò chuyên gia, tận dụng tính năng nâng cao của framework và vạch sẵn ma trận bao phủ điều kiện biên (Boundary Test Matrix):

* **Tận dụng tối đa sức mạnh của Framework:** Việc chỉ định rõ ràng kỹ thuật **Parameterized Test** (`@ParameterizedTest`, `@ValueSource`) ép AI phải gom các tập dữ liệu có cùng tính chất kiểm thử vào một hàm duy nhất. Điều này giúp mã nguồn test cực kỳ ngắn gọn, chuyên nghiệp, tránh việc sinh ra hàng chục hàm test viết tay lặp đi lặp lại một logic assert.
* **Ma trận bao phủ điều kiện biên (Comprehensive Edge Cases):** Prompt không để AI tự do suy đoán thế nào là "trường hợp biên", mà liệt kê tường minh các lỗ hổng thực tế khi người dùng nhập liệu: `null`, chuỗi rỗng, khoảng trắng, lỗi biên độ dài cận dưới ($7$ ký tự), lỗi biên độ dài cận trên ($21$ ký tự), và lỗi thiếu từng thành phần bắt buộc (thiếu chữ hoa, số, ký tự đặc biệt). Điều này ép AI phải sinh bộ dữ liệu đầu vào (Data Provider) chuẩn xác 100%, bảo vệ hệ thống tuyệt đối trước các mật khẩu dị dạng.
* **Phân định rõ ràng trách nhiệm:** Prompt định hình vai trò `Senior QA Engineer` khắt khe, tập trung vào việc tạo ra kịch bản kiểm thử (Test Scenarios) an toàn thay vì can thiệp sửa đổi cấu trúc mã nguồn nghiệp vụ khi chưa có kiểm chứng.

---

### 3. Phân tích lý do loại trừ các phương án còn lại

#### Nhược điểm của Phương án A:
* **Lỗi thiết kế Prompt:** Sử dụng cách tiếp cận Zero-shot quá ngây thơ và sơ sài (*"test các trường hợp mật khẩu hợp lệ và không hợp lệ"*).
* **Hệ quả thực tế:** AI sẽ chỉ sinh ra 2 hoặc 3 hàm test cơ bản kiểu "Happy Path" (Ví dụ truyền vào một mật khẩu đúng như `Abc@1234` và một mật khẩu sai như `123`). Nó sẽ bỏ sót hoàn toàn các trường hợp dữ liệu biên nguy hiểm như `null`, độ dài trần $21$ ký tự, dẫn đến việc bộ test case có độ bao phủ (Code Coverage) cực kỳ thấp, không có giá trị phòng vệ thực tế cho dự án.

#### Nhược điểm của Phương án C:
* **Lỗi thiết kế Prompt:** Tư duy phản khoa học và vi phạm nguyên tắc an toàn chất lượng (*"viết bằng regex ngắn hơn để tôi không phải viết unit test"*).
* **Hệ quả thực tế:** Trong phát triển phần mềm, **Regex ngắn hơn hay phức tạp hơn hoàn toàn không thể thay thế Unit Test**. Bản chất Regex kiểm tra chuỗi mật khẩu rất lắt léo và khó đọc (gây Code Smell về độ dễ hiểu). Nếu Regex viết sai một ký tự ranh giới, hệ thống sẽ lỗi ngầm (Silent Bug) mà lập trình viên không hề hay biết do không có Unit Test làm lưới đỡ bảo vệ.

---

### 4. Kết quả mã nguồn JUnit 5 Test Class do AI sinh ra dựa trên Prompt B

Chào bạn, dưới đây là lớp kiểm thử `PasswordValidatorTest` sử dụng JUnit 5 thiết lập mô hình Parameterized Test bao phủ toàn bộ kịch bản lỗi biên nghiêm ngặt từ vị trí một Senior QA:

```java
package com.security.validation;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "P@ssword123",    // Hợp lệ: Đủ các thành phần, dài 11 ký tự
            "Valid#One1",     // Hợp lệ: Đủ các thành phần, dài 10 ký tự
            "VeryLongP@ss12345" // Hợp lệ: Cận trên, dài 17 ký tự
    })
    @DisplayName("1. Kiểm thử các mẫu mật khẩu ĐỦ ĐỘ MẠNH và HỢP LỆ")
    void testIsValidPassword_ValidCases(String password) {
        assertTrue(validator.isValid(password), 
                "Mật khẩu '" + password + "' đáp ứng đầy đủ tiêu chí nhưng hệ thống lại báo FALSE.");
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "",               // ❌ Biên: Chuỗi rỗng
            "   ",            // ❌ Biên: Chuỗi chỉ chứa khoảng trắng
            "P@ss1",          // ❌ Biên: Quá ngắn (5 ký tự)
            "Short1#",        // ❌ Biên: Cận dưới lỗi (7 ký tự)
            "TooLongPasswordM@keMoreThan21Chars" // ❌ Biên: Quá dài (34 ký tự)
    })
    @DisplayName("2. Kiểm thử các lỗi biên về ĐỘ DÀI VÀ ĐỊNH DẠNG RỖNG")
    void testIsValidPassword_InvalidLengthAndEmpty(String password) {
        assertFalse(validator.isValid(password), 
                "Mật khẩu lỗi biên độ dài '" + password + "' phải bị hệ thống từ chối (FALSE).");
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password@123",   // ❌ Thiếu chữ HOA
            "PASSWORD@123",   // ❌ Thiếu chữ thường
            "P@sswordChar",   // ❌ Thiếu CHỮ SỐ
            "Password1234"    // ❌ Thiếu KÝ TỰ ĐẶC BIỆT
    })
    @DisplayName("3. Kiểm thử các lỗi biên THIẾU THÀNH PHẦN BẮT BUỘC")
    void testIsValidPassword_MissingRequiredComponents(String password) {
        assertFalse(validator.isValid(password), 
                "Mật khẩu thiếu thành phần '" + password + "' phải bị hệ thống từ chối (FALSE).");
    }

    @ParameterizedTest
    @NullSource // 🛡️ Tính năng JUnit 5 tự động truyền giá trị null vào hàm test
    @DisplayName("4. Kiểm thử trường hợp biên dữ liệu bị NULL")
    void testIsValidPassword_NullCase(String password) {
        // 🛡️ Đảm bảo hàm xử lý an toàn, trả về false hoặc ném ngoại lệ kiểm soát được, không được phép sập NPE
        assertFalse(validator.isValid(password), 
                "Dữ liệu mật khẩu bị NULL phải trả về FALSE, không được phép sập hệ thống.");
    }
}
```