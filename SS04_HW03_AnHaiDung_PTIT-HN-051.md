1. Phân tích lý do prompt thô dễ bỏ sót lỗiĐúng cú pháp: Đoạn code hoàn toàn hợp lệ về mặt cú pháp (Syntax), không gây ra bất kỳ lỗi biên dịch (Compile error) hay cảnh báo nào từ IDE.AI bị đánh lừa bởi logic tổng quan: Khi nhận prompt chung chung như "Mã này bị lỗi gì?", AI thường chỉ quét nhanh cấu trúc. Về mặt lý thuyết, thuật toán duyệt hai vòng lặp lồng nhau để tìm trùng lặp là đúng hướng, khiến AI dễ chủ quan bỏ qua lỗi logic biên ($j = i$ thay vì $j = i + 1$).2. Nội dung Prompt tối ưu mới thiết kếHãy đóng vai trò là một chuyên gia kiểm toán mã nguồn (Code Auditor). Tôi có một đoạn code Java tìm phần tử trùng lặp đầu tiên trong mảng nhưng đang bị lỗi logic.Ví dụ với ca kiểm thử (Test case): đầu vào là mảng {1, 2, 3, 4} (không có phần tử trùng), nhưng kết quả hàm trả về vẫn là 1.Mã nguồn lỗi:Javapublic class DuplicateFinder {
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
Nhiệm vụ của bạn là hãy sửa lại mã nguồn trên bằng cách sử dụng cấu trúc dữ liệu HashSet nhằm tối ưu hóa hiệu năng, giảm độ phức tạp thuật toán từ O(N2) xuống O(N). Trình bày mã nguồn mới hoàn chỉnh trong khối code markdown.3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSetJavaimport java.util.HashSet;

public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra điều kiện biên nếu mảng rỗng hoặc null
        if (arr == null || arr.length == 0) {
            return null;
        }
        
        // Sử dụng HashSet để lưu trữ các phần tử đã duyệt qua với độ phức tạp O(1) khi tìm kiếm
        HashSet<Integer> seenNumbers = new HashSet<>();
        
        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong Set, đây chính là phần tử trùng lặp đầu tiên
            if (seenNumbers.contains(num)) {
                return num;
            }
            // Nếu chưa có thì thêm phần tử vào Set
            seenNumbers.add(num);
        }
        
        // Trả về null nếu đi hết mảng mà không tìm thấy phần tử trùng lặp
        return null;
    }
}