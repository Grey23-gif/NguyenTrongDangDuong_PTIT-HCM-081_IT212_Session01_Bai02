# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## 1. Nội dung Prompt sau khi tối ưu
```
Hãy giải thích ngắn gọn, rõ ràng các điều kiện rẽ nhánh (if-else) và ý nghĩa kết quả trả về của hàm Java `checkLevel` dưới đây:

public class MemberCheck {
    public static String checkLevel(int points) {
        if (points >= 1000) {
            return "VIP";
        }
        return "Standard";
    }
}
```

## 2. Đoạn phản hồi nhận được từ AI sau khi chạy thử
```text
Hàm `checkLevel` thực hiện kiểm tra hạng thành viên của khách hàng dựa trên số điểm tích lũy (`points`) với các logic rẽ nhánh như sau:

1. **Điều kiện rẽ nhánh (`points >= 1000`)**: Nếu điểm tích lũy của khách hàng lớn hơn hoặc bằng 1000, hàm sẽ ngay lập tức trả về chuỗi `"VIP"`, xác định đây là khách hàng hạng VIP.
2. **Trường hợp mặc định còn lại**: Nếu điểm tích lũy nhỏ hơn 1000, điều kiện trên không thỏa mãn, hàm bỏ qua khối `if` và trả về chuỗi `"Standard"`, xác định đây là khách hàng hạng tiêu chuẩn.
```
