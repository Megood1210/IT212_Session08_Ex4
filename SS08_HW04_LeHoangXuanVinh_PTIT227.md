1. Phác thảo các kịch bản kiểm thử biên cần thiết
A. TransactionParser
-Mục tiêu là bảo đảm parser không làm sập toàn bộ quá trình khi gặp dữ liệu lỗi và chỉ bỏ qua bản ghi không hợp lệ.
| Test case                        | Mục đích                | Kết quả mong đợi                                  |
| -------------------------------- | ----------------------- | ------------------------------------------------- |
| JSON = null                      | Kiểm tra đầu vào null   | Trả về List rỗng hoặc ném ngoại lệ theo thiết kế  |
| JSON = ""                        | Chuỗi rỗng              | Trả về List rỗng                                  |
| JSON sai cú pháp                 | ParserException         | Không làm crash chương trình, xử lý ngoại lệ đúng |
| amount âm                        | Kiểm tra validate       | Bỏ qua transaction                                |
| amount = 0                       | Giá trị biên            | Bỏ qua transaction                                |
| amount là "abc"                  | Sai kiểu dữ liệu        | Ghi log lỗi, bỏ qua                               |
| status không phải SUCCESS/FAILED | Validate enum           | Bỏ qua                                            |
| transactionDate sai định dạng    | Parse LocalDateTime lỗi | Bỏ qua                                            |
| JSON hợp lệ                      | Luồng thành công        | Trả về đúng List<TransactionDTO>                  |

B. LedgerBalanceCalculator
-Mục tiêu là xác minh logic lọc dữ liệu và tính tổng.
| Test case               | Mục đích         | Kết quả mong đợi        |
| ----------------------- | ---------------- | ----------------------- |
| List = null             | Null handling    | Trả về 0                |
| List rỗng               | Empty List       | Trả về 0                |
| List chứa Account null  | Null element     | Không NPE               |
| Balance âm              | Không cộng       | Tổng không thay đổi     |
| Balance = 0             | Giá trị biên     | Không cộng              |
| activeOnly=true         | Chỉ ACTIVE       | Chỉ cộng ACTIVE         |
| activeOnly=false        | Không lọc ACTIVE | Cộng mọi account hợp lệ |
| Branch khác             | Sai chi nhánh    | Không cộng              |
| Có nhiều Account hợp lệ | Happy Path       | Tổng chính xác          |

2. Prompt kiểm thử logic được thiết kế
"Role:Bạn là Senior QA Engineer nhiều năm kinh nghiệm về Java Testing, JUnit 5 và Mockito.
Goal:
Viết bộ Unit Test hoàn chỉnh cho hai class:
- TransactionParser
- LedgerBalanceCalculator

Context:

Dự án sử dụng:

- Java 17
- JUnit 5
- Mockito

Yêu cầu sử dụng:

- @ExtendWith(MockitoExtension.class)
- @Mock
- @InjectMocks
- Assertions
- Parameterized Test nếu phù hợp

Test Cases

1. TransactionParser

Kiểm thử đầy đủ:

- JSON null
- JSON rỗng
- JSON sai cú pháp
- amount âm
- amount bằng 0
- amount là chuỗi "abc"
- status không hợp lệ
- transactionDate sai định dạng
- JSON hợp lệ

Nếu parser được thiết kế bỏ qua record lỗi thì test phải xác nhận số record còn lại.

2. LedgerBalanceCalculator

Kiểm thử:
- List<Account> null
- List rỗng
- List chứa Account null
- balance âm
- balance bằng 0
- branch không khớp
- activeOnly=true
- activeOnly=false
- nhiều account hợp lệ

Xác nhận tổng balance được tính đúng.

Constraints

- Không sửa mã nguồn production
- Chỉ sinh test class
- Code phải biên dịch được
- Có chú thích tiếng Việt
- Tuân thủ AAA Pattern (Arrange – Act – Assert)

Output Format

1. Giải thích chiến lược kiểm thử

2. Danh sách các test case

3. Mã nguồn TransactionParserTest.java

4. Mã nguồn LedgerBalanceCalculatorTest.java"
3. Minh chứng chạy thực tế (ví dụ text log)
-TransactionParserTest
@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @InjectMocks
    private TransactionParser parser;

    @Test
    void shouldReturnEmptyListWhenJsonIsNull() {
        List<TransactionDTO> result = parser.parse(null);

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnEmptyListWhenJsonIsEmpty() {
        List<TransactionDTO> result = parser.parse("");

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldIgnoreNegativeAmount() {

        String json = """
        [
          {
            "id":"T01",
            "amount":-100,
            "status":"SUCCESS",
            "transactionDate":"2026-01-01T10:00:00"
          }
        ]
        """;

        List<TransactionDTO> result = parser.parse(json);

        assertEquals(0, result.size());
    }

    @Test
    void shouldIgnoreInvalidStatus() {

        String json = """
        [
          {
            "id":"T01",
            "amount":100,
            "status":"UNKNOWN",
            "transactionDate":"2026-01-01T10:00:00"
          }
        ]
        """;

        List<TransactionDTO> result = parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldParseValidJson() {

        String json = """
        [
          {
            "id":"T01",
            "amount":500,
            "status":"SUCCESS",
            "transactionDate":"2026-01-01T10:00:00"
          }
        ]
        """;

        List<TransactionDTO> result = parser.parse(json);

        assertEquals(1, result.size());
    }
}
