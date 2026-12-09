# Đế Chế — Grand Strategy

Game chiến lược theo lượt, chạy trên GitHub Pages. Đây là dự án độc lập lấy cảm hứng từ thể loại grand strategy; không dùng lại mã nguồn, hình ảnh hoặc tài sản độc quyền của Age of History 3.

## Chạy game

- Repository: https://github.com/Orange030901/game
- Mở **Settings → Pages**.
- Chọn **Deploy from a branch**, branch **main**, folder **/(root)**, rồi Save.
- URL dự kiến: https://orange030901.github.io/game/

## Bản đồ

- Bản đồ chính trị thế giới dạng vector SVG, lấy hình học quốc gia từ Natural Earth qua gói world-atlas.
- Có thể chọn quốc gia, phóng to/thu nhỏ, kéo bản đồ và chuyển chế độ chính trị / kinh tế / dân số / quân đội / ổn định. Chế độ mặc định là bản đồ chính trị, với bảng màu lãnh thổ riêng và nhãn quốc gia tự thưa/dày theo mức zoom.
- Khi chọn quốc gia, game tải ranh giới hành chính cấp 1 từ geoBoundaries theo yêu cầu, thay vì tải toàn bộ dữ liệu tỉnh thế giới cùng lúc.
- Năm dữ liệu ranh giới được lấy từ metadata của nguồn và hiển thị trên màn hình. Năm dữ liệu, cách chia đơn vị hành chính và giấy phép thay đổi theo từng nước.
- Ví dụ: lớp geoBoundaries VNM/ADM1 hiện được trả về với dữ liệu gốc năm 2008 và 64 đơn vị; nó không đại diện cho cơ cấu 34 tỉnh/thành có hiệu lực từ 01/07/2025. Bản đồ quốc gia vẫn hiển thị, nhưng lớp tỉnh này cần được thay bằng dữ liệu 2025 đã kiểm tra giấy phép trước khi dùng như địa giới hiện hành.

## Hệ thống đang có

- **Kinh tế:** ngân khố, thuế, vay/trả nợ, duy trì quân đội, ngân sách nghiên cứu và đầu tư.
- **Quân đội:** nhân lực, lục quân, quân đồn trú tại tỉnh, tuyển quân, tướng và di chuyển quân giữa tỉnh đã tải.
- **Công nghệ:** các nhánh công nghiệp, hậu cần, bộ binh, pháo binh, hàng không, hải quân, y tế và ngoại giao.
- **Ngoại giao:** quan hệ, cải thiện quan hệ, hiệp định thương mại, liên minh, không xâm lược và tuyên chiến.
- **Chính phủ:** ổn định, thay đổi chính thể, bầu cử và cố vấn.
- **Luật & chính sách:** thuế, nghĩa vụ quân sự, thương mại và truyền thông.
- **Công trình:** nhà máy, công sự, cảng, đại học, trung tâm tuyển quân và bệnh viện.
- **Tỉnh:** dân số, công nghiệp, tài nguyên, phòng thủ, quân đồn trú và xây dựng.
- **Chiến tranh & hòa ước:** tiến độ chiến tranh, tấn công tỉnh và đàm phán.
- **Thị trường mô phỏng:** 10 nhóm tài sản lấy cảm hứng từ VN-Index, S&P 500, NASDAQ, Bitcoin, năng lượng, quốc phòng, vận tải, ngân hàng, lương thực và kim loại quý. Có tâm lý thị trường, rủi ro địa chính trị, chu kỳ kinh tế, biến động từng lượt và đồ thị lịch sử nội bộ. Chiến tranh, bầu cử, cấm vận, hòa bình, bùng nổ và khủng hoảng tạo tác động khác nhau; cú sốc giảm dần qua các lượt.
- **Lưu game:** tự lưu trong localStorage của trình duyệt.
- **Giftcode:** có hộp nhập mã quà tặng trong thanh trên; mỗi mã được giới hạn một lần trên trình duyệt hiện tại và phần thưởng được cộng vào các tài nguyên số của chiến dịch.
- **Điện thoại:** bố cục một cột, bản đồ co theo chiều cao màn hình, thanh tab cuộn ngang, nút điều khiển lớn hơn để chạm và hỗ trợ thao tác kéo/phóng to bằng cảm ứng. Bảng thông tin nằm dưới bản đồ để tránh che khuất vùng chơi.

## Giới hạn cần biết

- Các con số dân số, GDP, quân lực, tài nguyên và tình hình kinh tế khởi tạo hiện là **tham số cân bằng trong game**, không phải dữ liệu thống kê chính thức.
- Thị trường dùng **luật mô phỏng riêng của game**. Tên VN-Index, S&P 500, NASDAQ và Bitcoin chỉ là tham chiếu về loại tài sản; giá và biến động không bám theo thị trường hiện tại, không cần API báo giá, và không tự động đọc tin tức thật.
- Ranh giới cấp 1 chỉ xuất hiện khi nguồn cung cấp dữ liệu cho quốc gia được chọn. Chất lượng, năm dữ liệu và giấy phép từng lớp khác nhau; app hiển thị năm metadata khi tải được.
- Chưa có multiplayer đồng bộ máy chủ, tài khoản, AI chiến lược hoàn chỉnh, bản đồ lịch sử theo từng năm, hải chiến/không chiến chi tiết hoặc giao dịch tài sản thật.
- Các thư viện bản đồ và bộ dữ liệu được tải từ CDN; game cần kết nối internet để tải bản đồ.

## Nguồn tham khảo

Xem [SOURCES.md](./SOURCES.md) để biết tutorial gameplay, tài liệu kỹ thuật, dữ liệu bản đồ và ghi chú giấy phép.
