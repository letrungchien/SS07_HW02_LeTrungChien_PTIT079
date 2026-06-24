# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

# 1. Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Java Debugger và chuyên gia gỡ lỗi Spring Boot.

[Bối cảnh]

Tôi đang kiểm thử lớp PaymentProcessor và gặp lỗi NullPointerException.

Mã nguồn:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates;

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}

Stack Trace:

Exception in thread "main"
java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)

[Yêu cầu]

1. Phân tích Stack Trace và xác định Root Cause.
2. Giải thích tại sao NullPointerException xảy ra.
3. Chỉ rõ dòng mã gây lỗi.
4. Đề xuất cách sửa an toàn nhất.
5. Khởi tạo Map bằng ConcurrentHashMap.
6. Không phá vỡ tính đóng gói (Encapsulation).
7. Không cho phép lớp bên ngoài truy cập trực tiếp vào Map.
8. Sinh mã Java hoàn chỉnh sau khi sửa.
9. Giải thích vì sao giải pháp mới an toàn hơn.
```

---

# 2. Phân tích theo cấu trúc 5 thành phần

## 2.1 Role (Vai trò)

* Java Debugger
* Chuyên gia gỡ lỗi Java/Spring Boot

Điều này giúp AI tập trung vào phân tích lỗi thay vì chỉ sửa code.

---

## 2.2 Context (Ngữ cảnh)

Cung cấp:

* Mã nguồn đầy đủ.
* Stack Trace thực tế.
* Vị trí lỗi.

AI không cần suy đoán.

---

## 2.3 Task (Nhiệm vụ)

AI phải:

* Phân tích lỗi.
* Tìm nguyên nhân.
* Giải thích.
* Sửa mã.

---

## 2.4 Constraints (Ràng buộc)

* Dùng ConcurrentHashMap.
* Giữ Encapsulation.
* Không public Map.
* Không sửa thiếu an toàn.

---

## 2.5 Output (Đầu ra)

* Root Cause.
* Phân tích lỗi.
* Mã hoàn chỉnh.
* Giải thích.

---

# 3. Root Cause

Nguyên nhân gốc:

```java
private Map<String, Double> exchangeRates;
```

Biến `exchangeRates` chưa được khởi tạo nên có giá trị `null`.

Khi thực hiện:

```java
exchangeRates.get(currency);
```

Java cố gọi phương thức `get()` trên đối tượng `null`.

Do đó phát sinh:

```text
NullPointerException
```

---

# 4. Dòng gây lỗi

```java
double rate = exchangeRates.get(currency);
```

Dòng này nằm tại:

```text
PaymentProcessor.java:7
```

---

# 5. Mã nguồn sau khi sửa

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        exchangeRates = new ConcurrentHashMap<>();

        exchangeRates.put("USD", 1.0);
        exchangeRates.put("EUR", 0.92);
        exchangeRates.put("JPY", 145.0);
    }

    public double processPayment(String currency, double amount) {

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Unsupported currency: " + currency);
        }

        return amount * rate;
    }
}
```

---

# 6. Giải thích giải pháp

## Sử dụng ConcurrentHashMap

```java
new ConcurrentHashMap<>()
```

Ưu điểm:

* Không bị NullPointerException do chưa khởi tạo.
* An toàn khi nhiều luồng truy cập.
* Phù hợp với hệ thống thanh toán.

---

## Giữ tính Encapsulation

Map được khai báo:

```java
private final Map<String, Double> exchangeRates;
```

Lớp bên ngoài không thể:

* sửa dữ liệu trực tiếp;
* thay thế Map;
* truy cập vào nội bộ đối tượng.

---

## Kiểm tra tiền tệ không tồn tại

```java
if (rate == null)
```

Tránh phát sinh lỗi không rõ nguyên nhân.

Thông báo lỗi cụ thể hơn:

```text
Unsupported currency: XXX
```

---

