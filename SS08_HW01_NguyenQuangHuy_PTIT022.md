# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

**Họ và tên:** Nguyễn Quang Huy  
**Mã sinh viên:** PTIT022  
**Session:** 08 - Thực hành kỹ thuật đặt Prompt nâng cao (Phần 2)

---

## Phần 1: Phân tích các trường hợp biên (Edge Cases)

Khi đọc chuỗi JSON thô từ hệ thống Core Banking cũ, các trường hợp biên có thể xảy ra bao gồm:

### 1.1. Lỗi liên quan đến trường `id`
- `id` bị **null** hoặc **rỗng** (`""`)
- `id` bị **trùng lặp** giữa các giao dịch
- `id` chứa **khoảng trắng** hoặc ký tự đặc biệt

### 1.2. Lỗi liên quan đến trường `amount`
- `amount` là **chuỗi chữ** thay vì số (ví dụ: `"abc"`, `"N/A"`)
- `amount` có giá trị **âm** (ví dụ: `-500.0`)
- `amount` bằng **0**
- `amount` bị **null** hoặc thiếu trường
- `amount` chứa **ký tự đặc biệt** (ví dụ: `"1,000.50"` với dấu phẩy, `"$500"`)

### 1.3. Lỗi liên quan đến trường `status`
- `status` có giá trị **không hợp lệ** (ví dụ: `"PENDING"`, `"CANCELLED"`, `"success"` viết thường)
- `status` bị **null** hoặc rỗng
- `status` chứa **khoảng trắng thừa** (ví dụ: `" SUCCESS "`)

### 1.4. Lỗi liên quan đến trường `transactionDate`
- Ngày tháng **sai định dạng** (ví dụ: `"29-06-2026"` thay vì `"2026-06-29T10:30:00"`)
- Ngày tháng bị **null** hoặc rỗng
- Ngày tháng **không tồn tại** (ví dụ: `"2026-02-30"`)
- Ngày tháng là **chuỗi không parse được** (ví dụ: `"yesterday"`)

### 1.5. Lỗi cấu trúc JSON
- JSON **không hợp lệ** (thiếu dấu ngoặc, dấu phẩy thừa)
- Một phần tử trong mảng **thiếu toàn bộ trường** hoặc là **object rỗng** `{}`
- Chuỗi JSON đầu vào **hoàn toàn rỗng** hoặc **null**

---

## Phần 2: Prompt tối ưu

```
Hãy đóng vai trò là một Senior Java Developer có 10 năm kinh nghiệm với Spring Boot và hệ thống ngân hàng.

[BỐI CẢNH]
Tôi đang xây dựng module import giao dịch cho ngân hàng SecureBank. Hệ thống Core Banking cũ 
xuất dữ liệu dưới dạng chuỗi JSON thô (Raw JSON string) chứa danh sách giao dịch. Dữ liệu 
này chứa nhiều dòng lỗi cần được lọc và xử lý an toàn.

[ĐẦU VÀO]
Một chuỗi JSON thô đại diện cho danh sách giao dịch, mỗi giao dịch gồm các trường:
- id (String): mã giao dịch
- amount (Number): số tiền giao dịch
- status (String): trạng thái giao dịch
- transactionDate (String): ngày giờ giao dịch

Ví dụ chuỗi JSON đầu vào (có cài cắm dữ liệu lỗi biên):
[
  {"id": "TXN001", "amount": 150000.0, "status": "SUCCESS", "transactionDate": "2026-06-15T10:30:00"},
  {"id": "", "amount": 200000.0, "status": "SUCCESS", "transactionDate": "2026-06-15T11:00:00"},
  {"id": "TXN003", "amount": "abc", "status": "FAILED", "transactionDate": "2026-06-15T12:00:00"},
  {"id": "TXN004", "amount": -50000.0, "status": "SUCCESS", "transactionDate": "2026-06-15T13:00:00"},
  {"id": "TXN005", "amount": 300000.0, "status": "PENDING", "transactionDate": "2026-06-15T14:00:00"},
  {"id": "TXN006", "amount": 75000.0, "status": "SUCCESS", "transactionDate": "invalid-date"},
  {"id": null, "amount": 500000.0, "status": "FAILED", "transactionDate": "2026-06-16T09:00:00"},
  {"id": "TXN008", "amount": 120000.0, "status": "SUCCESS", "transactionDate": "2026-06-16T10:30:00"}
]

[ĐẦU RA MONG MUỐN]
Trả về đối tượng List<TransactionDTO>, trong đó TransactionDTO là Java record gồm các trường: 
id (String), amount (double), status (String), localDateTime (LocalDateTime).

[RÀNG BUỘC KỸ THUẬT]
1. Sử dụng thư viện Jackson ObjectMapper của Spring Boot để parse JSON.
2. Kiểm duyệt dữ liệu biên:
   - Trường id: không được null hoặc rỗng.
   - Trường amount: phải là số và > 0.
   - Trường status: chỉ chấp nhận "SUCCESS" hoặc "FAILED".
   - Trường transactionDate: phải parse được sang LocalDateTime.
3. Nếu một dòng giao dịch không hợp lệ: bỏ qua dòng đó, ghi log cảnh báo (dùng SLF4J Logger), 
   KHÔNG được ném exception làm sập toàn bộ tiến trình.
4. Sử dụng Java 17, Spring Boot 3.x.

[YÊU CẦU DRY-RUN CoT]
Trước khi viết code, hãy thực hiện:
1. Trình bày luồng suy luận từng bước (Chain-of-Thought) để xử lý bài toán này.
2. Phác thảo thuật toán (pseudocode) cho class TransactionParser.
3. Dry-run qua từng phần tử JSON mẫu ở trên, chỉ ra phần tử nào hợp lệ, phần tử nào bị loại và lý do.
4. Sau đó mới xuất mã nguồn Java 17 hoàn chỉnh cho TransactionDTO record và class TransactionParser.
```

---

## Phần 3: Minh chứng chạy thực tế (AI Response Log)

> Dưới đây là toàn bộ nội dung phản hồi của AI sau khi nhận prompt ở Phần 2:

```
=== PHẢN HỒI CỦA AI ===

## Bước 1: Luồng suy luận từng bước (Chain-of-Thought)

Tôi sẽ phân tích bài toán theo các bước sau:

1. **Nhận chuỗi JSON thô** → Dùng Jackson ObjectMapper để deserialize thành danh sách các 
   JsonNode hoặc một class trung gian (RawTransaction).
2. **Duyệt từng phần tử** → Với mỗi phần tử, kiểm tra lần lượt các ràng buộc:
   - id != null && id không rỗng
   - amount phải là số (không phải text) và > 0
   - status phải là "SUCCESS" hoặc "FAILED"
   - transactionDate phải parse được sang LocalDateTime
3. **Nếu hợp lệ** → Chuyển đổi sang TransactionDTO và thêm vào danh sách kết quả.
4. **Nếu không hợp lệ** → Ghi log cảnh báo (WARN) với thông tin chi tiết dòng lỗi, bỏ qua 
   và tiếp tục xử lý các dòng tiếp theo.
5. **Trả về List<TransactionDTO>** chỉ chứa các giao dịch hợp lệ.

Điểm quan trọng: Tôi sẽ dùng Jackson JsonNode thay vì deserialize trực tiếp sang POJO, 
vì dữ liệu lỗi biên (amount là "abc") sẽ gây lỗi ngay khi parse nếu dùng POJO với kiểu double. 
JsonNode cho phép đọc từng trường một cách linh hoạt và kiểm tra kiểu dữ liệu trước khi ép kiểu.

---

## Bước 2: Phác thảo thuật toán (Pseudocode)

```
FUNCTION parseTransactions(rawJson: String) -> List<TransactionDTO>:
    
    IF rawJson is null OR blank:
        LOG warning "Input JSON is null or empty"
        RETURN empty list
    
    TRY:
        jsonArray = ObjectMapper.readTree(rawJson)  // Parse thành JsonNode
    CATCH JsonProcessingException:
        LOG error "Invalid JSON format"
        RETURN empty list
    
    validTransactions = new ArrayList()
    
    FOR EACH node IN jsonArray:
        TRY:
            // Bước 1: Kiểm tra id
            id = node.get("id")
            IF id is null OR id is empty string:
                LOG warn "Skipping: id is null or empty"
                CONTINUE
            
            // Bước 2: Kiểm tra amount
            amountNode = node.get("amount")
            IF amountNode is null OR NOT a number:
                LOG warn "Skipping [id]: amount is not a valid number"
                CONTINUE
            amount = amountNode.asDouble()
            IF amount <= 0:
                LOG warn "Skipping [id]: amount must be > 0, got [amount]"
                CONTINUE
            
            // Bước 3: Kiểm tra status
            status = node.get("status").asText()
            IF status NOT IN ("SUCCESS", "FAILED"):
                LOG warn "Skipping [id]: invalid status [status]"
                CONTINUE
            
            // Bước 4: Kiểm tra transactionDate
            TRY:
                dateTime = LocalDateTime.parse(dateStr)
            CATCH DateTimeParseException:
                LOG warn "Skipping [id]: invalid date format [dateStr]"
                CONTINUE
            
            // Tất cả hợp lệ → tạo DTO
            dto = new TransactionDTO(id, amount, status, dateTime)
            validTransactions.add(dto)
            
        CATCH Exception:
            LOG warn "Unexpected error processing node"
            CONTINUE
    
    RETURN validTransactions
```

---

## Bước 3: Dry-run qua dữ liệu mẫu

| # | id      | amount     | status    | transactionDate           | Kết quả   | Lý do                                      |
|---|---------|------------|-----------|---------------------------|-----------|---------------------------------------------|
| 1 | TXN001  | 150000.0   | SUCCESS   | 2026-06-15T10:30:00       | ✅ HỢP LỆ |                                             |
| 2 | ""      | 200000.0   | SUCCESS   | 2026-06-15T11:00:00       | ❌ LOẠI   | id rỗng                                    |
| 3 | TXN003  | "abc"      | FAILED    | 2026-06-15T12:00:00       | ❌ LOẠI   | amount là chuỗi chữ, không phải số          |
| 4 | TXN004  | -50000.0   | SUCCESS   | 2026-06-15T13:00:00       | ❌ LOẠI   | amount âm (phải > 0)                        |
| 5 | TXN005  | 300000.0   | PENDING   | 2026-06-15T14:00:00       | ❌ LOẠI   | status "PENDING" không hợp lệ               |
| 6 | TXN006  | 75000.0    | SUCCESS   | invalid-date              | ❌ LOẠI   | transactionDate không parse được             |
| 7 | null    | 500000.0   | FAILED    | 2026-06-16T09:00:00       | ❌ LOẠI   | id là null                                  |
| 8 | TXN008  | 120000.0   | SUCCESS   | 2026-06-16T10:30:00       | ✅ HỢP LỆ |                                             |

**Kết quả:** Chỉ có 2/8 giao dịch hợp lệ (TXN001 và TXN008) được đưa vào List<TransactionDTO>.

---

## Bước 4: Mã nguồn Java 17

### TransactionDTO.java

```java
package com.securebank.dto;

import java.time.LocalDateTime;

public record TransactionDTO(
    String id,
    double amount,
    String status,
    LocalDateTime localDateTime
) {}
```

### TransactionParser.java

```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.dto.TransactionDTO;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

@Component
public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final Set<String> VALID_STATUSES = Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Input JSON is null or empty. Returning empty list.");
            return validTransactions;
        }

        JsonNode rootNode;
        try {
            rootNode = objectMapper.readTree(rawJson);
        } catch (Exception e) {
            log.error("Failed to parse JSON input: {}", e.getMessage());
            return validTransactions;
        }

        if (!rootNode.isArray()) {
            log.error("JSON root is not an array. Returning empty list.");
            return validTransactions;
        }

        for (int i = 0; i < rootNode.size(); i++) {
            JsonNode node = rootNode.get(i);
            try {
                TransactionDTO dto = processNode(node, i);
                if (dto != null) {
                    validTransactions.add(dto);
                }
            } catch (Exception e) {
                log.warn("Row {}: Unexpected error - {}. Skipping.", i, e.getMessage());
            }
        }

        log.info("Parsing complete. Valid: {}/{}", validTransactions.size(), rootNode.size());
        return validTransactions;
    }

    private TransactionDTO processNode(JsonNode node, int rowIndex) {
        // 1. Validate id
        JsonNode idNode = node.get("id");
        if (idNode == null || idNode.isNull() || idNode.asText().isBlank()) {
            log.warn("Row {}: Skipping - id is null or empty.", rowIndex);
            return null;
        }
        String id = idNode.asText().trim();

        // 2. Validate amount
        JsonNode amountNode = node.get("amount");
        if (amountNode == null || amountNode.isNull() || !amountNode.isNumber()) {
            log.warn("Row {}: Skipping [{}] - amount is missing or not a number.", rowIndex, id);
            return null;
        }
        double amount = amountNode.asDouble();
        if (amount <= 0) {
            log.warn("Row {}: Skipping [{}] - amount must be > 0, got {}.", rowIndex, id, amount);
            return null;
        }

        // 3. Validate status
        JsonNode statusNode = node.get("status");
        if (statusNode == null || statusNode.isNull()) {
            log.warn("Row {}: Skipping [{}] - status is null.", rowIndex, id);
            return null;
        }
        String status = statusNode.asText().trim();
        if (!VALID_STATUSES.contains(status)) {
            log.warn("Row {}: Skipping [{}] - invalid status '{}'.", rowIndex, id, status);
            return null;
        }

        // 4. Validate transactionDate
        JsonNode dateNode = node.get("transactionDate");
        if (dateNode == null || dateNode.isNull() || dateNode.asText().isBlank()) {
            log.warn("Row {}: Skipping [{}] - transactionDate is null or empty.", rowIndex, id);
            return null;
        }
        LocalDateTime localDateTime;
        try {
            localDateTime = LocalDateTime.parse(dateNode.asText().trim());
        } catch (DateTimeParseException e) {
            log.warn("Row {}: Skipping [{}] - invalid date format '{}'.", 
                     rowIndex, id, dateNode.asText());
            return null;
        }

        return new TransactionDTO(id, amount, status, localDateTime);
    }
}
```

### Giải thích thiết kế:

1. **Dùng JsonNode thay vì POJO trung gian:** Vì dữ liệu lỗi biên có thể khiến deserialization 
   thất bại (ví dụ amount là "abc"), JsonNode cho phép kiểm tra kiểu dữ liệu linh hoạt trước 
   khi ép kiểu.

2. **Tách method processNode:** Giúp code dễ đọc, mỗi bước validate được tách rõ ràng, 
   return null sớm (fail-fast) khi phát hiện lỗi.

3. **Không throw exception:** Mọi dòng lỗi chỉ được log ở mức WARN và bỏ qua, đảm bảo 
   tiến trình đọc không bị gián đoạn.

4. **Dùng Set<String> cho VALID_STATUSES:** Tối ưu hiệu năng tra cứu O(1) và dễ mở rộng 
   khi cần thêm status mới.

=== KẾT THÚC PHẢN HỒI AI ===
```

---

*File: SS08_HW01_NguyenQuangHuy_PTIT022.md*
