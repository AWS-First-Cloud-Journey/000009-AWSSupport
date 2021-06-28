+++
title = "Quản lý Yêu cầu Hỗ trợ"
date = 2021
weight = 3
chapter = false
pre = "<b>3. </b>"
+++

#### Tổng quan

**Nội dung:**
- [Tổng quan](#tổng-quan)
- [3.1. Khởi tạo Yêu cầu Hỗ trợ](#31-khởi-tạo-yêu-cầu-hỗ-trợ)
- [3.2. Lựa chọn mức độ nghiêm trọng (*Severity*) khi gửi yêu cầu](#32-lựa-chọn-mức-độ-nghiêm-trọng-severity-khi-gửi-yêu-cầu)

#### 3.1. Khởi tạo Yêu cầu Hỗ trợ

1. Truy cập vào [AWS Management Console](https://console.aws.amazon.com/home).
2. Ở vị trí góc phải phía trên, chọn **Support** và chọn **Support Center**
3. Chọn **Create case**.
    ![Support Center](../../../images/3/1.png?width=90pc)

4. Lựa chọn loại hỗ trợ bạn cần:
    - **Account and billing support** (Hỗ trợ Tài Khoản và Thanh toán)
    - **Service limit increase** (Nâng hạn mức dịch vụ)
    - **Technical support** (Hỗ trợ Kỹ thuật)

5. Thực hiện theo các bước hướng dẫn để mô tả yêu cầu của bạn.
6. Chọn **Submit** ở cuối trang. Số **Case ID** và nội dung tóm tắt yêu cầu sẽ được hiện ra.

#### 3.2. Lựa chọn mức độ nghiêm trọng (*Severity*) khi gửi yêu cầu
AWS khuyến cáo người dùng lựa chọn mức độ nghiêm trọng phù hợp với độ ảnh hưởng của tình huống mà bạn gặp phải. Sau đây là bảng xác định mức độ nghiêm trọng của vấn đề:

|                  Mức độ nghiêm trọng                 | Thời gian phản hồi lần đầu |                               Mô tả và gói hỗ trợ áp dụng                          |
|:----------------------------------------------------:|:--------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Hướng dẫn Thông thường (*General Guidance*)          | 24 giờ                     | Bạn có câu hỏi liên quan đến việc phát triển hoặc yêu cầu về tính năng mới (Gói hỗ trợ Developer*, Business và Enterprise)                                              |
| Ảnh hưởng đến hệ thống (*System impaired*)                              | 12 giờ                     | Chức năng không cấp thiết của ứng dụng gặp sự cố hoặc bạn có câu hỏi cấp thiết liên quan đến việc phát triển (Gói hỗ trợ Developer*, Business và Enterprise) |
| Ảnh hưởng đến hệ thống Production (*Production system impaired*)  | 4 giờ                      | Chức năng quan trọng của ứng dụng bị hư hại hoặc xuống cấp (Gói hỗ trợ Business và Enterprise)                                                                          |
| Hệ thống Production ngưng hoạt động  (*Production system down*)                | 1 giờ                      | Doanh nghiệp của bạn bị ảnh hưởng nghiêm trọng. Chức năng quan trọng của ứng dụng không thể truy cập. (Gói hỗ trợ Business và Enterprise)                                        |
| Hệ thống quan trọng của doanh nghiệp ngưng hoạt động (*Business-critical system down*) | 15 phút                    | Doanh nghiệp của bạn trong tình trạng nguy hiểm. Các chức năng cấp thiết của ứng dụng không thể truy cập (Gói hỗ trợ Enterprise)                                        |

*Đối với Gói hỗ trợ Developer, thời gian phản hồi được tính theo giờ hành chính. Giờ hành chính được tính từ 8 giờ sáng tới 6 giờ tối tại quốc gia sở tại của khách hàng, trừ ngày nghỉ lễ và cuối tuần. Thông tin chi tiết được thể hiện ở mục **Contact Information** trong trang [My Account](https://console.aws.amazon.com/billing/home#/account) tại **AWS Management Console**. 