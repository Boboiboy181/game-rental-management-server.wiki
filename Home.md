# **Welcome to our project !!! 😁**
# ***Video game Rental Management System***
## **1. Giới thiệu**
### **1.1. Mục đích**
* Xây dựng một ứng dụng quản lý cho cửa hàng cho thuê game ps4
* Áp dụng các kiến thức đã học được trong môn học
### **1.2. Thành viên**
* Đoàn Văn Anh Hiển - 21520227
* Đào Gia Hải - 21520806
* Hoàng Minh Hưng - 21520877
* Trần Khôi Nguyên - 21521207

## **2. Chức năng cho ứng dụng quản lý.**
### **User story:**
* Với tư cách là chủ cửa hàng, tôi muốn theo dõi thông tin khách hàng, thông tin sản phẩm, cũng như các sản phẩm đang được cho thuê để tiện theo dõi và quản lý
* Với tư cách là chủ cửa hàng, tôi muốn có thể dễ dàng tính toán hóa đơn, xử lý các phát sinh trong việc mượn trả
* Với tư cách là chủ cửa hàng, tôi muốn xem và quản lý số điểm đổi thưởng của khách hàng sau mỗi lần mua và từ đó có thể đưa ra các voucher hợp lý
* Với tư cách là chủ cửa hàng, tôi muốn cửa hàng của tôi có gói thuê theo tháng, khi mà người dùng đăng ký theo gói đó, thì khi mà người dùng đăng ký gói thuê đó, họ có thể thuê các game có trong gói thuê đó
* Với tư cách là chủ cửa hàng, tôi muốn xem các báo cáo doanh thu hàng tháng, xem thống kê khách hàng, xem thống kê về game được thuê nhiều nhất
### **Màn hình chức năng**
* **Chức năng đăng nhập của admin:**
  *  1 biểu mẫu để đăng nhập vào ứng dụng
* **Chức năng quản lý khách hàng: thêm, xóa, sửa, tìm kiếm**
  * Biểu mẫu khách hàng: tên, sđt, địa chỉ
* **Chức năng quản lý sản phẩm: thêm, xóa, sửa, tìm kiếm**
  * Biểu mẫu sản phẩm: tên, số lượng, giá thuê, mã sản phẩm (hệ thống sẽ tự động tạo)
* **Chức năng mượn/trả:**
  * Xem danh sách game đang được thuê
  * Biểu mẫu xem được thông tin đặt trước nếu có: cus_id, game_id, ngày đặt trước
  * Biểu mẫu mượn, trả board game: cus_id, game_id, số lượng, retal_date, return_date, game_status(đã trả chưa). (Có thể gộp hai cái lại)
  * Biểu mẫu tính phí mượn board game: cus_id, game_id, rental_date, return_date, số ngày trễ, price, payment_status. 
    * Ở đây sẽ có xử lý logic, nếu trả chậm so với ngày phải trả thì phạt. Sẽ có một nút là thanh toán, thanh toán khi nhận hay là sau. Giá sản phẩm cũng sẽ được xử lý logic, phụ thuộc vào ngày mượn và trả và tình trạng sản phẩm đó
* **Chức năng thuê theo tháng:** khách hàng đăng ký gói thuê này, có thể mượn các game theo số lượng nhất định của cửa hàng đưa ra
* **Chức năng tích điểm, và sử dụng điểm để đổi thưởng**
* **Chức năng báo cáo:** báo cáo doanh thu theo tháng, báo cáo game nào được yêu thích,...
* **Chức năng quản lý người dùng:** cụ thể là các người dùng có thể dùng app quản lý này (Optional)

## **3. Chức năng cho ứng dụng người dùng.**
### **User story:**
* Với tư cách là khách hàng, tôi muốn có thể đặt trước các sản phẩm để tiện cho việc thuê
* Với tư cách là khách hàng, tôi muốn xem các sản phẩm đang có của cửa hàng
* Với tư cách là khách hàng, tôi muốn xem mô tả cụ thể về sản phẩm và giá tiền thuê của đĩa game ứng với số ngày thuê
* Với tư cách là khách hàng, tôi muốn đặt trước sản phẩm để tôi có thể tới và thuê sau
* Với tư cách khách hàng, tôi muốn xem lịch sử giao dịch và điểm thưởng tích lũy của tôi

### **Màn hình chức năng**
* Trang chủ: show ra board game / game ps4
* Đăng nhập / đăng ký, sửa đổi thông tin người dùng
* Giỏ hàng và đặt trước
* Xem sản phẩm cụ thể: mô tả, tình trạng, số lượng
* Xem lịch sử giao dịch của khách hàng 
* Xem tích lũy điểm thưởng
* Xem phần nội quy khi thuê sản phẩm tại cửa hàng

