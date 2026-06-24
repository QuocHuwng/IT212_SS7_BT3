# BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT (TÁI CẤU TRÚC/TỐI ƯU MÃ NGUỒN CŨ - CLEAN CODE)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

### Mã nguồn ban đầu

```java
public class ReportGenerator {

    public void gen(String f, String out) throws Exception {

        BufferedReader r = new BufferedReader(new FileReader(f));

        String l;

        double t = 0;

        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {

            String[] p = l.split(",");

            if (p[2].equals("COMPLETED")) {

                double amt = Double.parseDouble(p[1]);

                if (amt > 100) {

                    t += amt;

                    list.add(p[0]);

                }

            }

        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));

        w.println("Total: " + t);

        for (String id : list) {

            w.println("Order ID: " + id);

        }

        w.close();

        System.out.println("Done processing " + f);

    }

}
```

---

## Lỗi 1: Đặt tên biến không rõ nghĩa

Các biến:

```java
f
out
r
l
t
p
amt
```

không mô tả được ý nghĩa nghiệp vụ.

Ví dụ:

```java
String f
```

người đọc không biết là:

```text
Input File Path
```

hay:

```text
File Name
```

Điều này làm giảm khả năng bảo trì.

---

## Lỗi 2: Vi phạm SRP (Single Responsibility Principle)

Một phương thức đang thực hiện quá nhiều nhiệm vụ:

### Đọc file

```java
BufferedReader
```

### Parse dữ liệu

```java
split(",")
```

### Tính toán

```java
t += amt
```

### Ghi file

```java
PrintWriter
```

### Logging

```java
System.out.println(...)
```

Một phương thức chỉ nên có một lý do để thay đổi.

---

## Lỗi 3: Không xử lý ngoại lệ an toàn

Có thể phát sinh:

```java
IOException
```

hoặc:

```java
NumberFormatException
```

khi dữ liệu lỗi.

Hiện tại chương trình sẽ dừng toàn bộ.

---

## Lỗi 4: Quản lý tài nguyên thủ công

```java
r.close();
w.close();
```

Nếu lỗi xảy ra trước đó:

```java
close()
```

không được gọi.

Dễ gây rò rỉ tài nguyên.

---

## Lỗi 5: Không có Logging Framework

Sử dụng:

```java
System.out.println(...)
```

không phù hợp Production.

Khó:

* Theo dõi lỗi
* Audit
* Debug

---

## Lỗi 6: Hardcoded Business Logic

```java
if (amt > 100)
```

Giá trị:

```text
100
```

được hardcode trực tiếp.

Khó thay đổi về sau.

---

# 2. Chuỗi Prompt Cải tiến đầu ra

## Vòng 1 – Robustness

```text
Bạn là Senior Java Developer.

Hãy refactor lớp ReportGenerator.

Yêu cầu:

1. Kiểm tra:
   - inputFilePath không null
   - outputFilePath không null
   - file tồn tại

2. Xử lý:
   - IOException
   - NumberFormatException

3. Nếu một dòng dữ liệu lỗi:
   - Bỏ qua dòng đó
   - Tiếp tục xử lý các dòng còn lại

4. Không để toàn bộ chương trình bị dừng.

5. Sử dụng try-with-resources để đóng tài nguyên tự động.

6. Giữ nguyên logic nghiệp vụ hiện tại.
```

---

## Vòng 2 – Clean Code & SRP

```text
Tiếp tục cải tiến mã nguồn từ vòng 1.

Yêu cầu:

1. Áp dụng nguyên tắc SRP.

2. Tách các nhiệm vụ thành các phương thức riêng:

- readOrders()
- calculateReport()
- writeReport()

3. Đổi tên biến theo chuẩn CamelCase:

Ví dụ:

f -> inputFilePath
out -> outputFilePath
t -> totalAmount

4. Tạo class OrderRecord.

5. Tăng khả năng đọc hiểu và bảo trì.

6. Tuân thủ Clean Code.
```

---

## Vòng 3 – Logging & Context Tuning

```text
Tiếp tục cải tiến mã nguồn từ vòng 2.

Yêu cầu:

1. Tích hợp Lombok.

2. Sử dụng:

@Slf4j

3. Thay thế toàn bộ:

System.out.println()

bằng:

log.info()
log.warn()
log.error()

4. Trích xuất giá trị:

100

thành tham số cấu hình:

minimumOrderAmount

5. Không hardcode dữ liệu nghiệp vụ.

6. Viết mã nguồn đạt chuẩn Production-ready.
```

---

# 3. Mã nguồn Java hoàn chỉnh sau tối ưu

## OrderRecord.java

```java
import lombok.AllArgsConstructor;
import lombok.Data;

@Data
@AllArgsConstructor
public class OrderRecord {

    private String orderId;

    private double amount;

    private String status;
}
```

---

## ReportData.java

```java
import lombok.Builder;
import lombok.Data;

import java.util.List;

@Data
@Builder
public class ReportData {

    private double totalAmount;

    private List<String> orderIds;
}
```

---

## ReportGenerator.java

```java
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private final double minimumOrderAmount;

    public ReportGenerator(
            double minimumOrderAmount) {

        this.minimumOrderAmount =
                minimumOrderAmount;
    }

    public void generateReport(
            String inputFilePath,
            String outputFilePath) {

        validateInput(
                inputFilePath,
                outputFilePath);

        List<OrderRecord> orders =
                readOrders(inputFilePath);

        ReportData reportData =
                calculateReport(orders);

        writeReport(
                outputFilePath,
                reportData);
    }

    private void validateInput(
            String inputFilePath,
            String outputFilePath) {

        if (inputFilePath == null
                || inputFilePath.isBlank()) {

            throw new IllegalArgumentException(
                    "Input file path cannot be empty");
        }

        if (outputFilePath == null
                || outputFilePath.isBlank()) {

            throw new IllegalArgumentException(
                    "Output file path cannot be empty");
        }

        if (!Files.exists(
                Path.of(inputFilePath))) {

            throw new IllegalArgumentException(
                    "Input file not found");
        }
    }

    private List<OrderRecord> readOrders(
            String inputFilePath) {

        List<OrderRecord> orders =
                new ArrayList<>();

        try (BufferedReader reader =
                     Files.newBufferedReader(
                             Path.of(inputFilePath))) {

            String line;

            while ((line = reader.readLine())
                    != null) {

                try {

                    String[] parts =
                            line.split(",");

                    if (parts.length < 3) {

                        log.warn(
                                "Invalid record: {}",
                                line);

                        continue;
                    }

                    orders.add(
                            new OrderRecord(
                                    parts[0],
                                    Double.parseDouble(
                                            parts[1]),
                                    parts[2]));

                } catch (
                        NumberFormatException ex) {

                    log.warn(
                            "Invalid amount data: {}",
                            line);
                }
            }

        } catch (IOException ex) {

            log.error(
                    "Cannot read file",
                    ex);

            throw new RuntimeException(ex);
        }

        return orders;
    }

    private ReportData calculateReport(
            List<OrderRecord> orders) {

        double totalAmount = 0;

        List<String> completedOrders =
                new ArrayList<>();

        for (OrderRecord order : orders) {

            if ("COMPLETED".equals(
                    order.getStatus())
                    && order.getAmount()
                    > minimumOrderAmount) {

                totalAmount +=
                        order.getAmount();

                completedOrders.add(
                        order.getOrderId());
            }
        }

        return ReportData.builder()
                .totalAmount(totalAmount)
                .orderIds(completedOrders)
                .build();
    }

    private void writeReport(
            String outputFilePath,
            ReportData reportData) {

        try (BufferedWriter writer =
                     Files.newBufferedWriter(
                             Path.of(outputFilePath))) {

            writer.write(
                    "Total: "
                            + reportData.getTotalAmount());

            writer.newLine();

            for (String orderId :
                    reportData.getOrderIds()) {

                writer.write(
                        "Order ID: "
                                + orderId);

                writer.newLine();
            }

            log.info(
                    "Report generated successfully: {}",
                    outputFilePath);

        } catch (IOException ex) {

            log.error(
                    "Cannot write report",
                    ex);

            throw new RuntimeException(ex);
        }
    }
}
```

---

# 4. Kết quả sau khi Refactor

### Trước khi tối ưu

* Vi phạm SRP
* Không logging
* Không validation
* Không xử lý lỗi từng dòng
* Tên biến khó hiểu
* Hardcode giá trị nghiệp vụ

### Sau khi tối ưu

* Áp dụng SRP
* Clean Code
* Try-With-Resources
* Logging bằng Lombok @Slf4j
* Validation đầu vào
* Bỏ qua dòng lỗi an toàn
* Tách cấu hình khỏi mã nguồn
* Dễ mở rộng và bảo trì

## Kết luận

Chuỗi Refinement Chain 3 vòng giúp chuyển đổi một đoạn mã nguồn cũ khó bảo trì thành giải pháp chuẩn doanh nghiệp (Production-ready), đáp ứng các tiêu chí Robustness, Clean Code, Logging, SRP và khả năng mở rộng lâu dài.
