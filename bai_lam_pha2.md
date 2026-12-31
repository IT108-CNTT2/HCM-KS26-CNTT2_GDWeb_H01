# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Nguyễn Trọng Nhân
- **Lớp:** HCM-KS26-CNTT2
- **Link repository:** https://github.com/IT108-CNTT2/HCM-KS26-CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** 
https://claude.ai/share/12cf6b7a-da82-4c3b-9f45-cc94be0e6d75
https://claude.ai/share/31e4d44b-25c6-4756-be92-b8c92c1bad63

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tranggiay/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 5 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |Dòng 4: height: 300px; (trong img) |Mọi bề rộng: mọi ảnh cao 300px, rộng theo khung chứa nên bị méo. Logo, icon dùng thẻ img cũng bị phóng to. |img { max-width: 100%; height: auto; }. Ảnh trong card cần cao bằng nhau thì dùng thêm object-fit: cover. |
| 2 |Dòng 12: @media (min-width: 768) |Từ 768px trở lên: cả khối bị bỏ qua. Header vẫn xếp dọc, kể cả trên desktop. Ở 768–1023px, card không nhận flex-basis: 31% nên không chia cột theo ý định. |@media (min-width: 768px) |
| 3 |Dòng 25: flex-basis: 20%; |Từ 1024px trở lên: nếu cần 4 cột, hàng 4 card còn dư chỗ bên phải (khi không có flex-grow). |flex-basis: 23%; (chỉnh theo gap) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |7 |204.06 |Không |
| 768px |7 |204.06 |Không |
| 1280px |7 |204.06 |Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
