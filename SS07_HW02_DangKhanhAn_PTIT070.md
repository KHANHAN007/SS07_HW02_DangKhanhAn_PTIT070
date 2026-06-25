Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)


BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi) (100 điểm)
Bối cảnh: Bạn đang chạy thử nghiệm lớp PaymentProcessor trong dự án Spring Boot và gặp lỗi sập chương trình kèm theo dấu vết lỗi (Stack Trace) hiển thị trên màn hình console.
Mã nguồn gây lỗi (Java):
import java.util.Map;

 

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

 

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException

        return amount * rate;

    }

}

 

Dấu vết lỗi xuất hiện ở Console (Stack Trace):Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null at PaymentProcessor.processPayment(PaymentProcessor.java:7) at Main.main(Main.java:8)
Prompt thô hiện tại: "Tôi bị lỗi NullPointerException ở PaymentProcessor, sửa hộ tôi."
Đề bài: Prompt thô trên quá ngắn, thiếu mã nguồn đầy đủ và Stack Trace, dễ khiến AI suy đoán lung tung và đề xuất cách sửa thiếu an toàn. Hãy tối ưu lại prompt này áp dụng cấu trúc 5 thành phần để:
Yêu cầu AI đóng vai trò là chuyên gia gỡ lỗi Java (Java Debugger).
Cung cấp ngữ cảnh là mã nguồn gây lỗi và Stack Trace thực tế.
Ràng buộc AI phải giải thích nguyên nhân gốc rễ (Root Cause) của lỗi và đề xuất cách sửa chữa an toàn nhất (khởi tạo map bằng ConcurrentHashMap) mà không phá vỡ tính bao đóng (Encapsulation) của OOP.
Yêu cầu đầu ra:	
Nội dung Prompt sau khi tối ưu.
Mã nguồn Java đã sửa hoàn chỉnh và giải thích lỗi do AI sinh ra (nằm trong khối code markdown).

