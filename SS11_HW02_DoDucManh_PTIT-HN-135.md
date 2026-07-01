## 1. Phân tích lỗ hổng của Prompt cũ

**Prompt cũ:**

> *"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"*

**Lỗ hổng:**

* **Thiếu Vai trò (Role):**

  * Không yêu cầu AI đóng vai Senior Java Developer hoặc Software Maintainer, nên chất lượng phân tích phụ thuộc vào mặc định của mô hình.

* **Thiếu Mục tiêu (Task):**

  * Chỉ yêu cầu "giải thích" và "thêm comment", không yêu cầu:

    * phân tích logic nghiệp vụ,
    * đặt lại ý nghĩa biến,
    * sinh Javadoc chuẩn,
    * giải thích thuật toán.

* **Thiếu Ngữ cảnh (Context):**

  * Không cung cấp bối cảnh đây là hệ thống E-commerce.
  * AI không biết đây là hàm tính chiết khấu nên dễ diễn giải sai nghiệp vụ.

* **Thiếu Ràng buộc (Constraints):**

  * Không yêu cầu:

    * map biến nghiệp vụ (`b=1 → Silver`, `b=2 → Gold`, `c → Voucher Freeship`);
    * giữ nguyên logic;
    * không refactor;
    * chỉ bổ sung comment.

* **Thiếu Định dạng đầu ra (Output Format):**

  * AI có thể trả về:

    * giải thích dài dòng,
    * xen kẽ văn bản và code,
    * không có Javadoc,
    * comment không theo chuẩn.

**Kết luận:** Prompt cũ quá chung chung nên AI dễ suy diễn, tạo ra kết quả thiếu chính xác và không phù hợp với ngôn ngữ nghiệp vụ của dự án.

---

## 2. Prompt tối ưu (đầy đủ 5 thành phần)

````text
Đóng vai Senior Java Developer và Software Maintenance Expert có nhiều kinh nghiệm bảo trì hệ thống E-commerce.

Nhiệm vụ:
Phân tích đoạn mã Java được cung cấp, dịch ngược logic nghiệp vụ, giải thích mục đích của hàm và bổ sung tài liệu kỹ thuật để phục vụ bảo trì lâu dài.

Ngữ cảnh:
Đây là hàm tính toán chiết khấu trong hệ thống thương mại điện tử. Đoạn mã được viết bởi một lập trình viên cũ đã nghỉ việc. Hiện tại đội phát triển cần hiểu chính xác nghiệp vụ trước khi thực hiện bảo trì nhằm tránh Regression Bug.

Ràng buộc:
- Không được thay đổi logic của chương trình.
- Không được đổi tên hàm hoặc tên biến.
- Map các biến nghiệp vụ như sau:
  - b = 1 → Khách hàng Silver
  - b = 2 → Khách hàng Gold
  - c → Voucher Freeship
- Giải thích rõ ý nghĩa của từng điều kiện if/else.
- Sinh đầy đủ Javadoc chuẩn cho hàm.
- Thêm comment inline cho các đoạn logic phức tạp.
- Giải thích giá trị trả về của hàm.
- Sử dụng thuật ngữ nghiệp vụ E-commerce.
- Không thêm logic mới.

Định dạng đầu ra:
1. Giải thích ngắn gọn chức năng của hàm.
2. Bảng ánh xạ các biến sang nghiệp vụ.
3. Mã nguồn Java hoàn chỉnh có Javadoc và comment inline.
4. Không giải thích ngoài các mục trên.

Đoạn mã cần phân tích:

```java
public double cD(double a,int b,boolean c){
    double d=0;
    if(b==1){
        d=a*0.05;
    }else if(b==2){
        d=a*0.1;
    }
    if(c){
        d+=20;
    }
    return d;
}
```
````

---

## 3. Kết quả đầu ra của AI

```java
/**
 * Tính tổng giá trị ưu đãi dành cho khách hàng trước khi thanh toán.
 *
 * <p>Quy tắc nghiệp vụ:
 * <ul>
 *     <li>b = 1: Khách hàng Silver được giảm 5% giá trị đơn hàng.</li>
 *     <li>b = 2: Khách hàng Gold được giảm 10% giá trị đơn hàng.</li>
 *     <li>Nếu c = true: Khách hàng có Voucher Freeship được cộng thêm ưu đãi cố định 20.</li>
 * </ul>
 *
 * <p>Lưu ý:
 * Hàm chỉ tính toán giá trị ưu đãi, không thay đổi tổng tiền đơn hàng.
 *
 * @param a Giá trị đơn hàng.
 * @param b Loại khách hàng.
 *          1 = Silver
 *          2 = Gold
 * @param c Có sử dụng Voucher Freeship hay không.
 * @return Tổng giá trị ưu đãi áp dụng cho đơn hàng.
 */
public double cD(double a, int b, boolean c) {

    // Biến lưu tổng giá trị ưu đãi.
    double d = 0;

    // Nếu khách hàng thuộc hạng Silver
    if (b == 1) {
        // Giảm giá 5% trên tổng giá trị đơn hàng.
        d = a * 0.05;

    // Nếu khách hàng thuộc hạng Gold
    } else if (b == 2) {
        // Giảm giá 10% trên tổng giá trị đơn hàng.
        d = a * 0.10;
    }

    // Nếu khách hàng có Voucher Freeship
    if (c) {
        // Cộng thêm ưu đãi cố định 20 vào tổng giá trị ưu đãi.
        d += 20;
    }

    // Trả về tổng giá trị ưu đãi cuối cùng.
    return d;
}
```

### Giải thích chức năng

Hàm `cD()` dùng để **tính tổng giá trị ưu đãi** cho đơn hàng trong hệ thống thương mại điện tử. Giá trị ưu đãi bao gồm:

* Chiết khấu theo hạng khách hàng (Silver hoặc Gold).
* Giá trị cộng thêm nếu khách hàng sử dụng **Voucher Freeship**.

### Bảng ánh xạ biến

| Biến    | Ý nghĩa nghiệp vụ             |
| ------- | ----------------------------- |
| `a`     | Giá trị đơn hàng              |
| `b = 1` | Khách hàng Silver             |
| `b = 2` | Khách hàng Gold               |
| `c`     | Có sử dụng Voucher Freeship   |
| `d`     | Tổng giá trị ưu đãi được tính |
