# Tài nguyên quân cho Atlas

Khi render storyboard, Atlas tìm hình cho cảnh chiến đấu, vây thành và hành quân. Bộ Waterloo nằm trong thư mục 1815. Các hình bổ sung nằm trong generated cùng manifest.json. Ảnh gốc và tư thế được dùng lại ở lần dựng sau. Thư mục generated thuộc dự án để có thể đưa lên GitHub cùng mã nguồn.

Với tài nguyên thiếu, Atlas dùng mô tả và bằng chứng trong cảnh để chọn đối tượng, sau đó gọi trình tạo ảnh đã cấu hình. Bộ sinh có thể tạo lính, ngựa, pháo, xe tăng hoặc phương tiện phù hợp. Các ảnh mới, tư thế hành động và một biến thể bổ sung được đăng ký vào danh mục. Với phía rút lui đã xác định, Atlas tạo tư thế chạy riêng cho tài nguyên quân được sinh tự động. Chế độ offline chỉ dùng tài nguyên đã có.

Atlas phân biệt hành quân, bắn và cận chiến từ unit_action hoặc lời kể. Hình tự tạo có thể có một tư thế mỗi hành động. Tư thế chạy là một ảnh riêng, chưa phải hoạt ảnh chạy liên tục. Bộ Waterloo có tư thế chạy góc chéo cho bộ binh tuyến Pháp, Anh, Landwehr Phổ, kỵ binh giáp nặng Pháp, Scots Greys và pháo Pháp, Anh. Các binh chủng khác còn thiếu. Các biến thể do AI tạo độc lập cần kiểm tra tính nhất quán giữa tư thế. Không biến cung thành súng hoặc cho pháo dùng tư thế cận chiến. Luôn kiểm tra kết quả AI và tư liệu lịch sử trước khi phát hành.

Các trường tùy chọn trong storyboard gồm battle_scale với giá trị large, battle_casualties và battle_retreat với left, right hoặc both. Atlas nhận biết một số cách mô tả trận lớn. Với tổn thất và rút lui, Atlas chỉ lên kế hoạch khi lời kể có thông tin liên quan, lưu trích dẫn và phía tương ứng vào battle-effects.json của job. Nếu không đủ căn cứ, cảnh giữ trạng thái trung tính.

unit-assets-summary.json trong job ghi loại tài nguyên và tư thế đã có để dễ kiểm tra. Không tự commit hay push. Hình tạo tự động cần xác thực quân phục, phe, thời kỳ, hướng vũ khí, vị trí trên bản đồ và âm thanh. Những điểm này không thể được bảo đảm chỉ bằng việc sinh ảnh.

Mỗi cảnh chiến đấu có battle-plan.json trong job. Báo cáo ghi số hình ban đầu, số hình tổn thất, số hình rút lui và số còn lại của từng phía. Atlas dùng cùng các số này để dựng. Chúng là số hình minh họa trên màn hình, không phải ước lượng quân số thật.

Storyboard có thể tùy chọn troop_plan với các mục left và right, mỗi mục gồm present, casualties và retreat. Nếu không có số chi tiết, Atlas chọn số hình phù hợp mật độ và hiệu ứng được xác định trong cảnh. Nếu tổng số mất và rút vượt số hình, quá trình báo lỗi thay vì xuất kết quả mâu thuẫn.

Các cảnh chiến đấu liền nhau có cùng địa điểm, năm và đơn vị sẽ mang số hình còn lại sang cảnh tiếp theo. Nếu lời kể nêu tiếp viện hoặc storyboard ghi số ban đầu mới, Atlas lập lại số hình. Khi thay góc máy khiến sức chứa khung khác đi, số hình trên màn hình có thể được giới hạn theo sức chứa, không hàm ý quân số thực tế thay đổi.

Khi xuất qua CapCut, Atlas chuẩn bị tài nguyên và kế hoạch quân trước khi kiểm tra cảnh đã dựng. Ảnh quân, danh mục và kế hoạch thay đổi sẽ làm mới mã nhận diện cảnh để tránh dùng lại video cũ.
