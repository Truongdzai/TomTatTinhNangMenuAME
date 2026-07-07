# Tool QL Menu (CMS Americano) - Tóm tắt + hướng dẫn demo

## 1 Tính năng là gì

Module quản lý menu quán cà phê trên CMS, gồm 2 trang:
- **Danh sách menu**-`/admin/MenuManagement/Index`-xem/tạo/sửa/xóa menu theo công ty–thương hiệu–chi nhánh, mỗi menu có danh sách món riêng
- **Lịch sử thay đổi**-`/admin/MenuManagement/ChangeHistory`-timeline các thay đổi (thêm/sửa/xóa) của menu và món, xem diff trước/sau, lọc theo người dùng/hành động/ngày/từ khóa

Truy cập: role 1, 2, 9 (menu điều hướng "Tool QL menu" / "Lịch sử thay đổi Menu" trong Navcshtml, cũng chỉ hiện với 3 role này)

Trạng thái: đã chạy full CRUD + upload ảnh + lịch sử/diff trên dữ liệu Postgres thật (không còn mock), hai nút **Xuất báo cáo** và **Khôi phục phiên bản** còn là demo/placeholder, chưa nối logic thật

## 2 Kiến trúc & data

- **Controller:** `hwoamericanocms/Controllers/MenuManagementControllercs`-mọi action `[Authorize(Roles = "1, 2, 9")]`
- **Data layer:** `hwoamericanodata/Data/MenuManagementDBcs`-Npgsql thuần (không ORM), toàn hàm static
- **Model:** `hwoamericanodata/Models/MenuMgmtEntitycs`
- **View + JS:** `Views/MenuManagement/{Index,ChangeHistory}cshtml`, `wwwroot/js/menumanagement{,history}js` (bundle trong `bundleconfigjson`)
- **File sửa:** `Views/Shared/Navcshtml` (thêm 2 mục điều hướng)

**Schema Postgres:**
- `ammmenu`-menu (code, name, description, image, company_id, brand_id, branch_id, status, effective_date, expired_date)
- `ammmenu_food`-món trong menu (menu_id, food_id, food_code, food_name, display_order, price, is_available, image)
- `ammaction_log`-log lịch sử dùng chung cho menu và món (log_key='menu', log_id=menuId, action_type, action_title, content, **snapshot_change jsonb**, changed_by, changed_at)
- `masterbrand`, `masterbranch`-cột `companyid`/`brandid` 
- `masterproduct`-nguồn "food option" khi thêm món 
- `amcac_user`-map user CMS đang đăng nhập sang `MenuActor` (id, fullname) qua `GetAppUser(username)`

**Về người thao tác (actor):** cột `created_by`/`updated_by`/`changed_by` trong `amm*` là bigint nhưng **luôn lưu 0** (bảng amm không có FK chuẩn tới user) Tên thật của người thao tác được nhét vào `action_logsnapshot_changeactorfullName` ngay tại thời điểm ghi log-mọi nơi hiển thị "người thay đổi" đọc lại từ đó, **không** đọc từ cột `changed_by`

## 3 Logic CRUD chính

**Menu (`SaveMenu`):** `id=0` -> tạo mới, `id>0` -> cập nhật Validate bắt buộc: mã, tên, brand, branch `company_id` không nhập tay, luôn suy ra từ `branchId` (`select companyid from masterbranch where id=@branchId`) mỗi lần lưu đều so before/after rồi ghi 1 dòng log (`WriteLog`) chứa `menuBefore`/`menuAfter` (chỉ field hiển thị: code/name/description/status/effectiveDate/expiredDate) + actor + tên menu `DeleteMenu` xóa cascade thủ công: xóa `ammmenu_food` trước rồi mới xóa `ammmenu` (không có FK cascade ở DB)

**Món (`SaveFood` / `DeleteFood` / `ToggleFood`):** cùng pattern-đọc *toàn bộ* danh sách món của menu trước và sau khi thao tác, log diff qua `BuildFoodSnapshot` Nghĩa là mỗi log lịch sử món chứa cả mảng món trước/sau (không chỉ món vừa đổi), để trang lịch sử tự dựng lại được thứ tự/vị trí thay đổi `ToggleFood` chỉ đổi cột `is_available` nhưng vẫn ghi log kiểu EDIT

**Upload ảnh (`UploadMenuImage` / `UploadFoodImage`):** dùng chung 1 hàm nội bộ, chỉ khác thư mục đích (`images/menu` vs `images/menu-item`) validate đuôi file (jpg/jpeg/png/gif/webp) cả 2 phía Gọi API nội bộ `{BASE_API}upload/files` (multipart, AppName=menu, KeepFileName=true), lấy `data[0]fileNameCDN` làm URL ảnh-ảnh nằm trên CDN/S3 ngoài, CMS không tự lưu file

## 4 Logic lịch sử thay đổi (phần phức tạp nhất)

- `HistoryTimeline`: phân trang 5 dòng/lần, filter theo menu, người dùng (tên actor), loại hành động, từ khóa, khoảng ngày dòng đầu trang 1 đánh dấu `isCurrent = true` (badge "hiện tại" trên UI)
- `HistoryDetail`: parse JSON `snapshot_change` và **tự dựng diff ở tầng C# mỗi lần bấm xem** (không lưu diff sẵn, không cache):
  - Có `foodsBefore`/`foodsAfter` -> so từng món theo tên để tìm món đổi vị trí, đổi giá, đổi trạng thái available -> đánh dấu `changed=true` cho dòng tương ứng bên "sau"; món đổi available riêng được tách vào `statusChanges`
  - Có `menuBefore`/`menuAfter` -> so từng field theo nhãn tiếng Việt cố định (Mã/Tên/Mô tả/Trạng thái/Ngày hiệu lực/Ngày hết hạn), field nào khác thì thêm dòng "Cập nhật <nhãn>: cũ -> mới"
  - Nếu snapshot rỗng/lỗi parse -> fallback hiển thị đúng `ActionTitle` đã lưu, tránh trang trắng
- **Tuy nhiênn (Lưu ý):** so sánh chạy lại mỗi lần xem chi tiết, dựa hoàn toàn vào JSON đã lưu tại thời điểm ghi log-nếu sau này đổi cấu trúc field menu/món thì log cũ có thể so sai (không có versioning cho schema snapshot)

## 5 Test demo

### Bước 1-Mở trang danh sách menu
1 Vào menu **Tool QL menu** (hoặc gõ thẳng `/admin/MenuManagement/Index`)

2 Đọc 4 thẻ thống kê đầu trang: **Tổng / Hoạt động / Nháp / Hết hiệu lực**-số liệu real-time từ `ammmenu`,

3 Gõ vài ký tự vào ô tìm kiếm **"Nhập mã hoặc tên menu"** -> bảng lọc ngay (server-side qua DataTables)

4 Chọn 1 giá trị ở dropdown **Brand**, rồi **Branch** tương ứng -> bảng lọc theo brand/branch

5 Chọn dropdown **Trạng thái**: thử lần lượt "Đang hoạt động", "Nháp", "Ngưng hoạt động", "Hết hiệu lực" -> bảng đổi kết quả theo từng trạng thái

6 Chọn dropdown **hiệu lực** ("Đang hiệu lực" / "Hết hiệu lực") kết hợp ô **ngày hiệu lực** (dd/mm/yyyy) -> demo lọc theo mốc thời gian

7 Bấm **"Làm mới"** để reset bộ lọc về mặc định

### Bước 2-Tạo menu mới
1 Bấm nút **"+ Thêm menu"** ở góc trên bên phải -> mở modal "Thêm menu"

2 Nhập **Mã menu** (bắt buộc), ví dụ `MENU-DEMO-01`

3 Nhập **Tên menu** (bắt buộc), ví dụ `Menu Demo Sáng`

4 Chọn **Brand** (bắt buộc) -> chọn **Branch** (bắt buộc, danh sách branch lọc theo brand vừa chọn)

5 Nhập **Ngày hiệu lực** và **Ngày hết hạn** (định dạng dd/mm/yyyy)-có thể bỏ trống để demo trường hợp không giới hạn

6 Chọn **Trạng thái** (mặc định "Nháp")-để nguyên "Nháp" cho bước demo tiếp theo

7 Ở mục **Ảnh đại diện menu**, bấm chọn file ảnh (jpg/png/gif/webp) -> chờ vài giây, ô preview hiện ảnh vừa upload (URL CDN thật đã tự điền vào field ẩn)

8 Nhập **Mô tả** (không bắt buộc)

9 Bấm **Lưu** -> toast báo **"Đã tạo menu"**, modal đóng, bảng danh sách tự refresh và hiện dòng menu vừa tạo với pill trạng thái **"Nháp"**

10 Bấm vào dòng menu vừa tạo để mở panel chi tiết bên dưới

### Bước 3-Thêm món vào menu
1 Trong panel chi tiết, bấm **"+ Thêm món"** -> mở modal "Thêm món"

2 Chọn 1 món ở dropdown **Món** (danh sách lấy từ `masterproduct`)

3 Nhập **Giá**, ví dụ `35000`

4 Nhập **Thứ tự**, ví dụ `1`

5 Chọn **Hiện có** = "Có"

6 Ở mục **Ảnh món**, chọn 1 file ảnh khác -> chờ upload xong, thấy preview riêng (lưu path `images/menu-item`)

7 Bấm **Lưu** -> toast **"Đã lưu món"**, món xuất hiện trong bảng danh sách món của menu

8 Lặp lại thêm 1 món thứ 2 (thứ tự `2`)

### Bước 4-Demo các thao tác sửa/đổi trạng thái (để tạo dữ liệu lịch sử)
1 Trên bảng món, bấm toggle **Còn hàng/Hết hàng** của 1 món -> đổi ngay lập tức, không cần mở modal, toast **"Đã cập nhật"**

2 Bấm **"Sửa"** món còn lại -> đổi **Giá** (ví dụ `35000` -> `40000`) -> **Lưu** -> toast **"Đã lưu món"**

3 Bấm **"Sửa"** ở menu (nút cạnh tên menu trong panel chi tiết) -> đổi **Tên menu** hoặc **Mô tả** -> **Lưu** -> toast **"Đã cập nhật menu"**

4 (Tùy chọn) Đổi **Trạng thái** menu từ "Nháp" sang "Hoạt động" để demo action `ACTIVE` xuất hiện riêng trong lịch sử

5 Bấm **"Xóa"** 1 món để demo hành động `DELETE`-xác nhận món biến mất khỏi bảng

### Bước 5-Xem lịch sử thay đổi
1 Từ panel chi tiết menu, bấm **"Xem tất cả"** ở khối "LỊCH SỬ THAY ĐỔI" (hoặc vào thẳng `/admin/MenuManagement/ChangeHistory`) -> trang tự chọn đúng menu vừa thao tác

2 Quan sát timeline liệt kê đúng thứ tự các hành động vừa làm ở Bước 2–4, dòng mới nhất có badge **"hiện tại"**

3 Demo lọc theo **người dùng** (chọn đúng tài khoản đang đăng nhập)

4 Demo lọc theo **hành động**: chọn lần lượt "Thêm mới", "Cập nhật", "Xóa", "Kích hoạt", "Ngưng" -> timeline chỉ còn đúng loại đã chọn

5 Demo lọc theo **khoảng ngày** (Từ ngày/Đến ngày) và theo **từ khóa** (gõ tên menu hoặc tên món)

6 Bấm vào dòng **"Cập nhật menu"** (bước sửa tên/mô tả) -> mở modal chi tiết, chỉ đúng dòng **"Cập nhật <field>: giá trị cũ -> giá trị mới"**

7 Bấm vào dòng **"Cập nhật món"** (bước sửa giá) -> chỉ bảng trước/sau, món vừa đổi giá được highlight (`changed = true`), món không đổi thì không highlight

8 Bấm vào dòng **"Bật/Tắt hiện có"** (bước toggle còn/hết hàng) -> chỉ mục thay đổi trạng thái riêng (không lẫn với thay đổi giá
)
9 Bấm vào dòng **"Xóa món"** -> chỉ món đó đã biến mất khỏi bảng "sau" so với bảng "trước"

10  **"Xuất báo cáo"** và **"Khôi phục phiên bản này" chưa làm xong hihi**  

### Bước 6-Dọn dữ liệu sau demo
1 Xóa các món demo đã thêm

2 Xóa menu demo (`MENU-DEMO-01`) qua nút xóa ở danh sách/chi tiết menu

3 Kiểm tra lại 4 thẻ thống kê ở trang danh sách trở về đúng số liệu trước khi demo

## 6 ???

- Không có rate-limit/validate nâng cao ngoài check field bắt buộc-giống pattern chung các controller CMS khác trong dự án
- `created_by`/`updated_by` cố định `0`; nếu bảng `action_log` bị xóa/mất thì không còn cách nào truy ngược "ai đã sửa" cho các bản ghi menu/món
- Diff lịch sử dựa 100% vào JSON đã lưu tại thời điểm ghi log, không versioning-đổi cấu trúc field sau này cần cân nhắc ảnh hưởng tới log cũ
- Nút Xuất báo cáo, Khôi phục phiên bản: còn demo, chưa có logic thật
                                                                       

