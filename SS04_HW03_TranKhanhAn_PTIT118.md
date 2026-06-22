# BÀI TẬP VỀ NHÀ: SESSION 4 - BÀI 3
**Họ và tên:** Trần Khánh An  
**Mã sinh viên:** PTIT118  
**Tên file:** SS04_HW03_TranKhanhAn_PTIT118.md

---

## 1. PHÂN TÍCH LÝ DO PROMPT THÔ DỄ BỎ SÓT LỖI

Khi sử dụng một prompt chung chung như *"Mã này bị lỗi gì?"*, AI rất dễ bỏ sót lỗi logic (semantic bug) vì các lý do sau:

* **Mã nguồn hoàn toàn đúng cú pháp (Syntax):** Đoạn code Java trên biên dịch (compile) thành công 100%, không vi phạm quy tắc kiểu dữ liệu hay thiếu dấu câu. Nếu không có ngữ cảnh rủi ro, AI thường ưu tiên kiểm tra lỗi cú pháp trước, thấy "sạch" là sẽ kết luận code ổn định.
* **Thiếu ca kiểm thử (Test Case) đối chiếu:** AI không biết mục tiêu kỳ vọng của bạn là gì. Việc hai phần tử bằng nhau `arr[i] == arr[j]` hoàn toàn là một biểu thức logic hợp lệ trong lập trình. Khi không cung cấp đầu vào (Input) và đầu ra mong đợi (Expected Output), AI không có cơ sở để "chạy thử" (dry-run) trong não bộ và phát hiện ra sự bất thường của kết quả.

---

## 2. NỘI DUNG PROMPT TỐI ƯU (Áp dụng 5 thành phần cốt lõi)

```text
[Role] Hãy đóng vai trò là một Chuyên gia Kiểm toán Mã nguồn (Code Auditor) chuyên nghiệp.

[Goal] Nhiệm vụ của bạn là giải thích nguyên nhân gây ra lỗi logic trong đoạn code dưới đây và tiến hành sửa lỗi, đồng thời tối ưu hóa thuật toán.

[Context] Đoạn code Java này được viết để tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên. Tuy nhiên, nó đang bị lỗi logic lặp. Cụ thể: Khi tôi đưa vào ca kiểm thử là một mảng hoàn toàn không có phần tử trùng lặp `arr = {1, 2, 3, 4}`, hàm vẫn trả về kết quả là `1` thay vì `null`.
Mã nguồn:
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}

[Constraint] 
1. Chỉ ra chính xác dòng code gây ra lỗi logic khiến hàm luôn trả về phần tử đầu tiên.
2. Viết lại mã nguồn hoàn chỉnh để sửa lỗi này. BẮT BUỘC phải sử dụng cấu trúc dữ liệu `HashSet` để nâng cao hiệu năng, giảm độ phức tạp thuật toán từ O(N^2) xuống O(N).
3. Đảm bảo có xử lý trường hợp mảng đầu vào bị null.

[Format] Trình bày nhận xét phân tích và mã nguồn Java đã tối ưu trong khối markdown code.
```

---

## 3. PHẢN HỒI TỪ AI DỰA TRÊN PROMPT TỐI ƯU

```markdown
Chào bạn, với tư cách là một Code Auditor, tôi đã rà soát đoạn mã nguồn của bạn và phát hiện ra vấn đề.

### 1. Phân tích nguyên nhân lỗi logic
Lỗi xảy ra ở dòng khởi tạo của vòng lặp bên trong: `for (int j = i; j < arr.length; j++)`. 
Vì `j` bắt đầu bằng `i`, nên ở ngay vòng lặp đầu tiên (khi `i = 0` và `j = 0`), câu lệnh điều kiện `if (arr[0] == arr[0])` sẽ được thực thi. Rõ ràng một phần tử luôn bằng chính nó, do đó biểu thức này trả về `true` ngay lập tức, và hàm `return arr[0];` (tức là số `1` trong ca kiểm thử của bạn) kết thúc toàn bộ chương trình mà chưa kịp kiểm tra bất kỳ phần tử nào khác.

Để sửa lỗi bằng cách dùng 2 vòng lặp, `j` phải bắt đầu từ `i + 1`. Tuy nhiên, cách đó có độ phức tạp là O(N^2), rất chậm với mảng lớn. Dưới đây là giải pháp tối ưu sử dụng `HashSet`.

### 2. Mã nguồn tối ưu bằng HashSet (Độ phức tạp O(N))
Bằng cách sử dụng `HashSet`, chúng ta chỉ cần duyệt qua mảng đúng 1 lần (O(N)). Thao tác tìm kiếm `contains` và thêm `add` trong HashSet có độ phức tạp trung bình là O(1), giúp tăng tốc độ đáng kể.

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {
    
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra trường hợp biên: mảng null hoặc rỗng
        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seenNumbers = new HashSet<>();

        // Duyệt qua từng phần tử trong mảng
        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong HashSet, đây chính là số trùng lặp đầu tiên
            if (seenNumbers.contains(num)) {
                return num;
            }
            // Nếu chưa có, thêm phần tử vào HashSet để kiểm tra cho các bước sau
            seenNumbers.add(num);
        }

        // Trả về null nếu duyệt hết mảng mà không tìm thấy phần tử trùng
        return null;
    }
}
```
```
