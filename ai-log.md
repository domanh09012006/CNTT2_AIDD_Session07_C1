# Nhật ký giao việc (AI Log) – Ex04 (Session 07)

- **Sinh viên:** Đỗ Đức Mạnh
- **Lớp:** HN_KS24_CNTT2
- **Bài tập:** Ex04 – Session 07: Rà soát, chốt điểm bỏ ngỏ và chuẩn hóa đặc tả `ex04/docs/specs/booking-window.md`
- **Ngày thực hiện:** 15/12/2026

---

## Phần 1. Bảng tự rà soát ban đầu (Vòng 1)

Đối chiếu từng câu, con số và điều kiện trong bản gốc `ex04/docs/specs/booking-window.md` với bản chốt `ex04/docs/team-answers.md`:

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | Dòng 7: `- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` | đổi điều đã chốt / thiếu | Đổi "một tháng tới" thành tối đa **14 ngày kể từ hôm nay, tính cả ngày thứ 14**; bổ sung rõ **hôm nay đặt được** và **ngày đã qua thì không**; bổ sung quy định lời báo khi vượt phải **ghi rõ ngày xa nhất còn đặt được**. |
| 2 | Dòng 8: `- Không làm: hạn mức theo người; duyệt ngoại lệ.` | thiếu | Bổ sung **màn quản trị (không làm giao diện cấu hình hay đổi số ngày giới hạn)** vào danh sách `Không làm`. |
| 3 | Dòng 9: `- Nếu muốn, thêm màn quản trị để đổi số ngày.` | tự thêm / đổi điều đã chốt / bỏ ngỏ | Xóa bỏ hoàn toàn khỏi phần `Làm` (trái ngược điều đã chốt *"Không làm màn quản trị"* và dùng từ bỏ ngỏ *"Nếu muốn"*). |
| 4 | Dòng 12: `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` | bỏ ngỏ / đổi điều đã chốt / thiếu | Chốt **máy chủ bắt buộc từ chối** (không chỉ trên màn hình web); thay cụm bỏ ngỏ *"báo lỗi phù hợp"* bằng mẫu lời báo cụ thể, trong đó lỗi vượt quá 14 ngày phải ghi rõ **ngày xa nhất còn đặt được**; bổ sung rõ trường hợp ngày **hôm nay đặt được**. |
| 5 | Dòng 13: `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | bỏ ngỏ / đổi điều đã chốt | Bỏ vế lựa chọn *"bị hủy hoặc giữ nguyên"*; chốt dứt khoát **giữ nguyên toàn bộ lịch đã đặt từ trước**, kể cả khi xa hơn 14 ngày. |
| 6 | Dòng 16: `- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | bỏ ngỏ / đổi điều đã chốt | Bỏ cụm bỏ ngỏ *"có thể được tính hoặc không"*; chốt dứt khoát **tính cả ngày thứ 14** (`T + 14` đặt được, từ `T + 15` bị từ chối). |
| 7 | Dòng 17: `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | tự thêm | Điểm này không có trong `team-answers.md`; không tự mặc định miễn kiểm toàn bộ mà tách bạch rõ ở Phần 3: không chặn lịch tương lai đã đặt trước xa hơn `T + 14` khi đổi giờ (để nhất quán với việc giữ nguyên lịch cũ), nhưng phải chặn đổi giờ nếu lịch thuộc **ngày đã qua**. |
| 8 | Dòng 18: `- Giới hạn được kiểm ở màn Đặt phòng.` | đổi điều đã chốt / thiếu | Sửa thành **bắt buộc kiểm tra và từ chối tại máy chủ** (ngay cả khi gọi API trực tiếp bỏ qua màn Đặt phòng); màn Đặt phòng chỉ đóng vai trò gợi ý chọn ngày và hiển thị nguyên văn lỗi từ máy chủ. |
| 9 | Dòng 21–22: `1. Đặt một ngày trong khoảng cho phép thì thành công.` / `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | bỏ ngỏ / thiếu | Xóa cụm mơ hồ *"xử lý hợp lý"*; bổ sung bộ tiêu chí nghiệm thu đầy đủ cho: đúng hôm nay (`T`), đúng ngày thứ 14 (`T + 14`), ngày thứ 15 (`T + 15` kèm lời báo ghi rõ ngày xa nhất), ngày đã qua (`T - 1`), gọi API trực tiếp tới máy chủ, giữ nguyên lịch cũ xa hơn 14 ngày, và xác nhận không tồn tại màn quản trị. |

---

## Phần 2. Kết quả duyệt độc lập & đối chiếu với Phần 1 (Vòng 2)

### 2.1. Các điểm phát hiện thêm và khác biệt so với Bảng Vòng 1

Khi đóng vai người kiểm duyệt độc lập rà soát lại toàn bộ `booking-window.md` đối chiếu với `team-answers.md` và nghiệp vụ đặt phòng thực tế, phát hiện thêm **6 điểm quan trọng** mà Vòng 1 chưa nhìn sâu hết:

1. **Rủi ro ẩn ở dòng 17 (`Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi`)**:
   - *So với Vòng 1:* Vòng 1 mới gắn nhãn `tự thêm`. Tuy nhiên nếu giữ nguyên câu này hoặc chỉ xóa mà không làm rõ nghiệp vụ `Đổi giờ` (`PATCH /api/bookings/:id/reschedule`), hệ thống sẽ bị một trong hai lỗ hổng: (a) cho phép đổi giờ cả những lịch đã nằm trong **ngày đã qua**, hoặc (b) vô tình chặn người dùng đổi giờ lịch tương lai xa hơn 14 ngày dù quy tắc đã chốt giữ nguyên lịch cũ.
   - *Kết luận duyệt độc lập:* Phải tách riêng thành quy tắc biên rõ ràng cho `Đổi giờ` và `Hủy lịch`.

2. **Lỗi kép ở cụm `"một tháng tới"` và thiếu vế `"hôm nay / ngày đã qua"` ở dòng 7**:
   - *So với Vòng 1:* `"một tháng tới"` không chỉ là `đổi điều đã chốt` (`14 ngày` bị đổi thành `một tháng`) mà còn là **bỏ ngỏ** vì độ dài tháng biến thiên (28, 29, 30 hay 31 ngày). Ngoài ra, dòng 7 chỉ nêu `"hiện lời báo khi vượt"`, bỏ sót hoàn toàn phạm vi cho ngày hôm nay và từ chối ngày đã qua.

3. **Thiếu tiêu chí nghiệm thu phủ định cho yêu cầu `Không làm màn quản trị`**:
   - *So với Vòng 1:* Vòng 1 đã thêm `"Không làm màn quản trị"` vào mục Phạm vi, nhưng chưa có tiêu chí nghiệm thu kiểm chứng. Nếu chỉ ghi ở Phạm vi mà không có tiêu chí nghiệm thu số 7, người kiểm thử có thể bỏ sót việc kiểm tra không có màn quản trị đổi số ngày.

4. **Lặp lỗi chỉ chặn trên frontend ở hai vị trí (dòng 12 `web từ chối` và dòng 18 `kiểm ở màn Đặt phòng`)**:
   - *So với Vòng 1:* Cần đồng bộ cả hai phần `Hành vi` và `Trường hợp biên`, phân định rõ trách nhiệm hai tầng: máy chủ (`POST /api/bookings`) là chốt chặn bắt buộc trả mã HTTP `400`, còn màn Đặt phòng chỉ hỗ trợ UI và hiển thị lỗi máy chủ.

5. **Thiếu định nghĩa kỹ thuật cho mốc ngày, dữ liệu ngày không hợp lệ và thứ tự kiểm tra**:
   - *Điểm phát hiện mới:* Bản spec gốc chưa nêu lấy "hôm nay" theo đồng hồ máy chủ hay trình duyệt, múi giờ nào, xử lý ra sao khi API nhận ngày sai định dạng hoặc không có thật (ví dụ `"2026-02-30"`), và ưu tiên kiểm tra lỗi khoảng ngày (`400`) trước hay trùng phòng (`409`) trước.

6. **Tiêu chí nghiệm thu cần ví dụ ngày cụ thể để kiểm thử không bị hiểu khác nhau**:
   - *Điểm phát hiện mới:* Bổ sung mốc giả định `15/12/2026` (ngày xa nhất còn đặt được là `29/12/2026`) giúp mọi test case có đầu vào/đầu ra kiểm chứng được ngay, thống nhất với các spec khác trong Session 07.

### 2.2. Danh sách các câu hỏi / chỗ bỏ ngỏ chưa có câu trả lời trong `team-answers.md`

Trong `ex04/docs/team-answers.md` mới chốt 6 ý cốt lõi và **chưa trả lời** 6 câu hỏi chi tiết sau:

1. **Nguồn thời gian và cách tính 14 ngày:** Mốc *"hôm nay"* lấy theo đồng hồ **máy chủ** hay trình duyệt, theo **múi giờ** nào, và 14 ngày tính theo **ngày dương lịch** hay tính chính xác theo `14 × 24` giờ?
2. **Giờ đã qua trong chính ngày hôm nay:** Khi đặt lịch cho ngày *hôm nay*, nếu khung giờ bắt đầu đã trôi qua so với giờ hiện tại thì có bị chặn không?
3. **Định dạng dữ liệu, mã HTTP và mẫu câu thông báo lỗi:** API truyền định dạng ngày nào (`YYYY-MM-DD`), hiển thị lời báo theo định dạng nào (`DD/MM/YYYY`), mã HTTP trả về khi vi phạm là gì, và lời báo cho ngày đã qua / ngày vượt 14 ngày viết cụ thể thế nào?
4. **Hành vi trên giao diện màn Đặt phòng:** Màn Đặt phòng có giới hạn chọn ngày trên ô nhập ngày (`min`/`max`) hay chỉ gửi lên cho máy chủ báo lỗi?
5. **Ứng xử với `Đổi giờ` và `Hủy lịch` trên lịch đã có:** Lịch đã đặt từ trước xa hơn 14 ngày có được phép đổi giờ hoặc hủy lịch không? Lịch thuộc ngày đã qua có được đổi giờ không?
6. **Ngày sai định dạng / không tồn tại & thứ tự kiểm tra ở máy chủ:** Khi nhận chuỗi ngày không hợp lệ (như `"abc"` hay `"2026-02-30"`) và khi ngày ngoài khoảng trùng giờ với một lịch khác, máy chủ trả lỗi nào trước?

---

## Phần 3. Các điểm chưa có trong `team-answers.md` đã tự chốt kèm lý do

| Tình huống / Điểm bỏ ngỏ | Phương án đã chốt | Lý do |
|---|---|---|
| 1. Nguồn thời gian & cách tính mốc 14 ngày | Lấy mốc `T` theo **ngày dương lịch trên đồng hồ máy chủ theo múi giờ Việt Nam (`UTC+7`, `Asia/Ho_Chi_Minh`)**; tính theo **ngày dương lịch** từ `T` đến hết `T + 14 ngày` (bao gồm cả `T` và `T + 14`). | Đồng hồ trình duyệt có thể bị chỉnh sai hoặc lệch múi giờ; tính theo ngày dương lịch khớp 100% với cụm *"tính cả ngày thứ 14"* và trường `date` dạng `YYYY-MM-DD` của hệ thống đặt phòng. |
| 2. Khung giờ đã qua trong chính ngày hôm nay | **Không chặn** khung giờ đã trôi qua trong ngày hôm nay (đưa vào mục `Không làm`); chỉ kiểm tra theo ngày dương lịch (`ngày >= T`). | `team-answers.md` khẳng định *"Hôm nay đặt được"* và không nhắc tới quy tắc giờ tối thiểu trong ngày; tránh tự phát minh thêm ràng buộc ngoài yêu cầu. |
| 3. Mã HTTP, định dạng ngày & mẫu lời báo lỗi | API nhận `YYYY-MM-DD`; lỗi hiển thị `DD/MM/YYYY` quen thuộc với người Việt. Máy chủ trả về HTTP `400` kèm JSON `{error}`:<br>- Vượt 14 ngày: `Chỉ được đặt phòng trước tối đa 14 ngày. Ngày xa nhất còn đặt được là DD/MM/YYYY.`<br>- Ngày đã qua: `Không thể đặt phòng cho ngày đã qua. Chỉ được đặt từ ngày DD/MM/YYYY đến ngày DD/MM/YYYY.` | Nhất quán với cấu trúc trả lỗi HTTP `400` (`{error: ...}`) đang dùng trong ứng dụng đặt phòng, đáp ứng đúng yêu cầu *"lời báo ghi rõ ngày xa nhất còn đặt được"* và không mập mờ cho dev khi code. |
| 4. Hành vi màn Đặt phòng (UI) | Màn Đặt phòng giới hạn gợi ý chọn ngày từ `T` đến `T + 14` và hiển thị nguyên văn lời báo lỗi trả về từ máy chủ; kiểm tra trên màn hình không thay thế kiểm tra tại máy chủ. | Vừa giúp người dùng thao tác thuận tiện, vừa bảo đảm quy tắc *"Máy chủ phải từ chối, không chỉ chặn trên màn hình"* luôn được tôn trọng và dễ kiểm thử. |
| 5. `Đổi giờ` và `Hủy lịch` đối với lịch đã có | - **Hủy lịch:** Luôn cho phép hủy mọi lịch chưa hủy, kể cả lịch xa hơn `T + 14`.<br>- **Đổi giờ:** Lịch tương lai xa hơn `T + 14` đã đặt từ trước vẫn được đổi giờ (vì không đổi ngày và lịch cũ được giữ nguyên); lịch thuộc **ngày đã qua (`ngày < T`) bị từ chối đổi giờ với HTTP `400`**. | Bảo vệ tính toàn vẹn dữ liệu quá khứ (không cho sửa lịch ngày cũ), đồng thời không làm mắc kẹt người dùng đã đặt lịch xa hơn 14 ngày trước khi có luật mới. |
| 6. Ngày sai định dạng / không tồn tại & thứ tự kiểm tra | Ngày sai định dạng hoặc không tồn tại (`"abc"`, `"2026-02-30"`) bị máy chủ từ chối HTTP `400` (`"Thông tin chưa hợp lệ"`). Thứ tự kiểm tra: **Tính hợp lệ đầu vào/định dạng ngày (`400`) -> Khoảng ngày `T <= ngày <= T + 14` (`400`) -> Trùng lịch (`409`)**. | Tránh lỗi parser tự cuộn `"2026-02-30"` sang tháng 3; đồng thời không cần truy vấn kiểm tra trùng phòng nếu ngày đặt vốn đã không hợp lệ hoặc ngoài khoảng cho phép. |

---

## Phần 4. Tóm tắt thay đổi trong `booking-window.md`, xác nhận phạm vi & bằng chứng

### 4.1. Tóm tắt các nhóm thay đổi đã sửa
- **Sửa các chỗ "đổi điều đã chốt":** Đổi `"một tháng tới"` thành **14 ngày kể từ hôm nay, tính cả ngày thứ 14**; chuyển trách nhiệm kiểm tra và từ chối bắt buộc từ `"web"` / `"màn Đặt phòng"` sang **máy chủ** (HTTP `400`).
- **Xóa sạch các nội dung "tự thêm":** Xóa bỏ hoàn toàn dòng `"Nếu muốn, thêm màn quản trị để đổi số ngày"` và câu nhận định tự thêm về đổi giờ thiếu kiểm soát quá khứ.
- **Bổ sung đầy đủ các ý "thiếu" từ `team-answers.md`:** Bổ sung quyền đặt ngày hôm nay, từ chối ngày đã qua, giữ nguyên lịch cũ kể cả khi xa hơn 14 ngày, lời báo lỗi ghi rõ ngày xa nhất còn đặt được, mục `Không làm màn quản trị`, quy tắc xác định ngày (`UTC+7`), định dạng ngày và 7 tiêu chí nghiệm thu cụ thể.
- **Thay thế toàn bộ từ ngữ "bỏ ngỏ":** Loại bỏ hoàn toàn `"nếu muốn"`, `"báo lỗi phù hợp"`, `"bị hủy hoặc giữ nguyên"`, `"có thể được tính hoặc không"`, `"xử lý hợp lý"` bằng các quy tắc dứt khoát.

### 4.2. Chi tiết thay đổi (Unified Diff của `ex04/docs/specs/booking-window.md`)

```diff
diff --git a/ex04/docs/specs/booking-window.md b/ex04/docs/specs/booking-window.md
index 1cbdd36..94e533a 100644
--- a/ex04/docs/specs/booking-window.md
+++ b/ex04/docs/specs/booking-window.md
@@ -4,19 +4,49 @@
 Có người giữ chỗ trước cả quý rồi không dùng.
 
 ## Phạm vi
-- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.
-- Không làm: hạn mức theo người; duyệt ngoại lệ.
-- Nếu muốn, thêm màn quản trị để đổi số ngày.
+- Làm:
+  - Chỉ cho phép **đặt phòng mới** với ngày nằm trong khoảng từ **hôm nay** đến hết **ngày thứ 14 kể từ hôm nay** (`hôm nay + 14 ngày`, **tính cả** ngày thứ 14).
+  - Từ chối đặt phòng cho **ngày đã qua** (`ngày < hôm nay`) và ngày vượt quá giới hạn (`ngày > hôm nay + 14 ngày`).
+  - Thực thi kiểm tra và từ chối bắt buộc tại **máy chủ**, đồng thời hiển thị lời báo lỗi rõ ràng trên màn **Đặt phòng** (với trường hợp vượt quá 14 ngày, lời báo phải ghi rõ **ngày xa nhất còn đặt được**).
+- Không làm:
+  - Hạn mức đặt phòng theo người.
+  - Duyệt ngoại lệ.
+  - Màn quản trị (không làm giao diện cấu hình hay đổi số ngày giới hạn).
+  - Tự động hủy hay chỉnh sửa các lịch đã đặt từ trước.
+  - Chặn khung giờ đã trôi qua trong chính ngày hôm nay.
+
+## Quy tắc xác định ngày
+- Mốc **"hôm nay"** (`T`) được xác định theo **ngày dương lịch trên đồng hồ máy chủ theo múi giờ Việt Nam (`UTC+7`, `Asia/Ho_Chi_Minh`)**, không lấy theo đồng hồ trên trình duyệt của người dùng.
+- Khoảng ngày hợp lệ tính theo **ngày dương lịch** (không tính lệch giờ/phút trong ngày): từ `T` đến hết `T + 14 ngày` (bao gồm cả ngày `T` và ngày `T + 14`).
+  - Ví dụ: nếu hôm nay là `15/12/2026`, ngày hợp lệ là từ `15/12/2026` đến hết `29/12/2026`; ngày `14/12/2026` trở về trước và từ `30/12/2026` trở đi đều bị từ chối.
+- Định dạng ngày truyền qua API là `YYYY-MM-DD`; định dạng ngày hiển thị trong lời báo lỗi cho người dùng là `DD/MM/YYYY`.
 
 ## Hành vi
-Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.
-Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.
+- **Đặt phòng trong khoảng hợp lệ (`T <= ngày <= T + 14`):** Máy chủ chấp nhận và lưu lịch (khi các điều kiện hợp lệ khác và kiểm tra trùng phòng đều đạt).
+- **Đặt phòng vượt quá giới hạn (`ngày > T + 14`):** Máy chủ bắt buộc từ chối với mã HTTP `400`, không lưu lịch, trả về JSON lỗi có lời báo ghi rõ ngày xa nhất còn đặt được theo mẫu:
+  `Chỉ được đặt phòng trước tối đa 14 ngày. Ngày xa nhất còn đặt được là DD/MM/YYYY.`
+- **Đặt phòng cho ngày đã qua (`ngày < T`):** Máy chủ bắt buộc từ chối với mã HTTP `400`, không lưu lịch, trả về JSON lỗi theo mẫu:
+  `Không thể đặt phòng cho ngày đã qua. Chỉ được đặt từ ngày DD/MM/YYYY đến ngày DD/MM/YYYY.`
+- **Ngày sai định dạng hoặc không tồn tại trên lịch** (ví dụ `"abc"`, `"2026-02-30"`): Máy chủ bắt buộc từ chối với mã HTTP `400`, không lưu lịch, trả về lỗi `"Thông tin chưa hợp lệ"`.
+- **Hiển thị trên màn Đặt phòng:** Màn Đặt phòng giới hạn gợi ý chọn ngày từ `T` đến `T + 14` và hiển thị nguyên văn lời báo lỗi trả về từ máy chủ khi bị từ chối. Việc kiểm tra trên màn hình chỉ hỗ trợ trải nghiệm người dùng, tuyệt đối không thay thế việc từ chối tại máy chủ.
+- **Lịch đã đặt từ trước:** Toàn bộ lịch đã tồn tại trong hệ thống trước khi áp dụng quy tắc này đều được **giữ nguyên**, kể cả khi ngày đặt xa hơn `T + 14 ngày` (không hủy, không xóa, không tự động điều chỉnh).
 
 ## Trường hợp biên
-- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.
-- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.
-- Giới hạn được kiểm ở màn Đặt phòng.
+- **Ngày hôm nay (`T`):** Được phép đặt phòng (không kiểm tra giờ đã trôi qua trong ngày hôm nay).
+- **Ngày thứ 14 (`T + 14`):** **Được tính** trong khoảng cho phép; đặt phòng vào đúng ngày `T + 14` phải thành công.
+- **Ngày thứ 15 (`T + 15`):** Vượt giới hạn; phải bị máy chủ từ chối và lời báo phải ghi rõ ngày xa nhất còn đặt được là `T + 14` (`DD/MM/YYYY`).
+- **Ngày hôm qua (`T - 1`):** Là ngày đã qua; phải bị máy chủ từ chối.
+- **Gửi yêu cầu trực tiếp tới máy chủ (bỏ qua màn Đặt phòng):** Mọi yêu cầu `POST /api/bookings` gửi trực tiếp với ngày `< T` hoặc `> T + 14` vẫn bị máy chủ từ chối mã HTTP `400` và không ghi vào cơ sở dữ liệu.
+- **Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`):** Vì thao tác đổi giờ không thay đổi ngày của lịch, không áp dụng giới hạn 14 ngày đối với các lịch đã đặt từ trước ở ngày tương lai xa hơn `T + 14` (nhất quán với quy tắc giữ nguyên lịch cũ). Riêng các lịch thuộc ngày đã qua (`ngày < T`) bị từ chối đổi giờ với mã HTTP `400`.
+- **Hủy lịch đã có (`PATCH /api/bookings/:id/cancel`):** Không bị chặn bởi giới hạn 14 ngày; người dùng vẫn hủy được lịch đã đặt xa hơn `T + 14`.
+- **Thứ tự kiểm tra tại máy chủ khi đặt mới:** Kiểm tra định dạng/tính hợp lệ của ngày và dữ liệu đầu vào -> kiểm tra khoảng ngày đặt phòng (`T <= ngày <= T + 14`) -> kiểm tra trùng lịch (`409`).
 
 ## Tiêu chí nghiệm thu
-1. Đặt một ngày trong khoảng cho phép thì thành công.
-2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.
+Giả sử hôm nay theo đồng hồ máy chủ là `15/12/2026` (ngày xa nhất còn đặt được là `29/12/2026`):
+1. Đặt phòng mới cho đúng hôm nay (`15/12/2026`) thì máy chủ chấp nhận và lưu lịch thành công.
+2. Đặt phòng mới cho đúng ngày thứ 14 (`29/12/2026`) thì máy chủ chấp nhận và lưu lịch thành công.
+3. Đặt phòng mới cho ngày thứ 15 (`30/12/2026`) trên màn Đặt phòng thì bị từ chối, không lưu lịch, và màn hình hiện lời báo ghi rõ ngày xa nhất còn đặt được là `29/12/2026`.
+4. Đặt phòng mới cho ngày hôm qua (`14/12/2026`) thì bị từ chối, không lưu lịch, và hiện lời báo không cho đặt ngày đã qua.
+5. Gửi trực tiếp yêu cầu `POST /api/bookings` tới máy chủ (không qua màn hình web) với ngày `30/12/2026` hoặc `14/12/2026` thì máy chủ trả về mã HTTP `400`, kèm lời báo lỗi tương ứng (ghi rõ `29/12/2026` khi vượt 14 ngày) và không tạo bản ghi mới trong dữ liệu.
+6. Một lịch đã tồn tại sẵn trong dữ liệu với ngày `10/01/2027` (xa hơn 14 ngày) vẫn được giữ nguyên sau khi áp dụng quy tắc, không bị hủy hay xóa, và vẫn hiển thị trong danh sách lịch.
+7. Không tồn tại màn quản trị hay chức năng cấu hình đổi số ngày giới hạn trong ứng dụng.
```

### 4.3. Xác nhận phạm vi thực hiện
- **Không viết code ứng dụng:** Toàn bộ quá trình chỉ thực hiện rà soát, chuẩn hóa tài liệu đặc tả (`booking-window.md`), hoàn thiện nhật ký (`ai-log.md`), tạo ảnh bằng chứng (`evidence/`) và đóng gói nộp bài. Không thêm, sửa hay chạy bất kỳ mã nguồn ứng dụng nào.
- **Không sửa các thư mục bài khác:** Không chỉnh sửa bất kỳ tệp nào thuộc `ex01`, `ex02`, `ex03`, `ex05`–`ex14`, `starter-booking-app`, `templates/ai-log.md` hay `README.md`; giữ nguyên vẹn `ex04/docs/team-answers.md`.

### 4.4. Dẫn chiếu ảnh bằng chứng
- `evidence/01-diff-spec.png`: Ảnh chụp so sánh diff trước và sau khi chuẩn hóa `ex04/docs/specs/booking-window.md` (hiển thị đầy đủ các dòng xóa/thêm và 4 nhóm chỉnh sửa).
- `evidence/02-spec-hoan-chinh.png`: Ảnh chụp toàn văn bản đặc tả `ex04/docs/specs/booking-window.md` hoàn chỉnh sau khi sửa chuẩn UTF-8, khớp 6/6 điều trong `team-answers.md` và không còn từ ngữ bỏ ngỏ.

---

## Phần 5. Phụ lục nhật ký giao việc (theo mẫu `templates/ai-log.md`)

### 5.1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đọc ex04/docs/specs/booking-window.md và ex04/docs/team-answers.md; lập bảng đối chiếu 4 cột (STT \| Câu trong spec \| Loại \| Chốt lại thế nào).` | Bảng rà soát Vòng 1 gồm 9 mục chỉ ra các chỗ sai số ngày (`một tháng` vs `14 ngày`), tự thêm màn quản trị, thiếu vế hôm nay/quá khứ, bỏ ngỏ ngày thứ 14 và xử lý lịch cũ. | Đọc đối chiếu lại từng dòng từ dòng 1 đến dòng 22 của `booking-window.md` với 6 gạch đầu dòng trong `team-answers.md` để bảo đảm không sót dòng nào. |
| 2 | `Đóng vai người kiểm duyệt độc lập rà soát lại toàn bộ spec so với team-answers.md; chỉ ra chỗ phát hiện thêm và liệt kê câu hỏi chưa có trong team-answers.md.` | Báo cáo Vòng 2 phát hiện thêm 6 vấn đề sâu (lỗ hổng đổi giờ cho ngày đã qua ở dòng 17, lỗi kép "một tháng", thiếu tiêu chí nghiệm thu phủ định màn quản trị, lặp tư duy frontend-only, thiếu múi giờ/validate định dạng, thiếu mốc ngày test) và 6 câu hỏi bỏ ngỏ. | Kiểm tra chéo từng điểm phát hiện với logic API đặt phòng (`POST /api/bookings`, `PATCH .../reschedule`, `PATCH .../cancel`) xem có mâu thuẫn hay suy diễn thừa không. |
| 3 | `Chốt phương án cho 6 điểm bỏ ngỏ, sửa chuẩn ex04/docs/specs/booking-window.md (UTF-8), xuất diff và chụp ảnh bằng chứng vào evidence/.` | Bản đặc tả `booking-window.md` hoàn chỉnh (52 dòng UTF-8), unified diff `-10 / +40` dòng, và 2 ảnh chụp `01-diff-spec.png`, `02-spec-hoan-chinh.png`. | Mở đọc lại toàn bộ `booking-window.md`, rà từ khóa cấm (`nếu muốn`, `có thể`, `phù hợp`, `hợp lý`, `một tháng`, `tùy chỉnh`), mở xem trực tiếp 2 ảnh PNG để kiểm tra dấu tiếng Việt và bố cục. |
| 4 | `Hoàn thiện ai-log.md, đóng gói vào HN_KS24_CNTT2_AIDD_Session07_Ex04 và đẩy lên GitHub.` | Tệp `ai-log.md` đủ 4 phần theo yêu cầu và mẫu `templates/ai-log.md`, thư mục đóng gói sạch và kết quả push lên nhánh `main`. | Kiểm tra cây thư mục gói nộp chỉ có `docs/`, `ai-log.md`, `evidence/` (không có script tạm, không sửa bài khác) và kiểm tra output `git push`. |

### 5.2. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Trong bản spec đầu vào `booking-window.md` (dòng 17) có câu tự thêm *"Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi"*, và ở Vòng 1 ban đầu chỉ mới phân loại là *"tự thêm"* mà chưa chỉ ra hệ quả nếu giữ hoặc bỏ câu này một cách máy móc (nếu miễn kiểm hoàn toàn thì cho phép đổi giờ cả lịch thuộc **ngày đã qua**, còn nếu siết theo ngày đặt mới thì vô tình khóa thao tác đổi giờ hợp lệ của lịch cũ `> 14 ngày`). Ngoài ra, nhiều câu hỏi vận hành thực tế (múi giờ máy chủ, giờ đã trôi qua trong ngày hôm nay, ngày sai định dạng `2026-02-30`, mẫu thông báo cụ thể) chưa được nêu trong `team-answers.md`.
- **Phát hiện bằng cách nào:** Qua vòng duyệt độc lập (Vòng 2), đối chiếu lại từng thao tác nghiệp vụ có thể tác động lên dữ liệu ngày đặt phòng (`đặt mới`, `đổi giờ`, `hủy lịch`) và kiểm tra các trường hợp biên kỹ thuật khi gọi thẳng API máy chủ.
- **Đã xử lý và kiểm lại ra sao:** Đã chốt dứt khoát tại Phần 3 và đưa vào mục `Trường hợp biên` của `booking-window.md` (cho phép giữ nguyên và đổi giờ/hủy lịch tương lai đã đặt từ trước xa hơn `T + 14`, nhưng từ chối HTTP `400` khi đổi giờ lịch thuộc ngày đã qua), đồng thời chốt toàn bộ 6 điểm bỏ ngỏ bằng quy tắc rõ ràng kèm lý do. Sau khi sửa, đã đọc lại toàn văn `booking-window.md` và đối chiếu qua `01-diff-spec.png`, `02-spec-hoan-chinh.png` xác nhận khớp 100% với `team-answers.md`.
