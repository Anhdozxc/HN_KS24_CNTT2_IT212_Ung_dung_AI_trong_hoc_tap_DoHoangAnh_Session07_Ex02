# BÀI TẬP 2 – Tối ưu Prompt: Giải nghĩa Stack Trace và gỡ lỗi

**Họ và tên:** Đỗ Hoàng Anh  
**Môn học:** IT212 – Ứng dụng AI trong học tập  
**Session:** 07 – Kỹ thuật đặt Prompt nâng cao (Phần 2)

## 1. Prompt sau khi tối ưu

```text
[Role]
Đóng vai Java Debugger có kinh nghiệm về Java 17, OOP và xử lý lỗi đa luồng.

[Context]
Tôi đang kiểm thử lớp PaymentProcessor trong dự án Spring Boot. Đây là mã nguồn gây lỗi:

import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}

Stack Trace thực tế:

Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

[Task]
Phân tích Stack Trace và mã nguồn để xác định chính xác nguyên nhân gốc rễ của lỗi. Sau đó sửa hoàn chỉnh lớp PaymentProcessor.

[Constraints]
- Sử dụng Java 17.
- Khởi tạo exchangeRates bằng ConcurrentHashMap.
- Giữ nguyên tính bao đóng của OOP: exchangeRates phải là private, không trả trực tiếp Map nội bộ ra bên ngoài.
- Không dùng setter nhận trực tiếp Map từ bên ngoài.
- Kiểm tra currency không null/rỗng, amount phải lớn hơn 0 và xử lý trường hợp chưa có tỷ giá của currency.
- Không che giấu lỗi bằng try-catch rỗng hoặc trả về kết quả sai.
- Giải thích ngắn gọn vì sao ConcurrentHashMap phù hợp.

[Output Format]
1. Root Cause.
2. Cách sửa an toàn.
3. Mã nguồn Java 17 hoàn chỉnh trong một khối code markdown.
4. Giải thích ngắn gọn các thay đổi chính.
```

## 2. Phân tích lỗi

### Root Cause

Lỗi xảy ra tại dòng:

```java
double rate = exchangeRates.get(currency);
```

Theo Stack Trace, `this.exchangeRates` đang là `null`. Trường `exchangeRates` chỉ được khai báo nhưng chưa được khởi tạo trước khi gọi phương thức `get()`. Vì vậy, chương trình ném ra `NullPointerException`.

Ngoài lỗi chính, đoạn mã cũ còn thiếu kiểm tra dữ liệu đầu vào và thiếu xử lý trường hợp mã tiền tệ không có tỷ giá. Khi `Map.get(currency)` trả về `null`, Java sẽ tự động unbox từ `Double` sang `double`, tiếp tục có thể gây `NullPointerException`.

## 3. Mã nguồn Java 17 đã sửa hoàn chỉnh

```java
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    public void setExchangeRate(String currency, double rate) {
        validateCurrency(currency);

        if (!Double.isFinite(rate) || rate <= 0) {
            throw new IllegalArgumentException(
                    "Ty gia phai la mot so huu han va lon hon 0."
            );
        }

        exchangeRates.put(currency.trim().toUpperCase(), rate);
    }

    public double processPayment(String currency, double amount) {
        validateCurrency(currency);

        if (!Double.isFinite(amount) || amount <= 0) {
            throw new IllegalArgumentException(
                    "So tien thanh toan phai la mot so huu han va lon hon 0."
            );
        }

        String normalizedCurrency = currency.trim().toUpperCase();
        Double rate = exchangeRates.get(normalizedCurrency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Khong tim thay ty gia cho don vi tien te: " + normalizedCurrency
            );
        }

        return amount * rate;
    }

    private void validateCurrency(String currency) {
        if (Objects.isNull(currency) || currency.isBlank()) {
            throw new IllegalArgumentException(
                    "Ma tien te khong duoc null hoac rong."
            );
        }
    }
}
```

## 4. Giải thích các thay đổi chính

- `exchangeRates` được khởi tạo ngay khi tạo đối tượng bằng `ConcurrentHashMap`, nên không còn là `null`.
- Trường `exchangeRates` là `private final`, bảo đảm dữ liệu nội bộ không bị thay thế hoặc truy cập trực tiếp từ bên ngoài.
- Lớp chỉ cung cấp phương thức `setExchangeRate` để thêm hoặc cập nhật tỷ giá sau khi kiểm tra hợp lệ. Không có setter nhận trực tiếp `Map`, do đó vẫn bảo đảm tính bao đóng.
- `processPayment` kiểm tra `currency`, `amount` và kiểm tra tỷ giá có tồn tại hay không trước khi tính toán.
- `ConcurrentHashMap` phù hợp khi nhiều luồng có thể đồng thời đọc hoặc cập nhật tỷ giá; đồng thời không cho phép key hoặc value là `null`, giúp hạn chế lỗi dữ liệu.

## 5. Kết luận

Prompt tối ưu đã cung cấp đầy đủ vai trò, ngữ cảnh thực tế, nhiệm vụ, ràng buộc và định dạng đầu ra. Nhờ đó AI có thể xác định đúng lỗi `exchangeRates` chưa được khởi tạo, sửa bằng `ConcurrentHashMap` và bổ sung kiểm tra dữ liệu mà vẫn giữ nguyên tính bao đóng của OOP.
