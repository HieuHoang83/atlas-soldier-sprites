# Bộ quân Waterloo 1815

manifest.json là danh mục các mẫu. Mỗi đơn vị có mã, phe, binh chủng, năm và đường dẫn ảnh cho bốn góc nhìn. atlas_motion.py đọc đường dẫn từ danh mục này.

Góc oblique ưu tiên cho cảnh đối đầu trên bản đồ. Hình gốc hướng sang phải, Atlas lật hình cho bên đối diện. Góc high dùng khi đội quân phải quay theo hướng di chuyển trên bản đồ. Góc rear dành cho phía sau và side giữ tương thích với hình cũ.

Cờ được Atlas vẽ riêng. Với góc chéo, cờ nằm dọc theo cạnh dài đội hình. Với góc cao, cờ đi theo hướng đội hình. Số trong formations là số hình minh họa trong mỗi cụm, không phải quân số lịch sử.

Thứ tự 12 phần tử của units là hợp đồng dữ liệu với C++, lần lượt bốn binh chủng của Pháp, Anh và Phổ. Không đổi thứ tự hoặc thêm phần tử nếu chưa cập nhật bộ đóng gói và C++. Formations mô tả kích thước hiện do C++ quy định, sửa JSON không tự thay đổi C++.

Khi dựng, chọn mẫu theo năm, phe và binh chủng, kiểm tra góc, hướng mặt, cờ và vị trí trên bản đồ. Mẫu chỉ bao phủ Waterloo 1815. Hình AI cần kiểm tra đồng phục và cờ trước khi coi là chính xác lịch sử.

Hai mẫu bộ binh tuyến Pháp và Anh có bốn tư thế góc chéo march, aim, fire và reload. Atlas dùng chuỗi này khi hai bên được chọn là bộ binh tuyến và cảnh có unit_action là fire hoặc lời thuyết minh mô tả việc bắn. Các mẫu khác hiện dùng tư thế sẵn có.

Hai mẫu bộ binh tuyến Pháp và Anh đều có hai biến thể nhân vật. Mỗi biến thể có đủ bốn tư thế. Atlas giữ nguyên biến thể của mỗi vị trí khi chuyển tư thế.

Kỵ binh giáp nặng Pháp, Scots Greys, pháo Pháp và pháo Anh có bốn tư thế góc chéo. Với kỵ binh, các khóa aim, fire, reload lần lượt là chuẩn bị, vung kiếm, thu kiếm. Ảnh vẫn chuyển theo khung tĩnh và cần kiểm tra đồng phục lịch sử.

Bộ binh tuyến Pháp, Anh và Landwehr Phổ có tư thế chạy và cận chiến góc chéo. Kỵ binh giáp nặng Pháp, Scots Greys và pháo Pháp, Anh cũng có tư thế rút lui. Landwehr có tư thế bắn tạo qua Codex và được chỉnh nền trong suốt. Các tư thế là ảnh minh họa, chưa phải hoạt ảnh khớp liên tục; cần kiểm tra đồng phục và vũ khí theo nguồn lịch sử trước khi phát hành.
