# BÀI TẬP 03: Sinh mã nguồn API Spring Boot từ tài liệu SRS (SS12)

## PHẦN 1: FILE TEXT CHỨA PROMPT SINH CODE (TƯƠNG ĐƯƠNG FILE 01)

### Lượt Prompt (Mega-Prompt) thiết kế API Spring Boot
```text
[Vai trò] Hãy đóng vai trò là một Senior Backend Developer chuyên về Java Spring Boot.
[Bối cảnh] Tài liệu SRS cho hệ thống eKYC của ABC Bank đã được phê duyệt. Đội ngũ Backend cần xây dựng nhanh API endpoint cho chức năng "Đăng ký mở tài khoản cơ bản".
[Yêu cầu Input/Output]
- Input (Request): `fullName` (Bắt buộc), `phone` (Bắt buộc), `email` (Định dạng email), `citizenId` (CCCD phải đúng định dạng 12 chữ số).
- Output (Response): `accountId`, `accountNumber`, `status` (PENDING/ACTIVE).
[Nhiệm vụ] 
1. Cấu trúc dự án: Sinh đầy đủ các class theo chuẩn MVC bao gồm: `Entity`, `DTO` (Request/Response), `Repository`, `Service` (Interface & Impl), và `Controller`.
2. Chất lượng Code: 
   - Phải có JavaDoc giải thích các class/method.
   - Thêm comment tiếng Việt trong các đoạn logic xử lý để dễ bảo trì.
   - Áp dụng triệt để Data Validation (`@NotBlank`, `@Email`, `@Pattern` cho định dạng `citizenId`).
3. Sơ đồ kiến trúc: Sinh một đoạn mã `mermaid` mô tả luồng kiến trúc hệ thống (Architecture Diagram) đi từ Client -> Controller -> Service -> Repository -> Database.
[Định dạng] Trình bày toàn bộ mã nguồn và sơ đồ Mermaid trong các khối code block chuyên nghiệp.
```

---

## PHẦN 2: MÃ NGUỒN SPRING BOOT & SƠ ĐỒ (TƯƠNG ĐƯƠNG FILE 02)

### 1. Sơ đồ kiến trúc hệ thống (Architecture Diagram)

```mermaid
sequenceDiagram
    participant C as Client (Mobile App)
    participant Ctrl as AccountController
    participant Svc as AccountService
    participant Repo as AccountRepository
    participant DB as Database

    C->>Ctrl: POST /api/v1/accounts/register (Request DTO)
    activate Ctrl
    Ctrl->>Ctrl: Validate Data (@Valid)
    alt Validation Failed
        Ctrl-->>C: 400 Bad Request (Error Details)
    else Validation Passed
        Ctrl->>Svc: registerAccount(Request DTO)
        activate Svc
        Svc->>Svc: Xử lý nghiệp vụ (Sinh Số TK, Trạng thái)
        Svc->>Repo: save(Account Entity)
        activate Repo
        Repo->>DB: INSERT INTO accounts
        activate DB
        DB-->>Repo: Saved successfully
        deactivate DB
        Repo-->>Svc: Saved Account Entity
        deactivate Repo
        Svc-->>Ctrl: Response DTO
        deactivate Svc
        Ctrl-->>C: 201 Created (Response DTO)
    end
    deactivate Ctrl
```

---

### 2. Mã nguồn API Spring Boot (Source Code)

#### 2.1. Entity Class (`Account.java`)
```java
package com.abcbank.ekyc.entity;

import jakarta.persistence.*;
import lombok.*;

/**
 * Entity đại diện cho bảng 'accounts' trong cơ sở dữ liệu.
 * Lưu trữ thông tin tài khoản cơ bản của khách hàng.
 */
@Entity
@Table(name = "accounts")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String fullName;

    @Column(nullable = false, unique = true)
    private String phone;

    @Column(unique = true)
    private String email;

    @Column(nullable = false, unique = true, length = 12)
    private String citizenId;

    @Column(nullable = false, unique = true)
    private String accountNumber;

    @Column(nullable = false)
    private String status; // Trạng thái: PENDING, ACTIVE
}
```

#### 2.2. DTO Classes (`AccountRegistrationRequest.java` & `AccountRegistrationResponse.java`)
```java
package com.abcbank.ekyc.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import lombok.Data;

/**
 * DTO nhận dữ liệu yêu cầu đăng ký mở tài khoản từ Client.
 * Chứa các validation ràng buộc dữ liệu đầu vào.
 */
@Data
public class AccountRegistrationRequest {

    @NotBlank(message = "Họ và tên không được để trống")
    private String fullName;

    @NotBlank(message = "Số điện thoại không được để trống")
    @Pattern(regexp = "^(0[3|5|7|8|9])+([0-9]{8})$", message = "Số điện thoại không đúng định dạng")
    private String phone;

    @Email(message = "Email không đúng định dạng")
    private String email;

    @NotBlank(message = "Số CCCD không được để trống")
    @Pattern(regexp = "^[0-9]{12}$", message = "Số CCCD phải bao gồm đúng 12 chữ số")
    private String citizenId;
}
```

```java
package com.abcbank.ekyc.dto;

import lombok.Builder;
import lombok.Data;

/**
 * DTO trả về kết quả sau khi đăng ký tài khoản thành công.
 */
@Data
@Builder
public class AccountRegistrationResponse {
    private Long accountId;
    private String accountNumber;
    private String status;
}
```

#### 2.3. Repository Interface (`AccountRepository.java`)
```java
package com.abcbank.ekyc.repository;

import com.abcbank.ekyc.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

/**
 * Repository giao tiếp với Database cho Entity Account.
 */
@Repository
public interface AccountRepository extends JpaRepository<Account, Long> {
    // Có thể bổ sung các hàm query custom như existsByCitizenId(String citizenId) ở đây
}
```

#### 2.4. Service Interface & Implementation (`AccountService.java` & `AccountServiceImpl.java`)
```java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;

/**
 * Interface định nghĩa các nghiệp vụ liên quan đến Tài khoản.
 */
public interface AccountService {
    AccountRegistrationResponse registerAccount(AccountRegistrationRequest request);
}
```

```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Random;

/**
 * Implementation của AccountService xử lý logic nghiệp vụ đăng ký mở tài khoản.
 */
@Service
@RequiredArgsConstructor
@Slf4j
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        log.info("Bắt đầu xử lý đăng ký tài khoản cho CCCD: {}", request.getCitizenId());

        // 1. Khởi tạo đối tượng Entity từ DTO
        Account account = Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(generateAccountNumber()) // Sinh số tài khoản ngẫu nhiên
                .status("PENDING") // Trạng thái ban đầu là PENDING chờ eKYC duyệt
                .build();

        // 2. Lưu vào cơ sở dữ liệu
        Account savedAccount = accountRepository.save(account);
        log.info("Lưu tài khoản thành công. Account ID: {}", savedAccount.getId());

        // 3. Trả về kết quả thông qua DTO
        return AccountRegistrationResponse.builder()
                .accountId(savedAccount.getId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .build();
    }

    /**
     * Hàm private hỗ trợ sinh số tài khoản ngẫu nhiên (10 chữ số).
     * Bắt đầu bằng đầu số "88".
     */
    private String generateAccountNumber() {
        Random random = new Random();
        int randomNumber = 10000000 + random.nextInt(90000000); // Sinh số 8 chữ số
        return "88" + randomNumber;
    }
}
```

#### 2.5. Controller Class (`AccountController.java`)
```java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * REST Controller tiếp nhận các yêu cầu liên quan đến quản lý tài khoản.
 */
@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    /**
     * API Đăng ký mở tài khoản cơ bản.
     * 
     * @param request Payload chứa thông tin khách hàng (đã được Validate)
     * @return Thông tin tài khoản vừa khởi tạo kèm HTTP Status 201 Created
     */
    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> register(
            @Valid @RequestBody AccountRegistrationRequest request) {
        
        // Gọi Service xử lý nghiệp vụ
        AccountRegistrationResponse response = accountService.registerAccount(request);
        
        // Trả về kết quả cho Client
        return new ResponseEntity<>(response, HttpStatus.CREATED);
    }
}
```

---

## PHẦN 3: HƯỚNG DẪN NỘP ẢNH CHỤP MÀN HÌNH (FILE 03)
Sinh viên sử dụng đoạn Mega-Prompt ở **Phần 1**, dán vào ChatGPT / Gemini / Antigravity để chạy thực tế. 
*Mẹo ép AI sửa code:* Tiếp tục nhập prompt "Hãy sửa lại logic trong AccountServiceImpl: Nếu citizenId đã tồn tại trong database, ném ra ngoại lệ DuplicateCitizenIdException" và chụp lại đoạn hội thoại AI sửa code để minh chứng "quá trình ép AI sửa code/thêm tính năng".
