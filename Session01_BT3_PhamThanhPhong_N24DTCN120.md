# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Prompt mới được thiết kế

```text
Hàm Java calculateVAT dưới đây dùng để tính thuế VAT (10%) cho hóa đơn sản phẩm. Tuy nhiên, hàm này đang gặp lỗi logic khi nhận giá trị hóa đơn đầu vào nhỏ hơn hoặc bằng 0 (amount <= 0). 

Hãy giúp tôi sửa lỗi logic này bằng cách kiểm tra điều kiện đầu vào của tham số `amount`: nếu `amount <= 0` thì ném ra ngoại lệ `IllegalArgumentException` kèm thông báo lỗi phù hợp. Hãy cung cấp mã nguồn Java hoàn chỉnh sau khi đã được chỉnh sửa.

Mã nguồn lỗi:
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```

---

## 2. Đoạn phản hồi và mã nguồn Java đã được AI sửa đổi

### Phản hồi từ AI:
> Để xử lý lỗi logic khi số tiền hóa đơn (`amount`) nhỏ hơn hoặc bằng 0, chúng ta cần bổ sung bước kiểm tra điều kiện (validation) ở ngay đầu hàm `calculateVAT`. Nếu điều kiện này bị vi phạm, chương trình sẽ ném ra ngoại lệ `IllegalArgumentException` để chặn các giá trị đầu vào không hợp lệ trước khi thực hiện tính toán.
>
> Dưới đây là mã nguồn Java hoàn chỉnh sau khi sửa lỗi:

### Mã nguồn Java sau khi sửa đổi:
```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        // Kiểm tra điều kiện đầu vào: giá trị hóa đơn phải lớn hơn 0
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn (amount) phải lớn hơn 0.");
        }
        
        return amount * 0.1;
    }

}
```
