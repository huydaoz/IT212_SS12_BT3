# SS12 - BÀI TẬP 03: Sinh mã nguồn API Spring Boot (Prompt + Code Snippets)

## File 01: Prompt sinh code (dùng cho Antigravity)
Bạn đóng vai Senior Backend Developer có kinh nghiệm Java/Spring Boot. Dựa vào SRS eKYC (registration minimal), sinh mã Java theo cấu trúc MVC cho endpoint đăng ký mở tài khoản cơ bản.
- Input (Request): fullName, phone, email, citizenId
- Output (Response): accountId, accountNumber, status (PENDING/ACTIVE)
  Yêu cầu:
- Sinh đầy đủ Entity, DTO (Request/Response), Repository, Service (interface + impl), Controller
- JavaDoc cho class/method, comment tiếng Việt trong logic
- Áp dụng validation: @NotBlank, @Email, custom citizenId 12 số
- Bonus: Mermaid architecture diagram

---

## File 02: Mã nguồn (tóm tắt)

### Entity: CustomerAccount.java
```java
/**
 * Entity lưu thông tin tài khoản khách hàng
 */
@Entity
public class CustomerAccount {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String fullName;
    private String phone;
    private String email;
    private String citizenId;
    private String accountNumber; // sinh tự động
    private String status; // PENDING or ACTIVE
    // getters/setters
}
```

### DTO: RegisterRequest.java
```java
public class RegisterRequest {
    @NotBlank
    private String fullName;
    @NotBlank
    private String phone;
    @Email
    private String email;
    @NotBlank
    @Pattern(regexp = "\\\\n\\d{12}", message = "citizenId phải là 12 chữ số")
    private String citizenId;
    // getters/setters
}
```

### DTO: RegisterResponse.java
```java
public class RegisterResponse {
    private Long accountId;
    private String accountNumber;
    private String status;
    // constructor/getters
}
```

### Repository: CustomerAccountRepository.java
```java
public interface CustomerAccountRepository extends JpaRepository<CustomerAccount, Long> {
    boolean existsByCitizenId(String citizenId);
}
```

### Service: AccountService.java
```java
public interface AccountService {
    RegisterResponse register(RegisterRequest req);
}
```

### Service Impl: AccountServiceImpl.java
```java
@Service
public class AccountServiceImpl implements AccountService {
    private final CustomerAccountRepository repo;
    public AccountServiceImpl(CustomerAccountRepository repo) { this.repo = repo; }

    /**
     * Xử lý đăng ký tài khoản cơ bản
     */
    @Override
    public RegisterResponse register(RegisterRequest req) {
        // Kiểm tra duplicate
        if (repo.existsByCitizenId(req.getCitizenId())) {
            throw new IllegalArgumentException("CitizenId đã tồn tại");
        }
        CustomerAccount acc = new CustomerAccount();
        acc.setFullName(req.getFullName());
        acc.setPhone(req.getPhone());
        acc.setEmail(req.getEmail());
        acc.setCitizenId(req.getCitizenId());
        acc.setStatus("PENDING");
        // Sinh accountNumber đơn giản
        acc.setAccountNumber("AC" + System.currentTimeMillis());
        CustomerAccount saved = repo.save(acc);
        return new RegisterResponse(saved.getId(), saved.getAccountNumber(), saved.getStatus());
    }
}
```

### Controller: AccountController.java
```java
@RestController
@RequestMapping("/api/accounts")
public class AccountController {
    private final AccountService accountService;
    public AccountController(AccountService accountService) { this.accountService = accountService; }

    @PostMapping("/register")
    public ResponseEntity<RegisterResponse> register(@Valid @RequestBody RegisterRequest req) {
        RegisterResponse resp = accountService.register(req);
        return ResponseEntity.status(HttpStatus.CREATED).body(resp);
    }
}
```

### Architecture (Mermaid)
```mermaid
flowchart LR
  Client -->|HTTP| Controller
  Controller --> Service
  Service --> Repository
  Service --> OCR[OCR Service]
  Service --> Face[FaceMatch Service]
  Repository --> DB[(Database)]
```

*Ghi chú:* Đây là bản tóm tắt code; khi áp dụng thực tế cần bổ sung exception handlers, DTO mapping, unit/integration tests và security.
