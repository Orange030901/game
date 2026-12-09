# Nguồn tham khảo và ghi công

Dự án Đế Chế là game nguyên bản. Các nguồn dưới đây chỉ dùng để tham khảo luồng gameplay, kiến trúc thể loại và dữ liệu địa lý; dự án không sao chép mã nguồn, hình ảnh, âm thanh hoặc tài sản độc quyền của Age of History 3 hay game khác.

## Tham khảo cơ chế grand strategy

1. **Age of History 3 – How to Play Age of History 3: Full Tutorial**  
   https://www.youtube.com/watch?v=Ur_1Rvt0BWM  
   Các mốc tham khảo: 00:07 ngân sách; 02:27 quân đội; 04:35 công nghệ; 07:01 tuyên chiến; 08:28 quốc gia/cố vấn; 10:16 chính phủ; 15:06 luật; 15:44 công trình; 18:57 kinh tế tỉnh; 20:35 chế độ bản đồ; 21:42 tiến trình chiến tranh/hòa ước; 23:28 ngoại giao.

2. **Video do chủ dự án cung cấp**  
   https://youtu.be/HtwhhLKEvmQ  
   Đây là tham chiếu video mục tiêu do chủ dự án gửi. Nội dung video chưa được trích xuất đầy đủ trong môi trường hiện tại; cần rà soát lại từng tab và thao tác cụ thể khi có phụ đề hoặc bản video có thể đọc trực tiếp.

3. **Open-Doctrines**  
   https://github.com/Pr1nted/Open-Doctrines  
   Tham khảo ở cấp khái niệm về bản đồ tỉnh, kinh tế, công nghệ, quan hệ, nhiều chế độ bản đồ, lưu lượt chơi và kiến trúc multiplayer. Không sao chép code hoặc art.

## Dữ liệu và thư viện bản đồ

4. **Natural Earth / world-atlas**  
   https://github.com/topojson/world-atlas  
   Bản đồ quốc gia ở 'countries-50m.json' được tải qua jsDelivr. World-atlas phân phối dữ liệu địa lý Natural Earth; Natural Earth công bố dữ liệu địa lý của họ thuộc phạm vi public domain.  
   Natural Earth: https://www.naturalearthdata.com/

5. **geoBoundaries API**  
   https://www.geoboundaries.org/api  
   API dùng để tra metadata và tải ranh giới hành chính ADM1 theo quốc gia, theo yêu cầu. App ưu tiên 'simplifiedGeometryGeoJSON' để giảm dung lượng tải. Mỗi lớp có thể mang năm dữ liệu và điều kiện giấy phép riêng; phải giữ và kiểm tra metadata nguồn khi mở rộng.

6. **D3.js**  
   https://d3js.org/  
   Dùng để chiếu bản đồ địa lý lên SVG, vẽ ranh giới, gắn tương tác chọn quốc gia/tỉnh và điều khiển zoom.

## Ghi chú riêng về Việt Nam

- Metadata geoBoundaries cho 'VNM/ADM1' hiện trả về 'boundaryYearRepresented = 2008', 'admUnitCount = 64'; không dùng lớp này để khẳng định địa giới hiện hành.
- UN OCHA / Humanitarian Data Exchange có bộ **Viet Nam Subnational Administrative Boundaries**, 34 tỉnh, ranh giới tạo ngày 01/07/2025 và được rà soát ngày 25/09/2025:  
  https://data.humdata.org/dataset/cod-ab-vnm  
  Bộ dữ liệu này cần được tải, kiểm tra giấy phép/attribution và tối ưu hóa trước khi tích hợp thành lớp bản đồ mặc định.
- Tài liệu mô tả dữ liệu: https://geodiscovery.uwm.edu/catalog/hdx-3cb544a9-9d04-4f54-94e2-93230efd8ceb

## Lưu ý dữ liệu mô phỏng

Các chỉ số GDP, dân số, công nghiệp, quân lực, tài nguyên, giá cổ phiếu và giá crypto khởi tạo trong game là số liệu giả lập phục vụ cân bằng gameplay. Không được xem là dữ liệu thống kê, dữ liệu thị trường hoặc lời khuyên đầu tư.
