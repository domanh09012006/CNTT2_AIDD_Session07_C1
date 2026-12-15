# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm:
  - Chỉ cho phép **đặt phòng mới** với ngày nằm trong khoảng từ **hôm nay** đến hết **ngày thứ 14 kể từ hôm nay** (`hôm nay + 14 ngày`, **tính cả** ngày thứ 14).
  - Từ chối đặt phòng cho **ngày đã qua** (`ngày < hôm nay`) và ngày vượt quá giới hạn (`ngày > hôm nay + 14 ngày`).
  - Thực thi kiểm tra và từ chối bắt buộc tại **máy chủ**, đồng thời hiển thị lời báo lỗi rõ ràng trên màn **Đặt phòng** (với trường hợp vượt quá 14 ngày, lời báo phải ghi rõ **ngày xa nhất còn đặt được**).
- Không làm:
  - Hạn mức đặt phòng theo người.
  - Duyệt ngoại lệ.
  - Màn quản trị (không làm giao diện cấu hình hay đổi số ngày giới hạn).
  - Tự động hủy hay chỉnh sửa các lịch đã đặt từ trước.
  - Chặn khung giờ đã trôi qua trong chính ngày hôm nay.

## Quy tắc xác định ngày
- Mốc **"hôm nay"** (`T`) được xác định theo **ngày dương lịch trên đồng hồ máy chủ theo múi giờ Việt Nam (`UTC+7`, `Asia/Ho_Chi_Minh`)**, không lấy theo đồng hồ trên trình duyệt của người dùng.
- Khoảng ngày hợp lệ tính theo **ngày dương lịch** (không tính lệch giờ/phút trong ngày): từ `T` đến hết `T + 14 ngày` (bao gồm cả ngày `T` và ngày `T + 14`).
  - Ví dụ: nếu hôm nay là `15/12/2026`, ngày hợp lệ là từ `15/12/2026` đến hết `29/12/2026`; ngày `14/12/2026` trở về trước và từ `30/12/2026` trở đi đều bị từ chối.
- Định dạng ngày truyền qua API là `YYYY-MM-DD`; định dạng ngày hiển thị trong lời báo lỗi cho người dùng là `DD/MM/YYYY`.

## Hành vi
- **Đặt phòng trong khoảng hợp lệ (`T <= ngày <= T + 14`):** Máy chủ chấp nhận và lưu lịch (khi các điều kiện hợp lệ khác và kiểm tra trùng phòng đều đạt).
- **Đặt phòng vượt quá giới hạn (`ngày > T + 14`):** Máy chủ bắt buộc từ chối với mã HTTP `400`, không lưu lịch, trả về JSON lỗi có lời báo ghi rõ ngày xa nhất còn đặt được theo mẫu:
  `Chỉ được đặt phòng trước tối đa 14 ngày. Ngày xa nhất còn đặt được là DD/MM/YYYY.`
- **Đặt phòng cho ngày đã qua (`ngày < T`):** Máy chủ bắt buộc từ chối với mã HTTP `400`, không lưu lịch, trả về JSON lỗi theo mẫu:
  `Không thể đặt phòng cho ngày đã qua. Chỉ được đặt từ ngày DD/MM/YYYY đến ngày DD/MM/YYYY.`
- **Ngày sai định dạng hoặc không tồn tại trên lịch** (ví dụ `"abc"`, `"2026-02-30"`): Máy chủ bắt buộc từ chối với mã HTTP `400`, không lưu lịch, trả về lỗi `"Thông tin chưa hợp lệ"`.
- **Hiển thị trên màn Đặt phòng:** Màn Đặt phòng giới hạn gợi ý chọn ngày từ `T` đến `T + 14` và hiển thị nguyên văn lời báo lỗi trả về từ máy chủ khi bị từ chối. Việc kiểm tra trên màn hình chỉ hỗ trợ trải nghiệm người dùng, tuyệt đối không thay thế việc từ chối tại máy chủ.
- **Lịch đã đặt từ trước:** Toàn bộ lịch đã tồn tại trong hệ thống trước khi áp dụng quy tắc này đều được **giữ nguyên**, kể cả khi ngày đặt xa hơn `T + 14 ngày` (không hủy, không xóa, không tự động điều chỉnh).

## Trường hợp biên
- **Ngày hôm nay (`T`):** Được phép đặt phòng (không kiểm tra giờ đã trôi qua trong ngày hôm nay).
- **Ngày thứ 14 (`T + 14`):** **Được tính** trong khoảng cho phép; đặt phòng vào đúng ngày `T + 14` phải thành công.
- **Ngày thứ 15 (`T + 15`):** Vượt giới hạn; phải bị máy chủ từ chối và lời báo phải ghi rõ ngày xa nhất còn đặt được là `T + 14` (`DD/MM/YYYY`).
- **Ngày hôm qua (`T - 1`):** Là ngày đã qua; phải bị máy chủ từ chối.
- **Gửi yêu cầu trực tiếp tới máy chủ (bỏ qua màn Đặt phòng):** Mọi yêu cầu `POST /api/bookings` gửi trực tiếp với ngày `< T` hoặc `> T + 14` vẫn bị máy chủ từ chối mã HTTP `400` và không ghi vào cơ sở dữ liệu.
- **Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`):** Vì thao tác đổi giờ không thay đổi ngày của lịch, không áp dụng giới hạn 14 ngày đối với các lịch đã đặt từ trước ở ngày tương lai xa hơn `T + 14` (nhất quán với quy tắc giữ nguyên lịch cũ). Riêng các lịch thuộc ngày đã qua (`ngày < T`) bị từ chối đổi giờ với mã HTTP `400`.
- **Hủy lịch đã có (`PATCH /api/bookings/:id/cancel`):** Không bị chặn bởi giới hạn 14 ngày; người dùng vẫn hủy được lịch đã đặt xa hơn `T + 14`.
- **Thứ tự kiểm tra tại máy chủ khi đặt mới:** Kiểm tra định dạng/tính hợp lệ của ngày và dữ liệu đầu vào -> kiểm tra khoảng ngày đặt phòng (`T <= ngày <= T + 14`) -> kiểm tra trùng lịch (`409`).

## Tiêu chí nghiệm thu
Giả sử hôm nay theo đồng hồ máy chủ là `15/12/2026` (ngày xa nhất còn đặt được là `29/12/2026`):
1. Đặt phòng mới cho đúng hôm nay (`15/12/2026`) thì máy chủ chấp nhận và lưu lịch thành công.
2. Đặt phòng mới cho đúng ngày thứ 14 (`29/12/2026`) thì máy chủ chấp nhận và lưu lịch thành công.
3. Đặt phòng mới cho ngày thứ 15 (`30/12/2026`) trên màn Đặt phòng thì bị từ chối, không lưu lịch, và màn hình hiện lời báo ghi rõ ngày xa nhất còn đặt được là `29/12/2026`.
4. Đặt phòng mới cho ngày hôm qua (`14/12/2026`) thì bị từ chối, không lưu lịch, và hiện lời báo không cho đặt ngày đã qua.
5. Gửi trực tiếp yêu cầu `POST /api/bookings` tới máy chủ (không qua màn hình web) với ngày `30/12/2026` hoặc `14/12/2026` thì máy chủ trả về mã HTTP `400`, kèm lời báo lỗi tương ứng (ghi rõ `29/12/2026` khi vượt 14 ngày) và không tạo bản ghi mới trong dữ liệu.
6. Một lịch đã tồn tại sẵn trong dữ liệu với ngày `10/01/2027` (xa hơn 14 ngày) vẫn được giữ nguyên sau khi áp dụng quy tắc, không bị hủy hay xóa, và vẫn hiển thị trong danh sách lịch.
7. Không tồn tại màn quản trị hay chức năng cấu hình đổi số ngày giới hạn trong ứng dụng.
