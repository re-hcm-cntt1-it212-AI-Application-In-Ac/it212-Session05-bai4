# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

## Câu hỏi

(Bản gốc do người dùng cung cấp)

## Trả lời

### Đáp án lựa chọn

**Phương án B**

### Phân tích

Phương án B là lựa chọn tối ưu vì đáp ứng đầy đủ các nguyên tắc học kiến
thức kỹ thuật nâng cao.

1.  Level-based Explanation

-   Giải thích theo hai cấp độ: người mới và Senior Developer.
-   Sử dụng phép ẩn dụ giúp dễ hình dung trước khi đi vào thuật ngữ
    chuyên môn.

2.  Comparative Analysis

-   So sánh AOP và OOP bằng bảng giúp hiểu khi nào nên sử dụng mỗi mô
    hình.
-   Làm rõ khái niệm Cross-cutting Concerns.

3.  Practical Examples

-   Cung cấp ví dụ Spring Boot ngắn gọn.
-   Có chú thích tiếng Việt.
-   Minh họa @Aspect, @Before và @After để áp dụng ngay vào dự án.

Prompt cũng xác định rõ vai trò AI, mục tiêu, cấu trúc đầu ra và phạm vi
kiến thức, giúp giảm khả năng AI trả lời lan man.

### Loại trừ phương án A

-   Quá ngắn.
-   Không có giải thích theo nhiều cấp độ.
-   Không có so sánh AOP và OOP.
-   Dễ khiến AI chỉ trả lời khái niệm và ví dụ đơn giản.

### Loại trừ phương án C

-   Tập trung viết code ngay.
-   Không giải thích bản chất AOP.
-   Không có so sánh với OOP.
-   Không phù hợp mục tiêu học kiến thức.

## Mã nguồn Java

``` java
@Aspect
@Component
@Slf4j
public class LoggingAspect {

    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceMethods() {
    }

    @Before("serviceMethods()")
    public void before(JoinPoint joinPoint) {
        log.info("Start: {}", joinPoint.getSignature().getName());
    }

    @After("serviceMethods()")
    public void after(JoinPoint joinPoint) {
        log.info("Finish: {}", joinPoint.getSignature().getName());
    }
}
```
