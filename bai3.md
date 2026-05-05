# 💳 BÀI 3 – VALIDATOR ĐẶC THÙ FINTECH (RÚT TIỀN ATM)

---

# 📌 PHẦN 1 – PHÂN TÍCH & THIẾT KẾ GIẢI PHÁP

## 🎯 1. Input / Output

### ✅ Input

* `withdrawAmount` (Long / Integer)
* Có thể nhận từ:

  * Form
  * API (JSON)

### ❗ Các trường hợp dữ liệu

| Giá trị | Ý nghĩa               |
| ------- | --------------------- |
| null    | Không gửi dữ liệu     |
| -50000  | Giá trị âm (hack API) |
| 55000   | Không chia hết 10.000 |
| 40000   | Nhỏ hơn mức tối thiểu |
| 60000   | Hợp lệ                |

---

### ✅ Output

| Trường hợp   | Kết quả                                       |
| ------------ | --------------------------------------------- |
| Hợp lệ       | Cho phép xử lý                                |
| Không hợp lệ | Trả lỗi validation (HTTP 400 / hiển thị form) |

---

## ❌ 2. Vấn đề với cách làm thông thường

Không thể dùng:

```java
@Min(50000)
```

👉 Vì:

* Không kiểm tra được **bội số của 10.000**

Không nên dùng:

```java
if (amount % 10000 != 0) { ... }
```

👉 Vì:

* Vi phạm **Clean Code**
* Logic nằm trong Controller (bị reject PR)

---

## ✅ 3. Giải pháp đề xuất

### ✔️ Custom Annotation

Tạo annotation riêng:

```java
@MultipleOfTenThousand
```

👉 Mục tiêu:

* Tách logic validation khỏi Controller
* Tái sử dụng nhiều nơi
* Tuân thủ JSR 380

---

## 🧠 4. Pseudocode Validator

```text
function isValid(amount):

    if amount == null:
        return true  // để @NotNull xử lý

    if amount < 50000:
        return false

    if amount % 10000 != 0:
        return false

    return true
```

---

## 🎯 Nguyên tắc quan trọng (Bean Validation Best Practice)

* ❗ Validator **KHÔNG xử lý null**
* ✔️ Dùng annotation khác (`@NotNull`) để xử lý null

---

# 🚀 PHẦN 2 – TRIỂN KHAI

---

## ✅ 1. Tạo Custom Annotation

```java
import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.*;

@Documented
@Constraint(validatedBy = MultipleOfTenThousandValidator.class)
@Target({ ElementType.FIELD })
@Retention(RetentionPolicy.RUNTIME)
public @interface MultipleOfTenThousand {

    String message() default "Số tiền phải >= 50.000 và là bội số của 10.000";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

---

## ✅ 2. Tạo Validator

```java
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class MultipleOfTenThousandValidator
        implements ConstraintValidator<MultipleOfTenThousand, Long> {

    @Override
    public boolean isValid(Long value, ConstraintValidatorContext context) {

        // ✅ Best Practice: null để annotation khác xử lý
        if (value == null) {
            return true;
        }

        if (value < 50000) {
            return false;
        }

        return value % 10000 == 0;
    }
}
```

---

## ✅ 3. DTO áp dụng

```java
import jakarta.validation.constraints.NotNull;

public class WithdrawRequestDto {

    @NotNull(message = "Số tiền không được để trống")
    @MultipleOfTenThousand
    private Long withdrawAmount;

    // getters, setters
}
```

---

## 🧪 Test kết quả

| Input  | Kết quả                 |
| ------ | ----------------------- |
| null   | ❌ "không được để trống" |
| -50000 | ❌ fail                  |
| 40000  | ❌ fail                  |
| 55000  | ❌ fail                  |
| 60000  | ✅ pass                  |

---

## 🔄 Luồng xử lý

1. Client gửi request
2. `@NotNull` kiểm tra null
3. `@MultipleOfTenThousand` kiểm tra logic
4. Nếu sai → trả lỗi
5. Nếu đúng → xử lý tiếp

---

## 🏁 Kết luận

* ✔️ Tách logic validation khỏi Controller
* ✔️ Áp dụng đúng chuẩn JSR 380
* ✔️ Code sạch, dễ bảo trì, dễ reuse
* ✔️ Chặn được cả dữ liệu bẩn từ API

---
