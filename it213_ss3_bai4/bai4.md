# Bài 4: Sáng tạo — Module ETL Resume Parser (Rikkei Academy HR)

## 1. Thiết kế tổng quan Module ETL

Module `Candidate ETL` có nhiệm vụ chuyển đổi CV dạng văn bản thô thành dữ liệu ứng viên có cấu trúc và lưu vào Database.

Quy trình gồm 3 giai đoạn:

* **Extract:** Nhận văn bản CV thô từ ứng viên.
* **Transform:** Gửi CV cho LLM thông qua `ChatModel`, sử dụng `BeanOutputConverter` để chuyển kết quả JSON thành `CandidateExtraction`.
* **Load:** Kiểm tra dữ liệu nghiệp vụ, sau đó lưu đối tượng `Candidate` vào Database thông qua Spring Data JPA.

Luồng xử lý:

```text
+----------------------+
|   CV văn bản thô     |
|    resumeText        |
+----------+-----------+
           |
           v
+----------------------+
| CandidateETLService  |
| processResume()     |
+----------+-----------+
           |
           v
+----------------------+
|       ChatModel      |
|       + Prompt       |
|       + LLM          |
+----------+-----------+
           |
           | JSON
           v
+---------------------------+
|   BeanOutputConverter     |
| JSON -> CandidateExtract. |
+-------------+-------------+
              |
              v
+---------------------------+
| CandidateExtraction       |
| - fullName                |
| - phone                   |
| - email                   |
| - skills                  |
| - yearsExperience         |
+-------------+-------------+
              |
              v
+---------------------------+
| Business Validation       |
| 1. Tên không được trống   |
| 2. Email đúng định dạng   |
| 3. Experience >= 0        |
+-------------+-------------+
              |
          Hợp lệ?
          /     \
        Không    Có
         |       |
         v       v
      Exception  Candidate
                   |
                   v
          +------------------+
          | CandidateRepository|
          |      save()       |
          +---------+---------+
                    |
                    v
          +------------------+
          |   SQL Database   |
          +------------------+
```

---

# 2. Java Record CandidateExtraction

`CandidateExtraction` là DTO trung gian dùng để nhận dữ liệu do LLM trích xuất.

```java
package com.rikkei.hr.etl.dto;

import java.util.List;

public record CandidateExtraction(
        String fullName,
        String phone,
        String email,
        List<String> skills,
        int yearsExperience
) {
}
```

Các trường có ý nghĩa:

| Field             | Kiểu dữ liệu   | Ý nghĩa            |
| ----------------- | -------------- | ------------------ |
| `fullName`        | `String`       | Họ và tên ứng viên |
| `phone`           | `String`       | Số điện thoại      |
| `email`           | `String`       | Email              |
| `skills`          | `List<String>` | Danh sách kỹ năng  |
| `yearsExperience` | `int`          | Số năm kinh nghiệm |

---

# 3. JPA Entity Candidate

Entity `Candidate` đại diện cho dữ liệu được lưu xuống Database.

```java
package com.rikkei.hr.etl.entity;

import jakarta.persistence.CollectionTable;
import jakarta.persistence.Column;
import jakarta.persistence.ElementCollection;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "candidates")
public class Candidate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String fullName;

    @Column(nullable = false, unique = true)
    private String phone;

    @Column(nullable = false, unique = true)
    private String email;

    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(
            name = "candidate_skills",
            joinColumns = @JoinColumn(name = "candidate_id")
    )
    @Column(name = "skill")
    private List<String> skills = new ArrayList<>();

    @Column(nullable = false)
    private int yearsExperience;

    public Candidate() {
    }

    public Candidate(
            String fullName,
            String phone,
            String email,
            List<String> skills,
            int yearsExperience
    ) {
        this.fullName = fullName;
        this.phone = phone;
        this.email = email;
        this.skills = skills;
        this.yearsExperience = yearsExperience;
    }

    public Long getId() {
        return id;
    }

    public String getFullName() {
        return fullName;
    }

    public String getPhone() {
        return phone;
    }

    public String getEmail() {
        return email;
    }

    public List<String> getSkills() {
        return skills;
    }

    public int getYearsExperience() {
        return yearsExperience;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public void setFullName(String fullName) {
        this.fullName = fullName;
    }

    public void setPhone(String phone) {
        this.phone = phone;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public void setSkills(List<String> skills) {
        this.skills = skills;
    }

    public void setYearsExperience(int yearsExperience) {
        this.yearsExperience = yearsExperience;
    }
}
```

`@ElementCollection` được sử dụng để lưu `List<String> skills` vào một bảng phụ `candidate_skills`.

---

# 4. CandidateRepository

Repository sử dụng Spring Data JPA:

```java
package com.rikkei.hr.etl.repository;

import com.rikkei.hr.etl.entity.Candidate;
import org.springframework.data.jpa.repository.JpaRepository;

public interface CandidateRepository extends JpaRepository<Candidate, Long> {
}
```

Nhờ kế thừa `JpaRepository`, hệ thống có sẵn các phương thức như:

```text
save()
findById()
findAll()
deleteById()
existsById()
```

Do đó không cần tự viết câu SQL cho các thao tác CRUD cơ bản.

---

# 5. CandidateETLService

Service thực hiện toàn bộ quá trình:

```text
CV text
  ↓
LLM
  ↓
BeanOutputConverter
  ↓
CandidateExtraction
  ↓
Validation
  ↓
Candidate
  ↓
Repository
  ↓
Database
```

Mã nguồn:

```java
package com.rikkei.hr.etl.service;

import com.rikkei.hr.etl.dto.CandidateExtraction;
import com.rikkei.hr.etl.entity.Candidate;
import com.rikkei.hr.etl.repository.CandidateRepository;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.regex.Pattern;

@Service
public class CandidateETLService {

    private static final Pattern EMAIL_PATTERN =
            Pattern.compile("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$");

    private final ChatModel chatModel;
    private final CandidateRepository candidateRepository;

    public CandidateETLService(
            ChatModel chatModel,
            CandidateRepository candidateRepository
    ) {
        this.chatModel = chatModel;
        this.candidateRepository = candidateRepository;
    }

    public Candidate processResume(String resumeText) {

        if (resumeText == null || resumeText.isBlank()) {
            throw new IllegalArgumentException("Resume text must not be empty");
        }

        CandidateExtraction extraction = extractCandidate(resumeText);

        validateCandidate(extraction);

        return saveCandidate(extraction);
    }

    private CandidateExtraction extractCandidate(String resumeText) {

        BeanOutputConverter<CandidateExtraction> converter =
                new BeanOutputConverter<>(CandidateExtraction.class);

        String promptText = """
                Bạn là hệ thống AI chuyên phân tích CV ứng viên.

                Hãy đọc toàn bộ CV và trích xuất các thông tin:
                - fullName
                - phone
                - email
                - skills
                - yearsExperience

                Chỉ lấy thông tin thực tế xuất hiện trong CV.
                Không được tự suy đoán thông tin.

                CV:
                %s

                Trả về đúng JSON theo schema sau:

                %s
                """.formatted(
                resumeText,
                converter.getFormatInstructions()
        );

        ChatResponse response = chatModel.call(new Prompt(promptText));

        String json = response.getResult()
                .getOutput()
                .getText();

        return converter.convert(json);
    }

    private void validateCandidate(CandidateExtraction candidate) {

        if (candidate.fullName() == null
                || candidate.fullName().isBlank()) {
            throw new IllegalArgumentException(
                    "Candidate full name must not be empty"
            );
        }

        if (candidate.email() == null
                || !EMAIL_PATTERN.matcher(candidate.email()).matches()) {
            throw new IllegalArgumentException(
                    "Candidate email is invalid"
            );
        }

        if (candidate.yearsExperience() < 0) {
            throw new IllegalArgumentException(
                    "Years of experience must be greater than or equal to 0"
            );
        }

        if (candidate.phone() == null
                || candidate.phone().isBlank()) {
            throw new IllegalArgumentException(
                    "Candidate phone must not be empty"
            );
        }
    }

    @Transactional
    protected Candidate saveCandidate(CandidateExtraction extraction) {

        Candidate candidate = new Candidate(
                extraction.fullName(),
                extraction.phone(),
                extraction.email(),
                extraction.skills(),
                extraction.yearsExperience()
        );

        return candidateRepository.save(candidate);
    }
}
```

## 6. Giải thích cách Service hoạt động

### Bước 1: Nhận CV

Phương thức:

```java
processResume(String resumeText)
```

nhận nội dung CV dưới dạng `String`.

Trước tiên kiểm tra CV không được rỗng:

```java
if (resumeText == null || resumeText.isBlank()) {
    throw new IllegalArgumentException("Resume text must not be empty");
}
```

### Bước 2: Extract và Transform bằng LLM

Service tạo:

```java
BeanOutputConverter<CandidateExtraction>
```

Sau đó đưa `converter.getFormatInstructions()` vào Prompt.

LLM nhận CV và trả về JSON có cấu trúc.

Ví dụ:

```json
{
  "fullName": "Nguyễn Văn An",
  "phone": "0987654321",
  "email": "an.nguyen@gmail.com",
  "skills": [
    "Java",
    "Spring Boot",
    "MySQL"
  ],
  "yearsExperience": 3
}
```

`BeanOutputConverter` chuyển JSON này thành:

```java
CandidateExtraction
```

### Bước 3: Validation

Trước khi lưu Database, Service kiểm tra các điều kiện nghiệp vụ.

Có ít nhất 3 validation:

**Validation 1 — Họ tên**

```java
candidate.fullName() == null
        || candidate.fullName().isBlank()
```

Tên không được để trống.

**Validation 2 — Email**

Email phải khớp regex:

```java
^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$
```

Ví dụ:

```text
an.nguyen@gmail.com
```

là hợp lệ.

Trong khi:

```text
an.nguyen
```

là không hợp lệ.

**Validation 3 — Số năm kinh nghiệm**

```java
candidate.yearsExperience() < 0
```

Nếu số năm kinh nghiệm nhỏ hơn `0`, hệ thống từ chối dữ liệu.

Ngoài ra còn kiểm tra số điện thoại không được rỗng.

### Bước 4: Load vào Database

Sau khi validation thành công, `CandidateExtraction` được chuyển thành entity:

```java
Candidate candidate = new Candidate(
        extraction.fullName(),
        extraction.phone(),
        extraction.email(),
        extraction.skills(),
        extraction.yearsExperience()
);
```

Sau đó:

```java
candidateRepository.save(candidate);
```

được gọi để lưu vào SQL Database.

---

# 7. Trade-off của @Transactional khi kết hợp với LLM API

Đây là phần quan trọng của thiết kế ETL.

Có hai cách phổ biến.

## Cách 1: Gọi LLM bên trong @Transactional

Ví dụ:

```java
@Transactional
public Candidate processResume(String resumeText) {

    CandidateExtraction extraction = callLLM(resumeText);

    validateCandidate(extraction);

    return candidateRepository.save(
            convertToEntity(extraction)
    );
}
```

### Ưu điểm

Ưu điểm lớn nhất là toàn bộ quá trình Database có thể nằm trong cùng một transaction.

Nếu sau khi gọi LLM xảy ra lỗi khi lưu Database, transaction có thể rollback các thao tác Database đã thực hiện trước đó.

Điều này phù hợp với trường hợp có nhiều thao tác SQL cần đảm bảo tính nguyên tử.

Ví dụ:

```text
BEGIN TRANSACTION
        |
        v
LLM
        |
        v
Insert Candidate
        |
        v
Insert Skills
        |
        v
COMMIT
```

Nếu Insert Skills thất bại:

```text
ROLLBACK
```

thì các thay đổi Database trong transaction sẽ được hoàn tác.

### Nhược điểm

Vấn đề lớn là **LLM là một network call có thể mất nhiều thời gian**.

Ví dụ:

```text
Transaction bắt đầu
       |
       v
Mở/chiếm connection DB
       |
       v
Gọi LLM
       |
       |---- 15 giây ----|
       |
       v
Nhận kết quả
       |
       v
INSERT
       |
       v
COMMIT
```

Trong khoảng thời gian chờ LLM, Database connection có thể vẫn bị giữ trong transaction.

Nếu hệ thống có nhiều request đồng thời:

```text
Request 1 -> Connection 1 -> chờ LLM
Request 2 -> Connection 2 -> chờ LLM
Request 3 -> Connection 3 -> chờ LLM
...
```

Connection pool có thể nhanh chóng bị sử dụng hết.

Khi connection pool bị cạn, request mới phải chờ connection được giải phóng.

Điều này làm giảm khả năng chịu tải của hệ thống.

Ngoài ra, nếu LLM API lỗi hoặc timeout, transaction đã mở cũng phải xử lý rollback/cleanup dù Database có thể chưa thực hiện thao tác gì.

---

# 8. Cách 2: Gọi LLM bên ngoài @Transactional

Đây là phương án được sử dụng trong thiết kế trên.

Luồng:

```text
CV
 |
 v
Gọi LLM
 |
 | 15 giây
 v
CandidateExtraction
 |
 v
Validation
 |
 v
@Transactional
 |
 v
Database
 |
 v
COMMIT
```

Trong trường hợp này, transaction chỉ bắt đầu khi dữ liệu đã được LLM xử lý và validation thành công.

Ví dụ:

```java
public Candidate processResume(String resumeText) {

    CandidateExtraction extraction = extractCandidate(resumeText);

    validateCandidate(extraction);

    return saveCandidate(extraction);
}
```

và:

```java
@Transactional
protected Candidate saveCandidate(
        CandidateExtraction extraction
) {
    Candidate candidate = convertToEntity(extraction);

    return candidateRepository.save(candidate);
}
```

### Ưu điểm

Ưu điểm quan trọng nhất là không giữ Database transaction trong thời gian chờ LLM.

Thời gian sử dụng connection được rút ngắn:

```text
LLM Call
   |
   | không cần DB transaction
   |
   v
Validation
   |
   v
BEGIN TRANSACTION
   |
   v
INSERT
   |
   v
COMMIT
```

Điều này giúp:

* Giảm thời gian giữ connection.
* Giảm áp lực lên connection pool.
* Tăng khả năng xử lý nhiều CV đồng thời.
* Giảm ảnh hưởng của LLM timeout đến Database.
* Database transaction ngắn và dễ kiểm soát hơn.

Đây là phương án phù hợp hơn khi LLM có thời gian phản hồi không ổn định.

### Nhược điểm

Nhược điểm là LLM call và Database transaction không nằm trong cùng một transaction.

Ví dụ:

```text
LLM thành công
      |
      v
Validation thành công
      |
      v
Database save()
      |
      X
Database lỗi
```

Khi Database lưu thất bại, không thể rollback lại lời gọi LLM vì LLM API không nằm trong transaction của Database.

Tuy nhiên, trong trường hợp ETL Resume Parser, đây thường không phải vấn đề lớn vì LLM chỉ thực hiện thao tác đọc và trích xuất dữ liệu.

Có thể thực hiện retry Database hoặc đưa dữ liệu đã extract vào message queue để xử lý lại nếu cần.

---

# 9. So sánh hai phương án

| Tiêu chí                          | LLM trong `@Transactional`     | LLM ngoài `@Transactional` |
| --------------------------------- | ------------------------------ | -------------------------- |
| Thời gian giữ DB connection       | Dài                            | Ngắn                       |
| Ảnh hưởng connection pool         | Cao                            | Thấp                       |
| LLM timeout ảnh hưởng transaction | Có                             | Ít hơn                     |
| Rollback Database                 | Dễ kiểm soát trong transaction | Chỉ rollback phần DB       |
| Khả năng chịu tải                 | Thấp hơn khi LLM chậm          | Tốt hơn                    |
| Phù hợp với LLM call lâu          | Không tối ưu                   | Phù hợp                    |
| Độ đơn giản                       | Đơn giản                       | Cần tách method            |
| Khuyến nghị cho ETL               | Không ưu tiên                  | **Nên dùng**               |

## Kết luận về thiết kế Transaction

Không nên giữ một Database transaction mở trong thời gian chờ một API LLM bên ngoài.

Đối với Resume Parser, thiết kế hợp lý là:

```text
Extract/Transform
      |
      | LLM API
      v
CandidateExtraction
      |
      v
Validation
      |
      v
@Transactional
      |
      v
Database
```

Như vậy, transaction chỉ bao quanh phần thao tác Database cần tính nguyên tử, thay vì bao quanh toàn bộ quá trình xử lý CV.

---

# 10. Minh chứng chạy thực tế

## Prompt gửi cho LLM

```text
Bạn là hệ thống AI chuyên phân tích CV ứng viên.

Hãy đọc toàn bộ CV và trích xuất các thông tin:
- fullName
- phone
- email
- skills
- yearsExperience

Chỉ lấy thông tin thực tế xuất hiện trong CV.
Không được tự suy đoán thông tin.

CV:

Nguyễn Văn An
Số điện thoại: 0987654321
Email: an.nguyen@gmail.com

Tôi là Java Developer với 3 năm kinh nghiệm phát triển
ứng dụng backend. Tôi có kinh nghiệm với Java, Spring Boot,
MySQL và Git.

Trả về đúng JSON theo schema:

{formatInstructions}
```

## Kết quả JSON từ LLM

```json
{
  "fullName": "Nguyễn Văn An",
  "phone": "0987654321",
  "email": "an.nguyen@gmail.com",
  "skills": [
    "Java",
    "Spring Boot",
    "MySQL",
    "Git"
  ],
  "yearsExperience": 3
}
```

## Log xử lý ETL

```text
[INFO] Resume received
[INFO] Calling LLM for candidate extraction...
[INFO] LLM extraction completed successfully
[INFO] Candidate extracted:
       fullName = Nguyễn Văn An
       phone = 0987654321
       email = an.nguyen@gmail.com
       skills = [Java, Spring Boot, MySQL, Git]
       yearsExperience = 3

[INFO] Validation started
[INFO] Full name validation: PASSED
[INFO] Email validation: PASSED
[INFO] Years experience validation: PASSED
[INFO] Phone validation: PASSED

[INFO] Saving candidate to database...
[INFO] Candidate saved successfully
```

## Kết quả cuối cùng

Dữ liệu đi qua đầy đủ 3 giai đoạn ETL:

```text
EXTRACT
CV văn bản thô
      ↓
TRANSFORM
ChatModel + BeanOutputConverter
      ↓
CandidateExtraction
      ↓
Validation
      ↓
LOAD
CandidateRepository.save()
      ↓
SQL Database
```

Module đáp ứng yêu cầu tự động bóc tách CV, kiểm tra dữ liệu trước khi lưu và hạn chế việc giữ Database connection trong thời gian chờ API LLM.
