# Report 3 §5.1 — Business Rules (Final, English + Vietnamese)

Cập nhật 18/11/2026: gồm **128 BR** theo phạm vi và các quyết định hiện hành. Các quy tắc cùng mục đích đã được gộp; mã BR được đánh lại. Tra mã trong tài liệu cũ tại [bảng đối chiếu BR](DOI_CHIEU_BUSINESS_RULES_CU_MOI.md).

## 1. AUTH

### BR-1

**English:** Only Admin may create Farm Owner, Technician and Expert accounts. Self-registration and account creation by a Farm Owner are not allowed.

**Tiếng Việt:** Chỉ Admin được tạo tài khoản Farm Owner, KTV và Expert. Người dùng không được tự đăng ký; Farm Owner không được tự tạo tài khoản nhân sự.

### BR-2

**English:** Each Technician and Expert belongs to exactly one managing Farm Owner, who must be ACTIVE when the staff account is created. Admin and Farm Owner accounts have no managing Owner.

**Tiếng Việt:** Mỗi KTV và Expert thuộc đúng một Farm Owner quản lý; Owner này phải ACTIVE khi tạo tài khoản nhân sự. Tài khoản Admin và Farm Owner không có Owner quản lý.

### BR-3

**English:** An invited account starts in PENDING_ACTIVATION and becomes ACTIVE only after email verification and completion of the required profile and password. Preparing an invitation does not activate the account.

**Tiếng Việt:** Tài khoản được mời bắt đầu ở PENDING_ACTIVATION, chỉ thành ACTIVE sau khi xác minh email và hoàn tất hồ sơ, mật khẩu bắt buộc. Gửi lời mời không tự kích hoạt tài khoản.

### BR-4

**English:** Activation invitations contain a Web activation link with the email prefilled and an App link for Farm Owners and Technicians, without an OTP. Admin invitation resending has no separate 60-second wait; the recipient requests an OTP separately under the OTP limits.

**Tiếng Việt:** Thư mời chứa liên kết Web có điền sẵn email, thêm liên kết App cho Farm Owner, KTV, không có OTP. Admin gửi lại lời mời không chịu mốc chờ riêng 60 giây; người nhận yêu cầu OTP riêng theo giới hạn OTP.

### BR-5

**English:** An OTP lasts 10 minutes, permits at most five failed attempts and has a 60-second resend interval. Verification grants a single-use action valid for 10 minutes. Public OTP responses must not reveal account existence or status.

**Tiếng Việt:** OTP có hạn 10 phút, tối đa năm lần nhập sai và chỉ được yêu cầu lại sau 60 giây. Xác minh thành công cấp quyền thực hiện hành động một lần trong 10 phút. Phản hồi yêu cầu OTP không tiết lộ tài khoản có tồn tại hay trạng thái tài khoản.

### BR-6

**English:** Login requires a UUID v4 device identifier kept stable by the client. Logging in again replaces the previous refresh session for that account and device, while other devices remain unchanged; refreshing replaces the refresh token rather than extending the old token.

**Tiếng Việt:** Đăng nhập phải có mã thiết bị UUID v4 được client lưu ổn định. Đăng nhập lại thay phiên refresh cũ của cùng tài khoản, thiết bị và giữ các thiết bị khác; làm mới phiên phải thay refresh token, không kéo dài token cũ.

### BR-7

**English:** Only ACTIVE accounts may access authenticated functions. Blocking or deactivating an account revokes its existing sessions; logging out revokes the current session. A changed account status must still be checked when accessing protected resources.

**Tiếng Việt:** Chỉ tài khoản ACTIVE được dùng chức năng cần đăng nhập. Khóa hoặc vô hiệu hóa tài khoản sẽ thu hồi các phiên hiện có; đăng xuất thu hồi phiên đang dùng. Khi truy cập dữ liệu được bảo vệ vẫn phải kiểm tra trạng thái tài khoản hiện tại.

### BR-8

**English:** An ACTIVE Farm Owner, Technician or Expert may update their own full name, phone and avatar. Email, role and managing Owner cannot change after activation; staff and farm ownership transfers are outside scope.

**Tiếng Việt:** Farm Owner, KTV và Expert ACTIVE được sửa họ tên, số điện thoại, ảnh đại diện của mình. Sau kích hoạt không đổi email, vai trò hoặc Owner quản lý; chuyển nhân sự giữa Owner và chuyển quyền sở hữu trại nằm ngoài phạm vi.

### BR-9

**English:** Passwords have at least six characters and at most 72 UTF-8 bytes. Changing requires the correct current password and a different replacement, with a new current-device session; resetting requires email verification. Both revoke old sessions; first activation does not require revocation.

**Tiếng Việt:** Mật khẩu có ít nhất sáu ký tự, tối đa 72 byte UTF-8. Đổi phải đúng mật khẩu cũ, dùng mật khẩu khác và cấp phiên mới cho thiết bị hiện tại; đặt lại cần xác minh email. Cả hai thu hồi phiên cũ; kích hoạt lần đầu không cần thu hồi.

### BR-10

**English:** Staff assigned to a PLANNING or ACTIVE season must be replaced before deactivation. A Farm Owner cannot be deactivated while managing ACTIVE staff or owning a PLANNING or ACTIVE season.

**Tiếng Việt:** Nhân sự đang phụ trách vụ PLANNING hoặc ACTIVE phải được thay thế trước khi vô hiệu hóa. Không vô hiệu hóa Farm Owner còn nhân sự ACTIVE hoặc còn vụ PLANNING hay ACTIVE.

### BR-11

**English:** Account emails are unique, normalized to lowercase without surrounding spaces, ASCII-only and at most 254 characters. Validation and operational errors shown to users must be in Vietnamese across Web, App and API responses.

**Tiếng Việt:** Email tài khoản là duy nhất, được bỏ khoảng trắng đầu cuối, chuyển chữ thường, chỉ dùng ký tự ASCII và tối đa 254 ký tự. Lỗi nhập liệu và lỗi thao tác hiển thị cho người dùng phải bằng tiếng Việt, thống nhất Web, App và phản hồi API.

### BR-12

**English:** Expired refresh sessions and verification challenges may be deleted only after all applicable expiry and revocation, consumption or supersession times have passed by at least 30 days. This cleanup must not delete business history or notifications.

**Tiếng Việt:** Chỉ dọn phiên refresh và yêu cầu xác minh khi mọi hạn liên quan, cùng mốc thu hồi, sử dụng hoặc thay thế, đều đã qua ít nhất 30 ngày. Việc dọn này không được xóa lịch sử nghiệp vụ hoặc thông báo.

## 2. ADMIN

### BR-13

**English:** Admin manages system accounts, knowledge documents and aggregate statistics. Admin cannot operate farms, approve protocols, resolve cases, assess AI predictions or retrain the AI model.

**Tiếng Việt:** Admin quản lý tài khoản hệ thống, tài liệu tri thức và xem thống kê tổng hợp. Admin không được vận hành trại, duyệt phác đồ, kết luận ca bệnh, đánh giá dự đoán AI hoặc huấn luyện lại mô hình.

### BR-14

**English:** Admin may correct an email or resend an invitation only for a PENDING_ACTIVATION account. Correcting the email invalidates its old verification grants; resending alone does not. Failed invitation delivery must report that the account or email was saved but the invitation was not sent. Account-status changes retain actor, time and reason.

**Tiếng Việt:** Admin chỉ sửa email hoặc gửi lại lời mời khi tài khoản PENDING_ACTIVATION. Sửa email làm mất hiệu lực các mã xác minh cũ; chỉ gửi lại lời mời thì không. Nếu gửi thất bại, phải báo rõ tài khoản hoặc email đã lưu nhưng chưa gửi được thư. Đổi trạng thái tài khoản phải lưu người đổi, thời điểm và lý do.

## 3. FARM

### BR-15

**English:** Each farm belongs to one Farm Owner and has a separate logical inventory. The Owner may manage only their own farms and their ponds, seasons, products and stock.

**Tiếng Việt:** Mỗi trại thuộc một Farm Owner và có kho logic riêng. Owner chỉ được quản lý trại của mình cùng ao, vụ, vật tư và tồn kho thuộc các trại đó.

### BR-16

**English:** Farms, ponds, suppliers and production templates may be permanently deleted only when no business reference requires retaining them. Otherwise, retain their history and use deactivation where allowed. Product deletion follows the separate material-reference rules.

**Tiếng Việt:** Trại, ao, nhà cung cấp và mẫu nuôi chỉ được xóa vĩnh viễn khi không còn tham chiếu nghiệp vụ cần giữ. Nếu đã có tham chiếu thì giữ lịch sử và ngừng hoạt động khi đủ điều kiện. Xóa vật tư áp dụng quy tắc tham chiếu vật tư riêng.

### BR-17

**English:** Pond area, depth and usable water volume must be positive. Volume cannot exceed area × depth when both are known; if omitted, calculate it from those dimensions and round to two decimal places.

**Tiếng Việt:** Diện tích, độ sâu và thể tích nước sử dụng của ao phải dương. Thể tích không vượt diện tích × độ sâu khi có đủ dữ liệu; nếu bỏ trống thì tính theo hai kích thước này, làm tròn hai số thập phân.

### BR-18

**English:** A pond with a PLANNING or ACTIVE season cannot change its pond type or enter MAINTENANCE. Historical season data must stay linked to its original pond.

**Tiếng Việt:** Ao có vụ PLANNING hoặc ACTIVE không được đổi loại ao hoặc chuyển MAINTENANCE. Dữ liệu vụ trước vẫn phải gắn với ao ban đầu.

## 4. SEASON

### BR-19

**English:** A season starts in PLANNING and may be created only in an AVAILABLE aquaculture pond of an ACTIVE farm. Each pond has at most one PLANNING or ACTIVE season; preparation does not activate it.

**Tiếng Việt:** Vụ bắt đầu ở PLANNING và chỉ được tạo tại ao nuôi AVAILABLE của trại ACTIVE. Mỗi ao có tối đa một vụ PLANNING hoặc ACTIVE; chuẩn bị dữ liệu không tự kích hoạt vụ.

### BR-20

**English:** Each season specifies either whiteleg shrimp or black tiger shrimp. Its production template, protocols and water-warning ranges must match that shrimp type.

**Tiếng Việt:** Mỗi vụ chọn tôm thẻ chân trắng hoặc tôm sú. Mẫu nuôi, phác đồ và ngưỡng cảnh báo nước áp dụng phải phù hợp loại tôm của vụ.

### BR-21

**English:** Only the Farm Owner may activate a season, after confirming its actual stocking date, positive initial count, current ACTIVE Technician and Expert, and an APPROVED production protocol. The stocking date cannot be in the future.

**Tiếng Việt:** Chỉ Farm Owner được kích hoạt vụ sau khi xác nhận ngày thả thực tế, số giống ban đầu dương, KTV và Expert ACTIVE đang phụ trách, cùng phác đồ nuôi APPROVED. Ngày thả không được ở tương lai.

### BR-22

**English:** The actual stocking date is DOC1, counted by Vietnam calendar days. Late activation requires a reason and retains that actual date; submission, approval or activation never resets DOC. Unrecorded periods are missing data, not zero activity.

**Tiếng Việt:** Ngày thả thực tế là DOC1, tính theo ngày Việt Nam. Kích hoạt muộn phải có lý do và giữ ngày thả thật; gửi, duyệt phác đồ hoặc kích hoạt không đặt lại DOC. Khoảng chưa ghi nhận là thiếu dữ liệu, không phải không có hoạt động.

### BR-23

**English:** Seasons begin with small post-larvae; initial count and declared density must be positive. Expected and actual end dates cannot precede stocking. Initial biomass or shrimp weight must not be invented to replace later measurements.

**Tiếng Việt:** Vụ bắt đầu bằng thả tôm giống nhỏ; số giống và mật độ khai báo phải dương. Ngày kết thúc dự kiến, thực tế không được trước ngày thả. Không tự đặt sinh khối hoặc trọng lượng giống để thay số đo về sau.

### BR-24

**English:** Only the Farm Owner assigns or replaces season personnel. Each season has at most one current Technician and one current Expert; both must be ACTIVE, have the correct role and belong to that Owner.

**Tiếng Việt:** Chỉ Farm Owner được phân công hoặc thay nhân sự vụ. Mỗi vụ có tối đa một KTV và một Expert đương nhiệm; nhân sự phải ACTIVE, đúng vai trò và thuộc Owner đó.

### BR-25

**English:** Personnel replacement transfers open season tasks and unresolved cases to the appropriate replacement. Previous authorship and assignment history remain unchanged; operational permissions and new notices follow the current assignment.

**Tiếng Việt:** Thay nhân sự phải chuyển việc đang mở của vụ và ca chưa khép cho người thay thế phù hợp. Không đổi người tạo bản ghi cũ hoặc lịch sử phân công; quyền thao tác và thông báo mới theo người đang phụ trách.

### BR-26

**English:** Only the Farm Owner may cancel a PLANNING or ACTIVE season, with a reason; FINAL harvest completes an ACTIVE season. Both stop new operations and cancel unexecuted schedules. Closed seasons retain history and accept no new harvests or pond operations.

**Tiếng Việt:** Chỉ Farm Owner được hủy vụ PLANNING hoặc ACTIVE, kèm lý do; thu FINAL hoàn thành vụ ACTIVE. Cả hai dừng vận hành mới và hủy lịch chưa làm. Vụ đã đóng giữ lịch sử, không nhận thêm thu hoạch hoặc vận hành ao.

### BR-27

**English:** Season closure completes applied ACTIVE/PAUSED protocols with a closure reason and cancels unapplied open plans. Unresolved cases close administratively, distinct from clinical recovery; existing clinical conclusions remain unchanged. Old tasks may still be completed or cancelled.

**Tiếng Việt:** Đóng vụ chuyển phác đồ đã áp dụng ACTIVE/PAUSED sang COMPLETED với lý do đóng vụ và hủy các kế hoạch còn mở chưa áp dụng. Ca chưa khép được đóng hành chính, khác kết luận khỏi bệnh; giữ kết luận chuyên môn đã có. Việc cũ vẫn được hoàn tất hoặc hủy.

### BR-28

**English:** Shrimp and season operations cannot be transferred between ponds or seasons. Measurements, schedules, executions, cases and harvests must refer to the correct original season.

**Tiếng Việt:** Không chuyển tôm hoặc nghiệp vụ của vụ giữa các ao hay các vụ. Số đo, lịch, thực hiện, ca bệnh và thu hoạch phải gắn đúng vụ ban đầu.

## 5. TEMPLATE

### BR-29

**English:** A production template is reusable and separate from a season protocol. Applying it copies its content and records the source name and version; later template edits do not change the created protocol.

**Tiếng Việt:** Mẫu nuôi là kế hoạch dùng lại, tách biệt với phác đồ của vụ. Áp dụng mẫu sẽ sao chép nội dung, lưu tên và phiên bản nguồn; sửa mẫu về sau không đổi phác đồ đã tạo.

### BR-30

**English:** An ACTIVE Expert may manage templates in ACTIVE farms of their managing Owner without a season assignment. New application requires an active template from the same farm and a compatible shrimp type; deactivation does not stop previously created protocols.

**Tiếng Việt:** Expert ACTIVE được quản lý mẫu tại trại ACTIVE của Owner quản lý mình, không cần phân công vụ. Áp dụng mới phải chọn mẫu đang bật, cùng trại và đúng loại tôm; tắt mẫu không dừng phác đồ đã tạo trước đó.

### BR-31

**English:** Production templates cannot contain antibiotic products. Catalogue selections and proposed materials must satisfy the shared material rules before the template can be used.

**Tiếng Việt:** Mẫu nuôi không được chứa vật tư có kháng sinh. Vật tư có sẵn và đề xuất trong mẫu phải đáp ứng quy tắc vật tư dùng chung trước khi mẫu được áp dụng.

### BR-32

**English:** Templates and season protocols use the same stage–meal–material structure and dosing rules. Stages must have valid, non-overlapping day ranges; submission cannot contain empty stages, empty meals or items without a planned time. Descriptions and application notes are optional.

**Tiếng Việt:** Mẫu và phác đồ theo vụ dùng chung cấu trúc giai đoạn–cữ–vật tư và quy tắc liều. Khoảng ngày các giai đoạn phải hợp lệ, không chồng nhau; khi gửi duyệt không có giai đoạn rỗng, cữ rỗng hoặc mục thiếu giờ. Mô tả, điều kiện áp dụng là tùy chọn.

## 6. PROTOCOL

### BR-33

**English:** Only the current assigned Expert may author and submit a season protocol. Production belongs to a PLANNING or ACTIVE season; treatment belongs to an unresolved disease case in an ACTIVE season.

**Tiếng Việt:** Chỉ Expert đang được phân công được soạn và gửi phác đồ của vụ. Phác đồ nuôi thuộc vụ PLANNING hoặc ACTIVE; điều trị thuộc ca chưa khép trong vụ ACTIVE.

### BR-34

**English:** Production may be prepared and approved during PLANNING. Approval of a replacement supersedes the prior applicable production version; activation still requires an eligible season without treatment or independent holds. Use current and future DOC, without making up elapsed occurrences or adding them to later doses.

**Tiếng Việt:** Phác đồ nuôi được chuẩn bị, duyệt khi vụ PLANNING. Duyệt bản thay thế chuyển bản nuôi áp dụng trước sang SUPERSEDED; chạy mới vẫn cần vụ đủ điều kiện, không bị điều trị hoặc giữ độc lập chặn. Dùng DOC hiện tại, tương lai, không sinh bù hay cộng dồn cữ cũ.

### BR-35

**English:** A new version starts in DRAFT. DRAFT and REJECTED content may be edited; submission requires at least one valid operation and a complete plan, then changes the version to PENDING_APPROVAL. Rejection does not permanently delete the submitted version.

**Tiếng Việt:** Bản mới bắt đầu ở DRAFT. DRAFT và REJECTED được sửa; gửi duyệt phải có ít nhất một hoạt động hợp lệ và kế hoạch đầy đủ, sau đó thành PENDING_APPROVAL. Bản đã gửi bị từ chối không được xóa cứng.

### BR-36

**English:** Only the Farm Owner may approve or reject a PENDING_APPROVAL protocol of their farm. Rejection requires a reason; the Expert cannot approve their own instructions.

**Tiếng Việt:** Chỉ Farm Owner được duyệt hoặc từ chối phác đồ PENDING_APPROVAL của trại mình. Từ chối bắt buộc có lý do; Expert không được tự duyệt chỉ định.

### BR-37

**English:** Pending, approved, effective and terminated versions cannot have their prescribed content overwritten. Changed instructions require a new version. Submission and review history must preserve the instructions and materials already relied upon, together with decisions, actors, times and reasons.

**Tiếng Việt:** Không sửa đè chỉ định của bản đang chờ duyệt, đã duyệt, đang có hiệu lực hoặc đã kết thúc. Đổi chỉ định phải tạo bản mới. Lịch sử gửi và duyệt phải giữ được nội dung, vật tư đã làm căn cứ cùng quyết định, người thực hiện, thời điểm và lý do.

### BR-38

**English:** Versions form a numbered chain for the same protocol type and season or case. Only the last DRAFT, never submitted or reviewed and without schedules or successor references, may be permanently deleted; its unused version number may then be reused.

**Tiếng Việt:** Phiên bản tạo thành chuỗi theo cùng loại và vụ hoặc ca. Chỉ nháp cuối, chưa từng gửi hoặc duyệt, chưa có lịch hay bản kế tiếp tham chiếu mới được xóa cứng; số phiên bản chưa công bố đó được dùng lại.

### BR-39

**English:** Each season has at most one ACTIVE protocol across production and treatment. One APPROVED production version per season and one APPROVED treatment version per case may coexist while waiting to take effect.

**Tiếng Việt:** Mỗi vụ có tối đa một phác đồ ACTIVE cho cả nuôi và điều trị. Một bản nuôi APPROVED của vụ và một bản điều trị APPROVED của ca được cùng tồn tại khi chờ có hiệu lực.

### BR-40

**English:** Approving a new treatment version immediately supersedes an older approved version that has not started. An ACTIVE predecessor continues until the new approved start or its own end, whichever comes first; takeover cancels only its unexecuted schedules and preserves actual use.

**Tiếng Việt:** Duyệt bản điều trị mới thay ngay bản APPROVED cũ chưa bắt đầu. Bản ACTIVE cũ chạy đến mốc bản mới hoặc hết liệu trình của nó, tùy mốc nào đến trước; khi tiếp quản chỉ hủy lịch chưa làm, giữ thực dùng.

### BR-41

**English:** Expert proposals do not create catalogue products automatically. Before approval, the Owner must create missing products and manufacturers and link each proposal to the correct product. Matching only the name and stock unit does not prove it is the same material.

**Tiếng Việt:** Đề xuất của Expert không tự tạo vật tư danh mục. Trước khi duyệt, Owner phải tạo vật tư, NSX còn thiếu và liên kết từng đề xuất với đúng vật tư. Chỉ trùng tên và đơn vị kho chưa đủ để coi là cùng vật tư.

### BR-42

**English:** During proposal resolution, the Owner may add the new product’s stock threshold and the new manufacturer’s contact details. Changing the proposed identity, manufacturer, packaging or technical instructions requires rejection for the Expert to revise and resubmit.

**Tiếng Việt:** Khi xử lý đề xuất, Owner được bổ sung ngưỡng tồn của vật tư mới và thông tin liên hệ NSX mới. Đổi nhận dạng, NSX, quy cách hoặc chỉ dẫn chuyên môn phải từ chối để Expert sửa và gửi lại.

## 7. DOSE

### BR-43

**English:** Production templates, production protocols and treatment protocols use an Expert-defined allowed quantity variance from 0% to 100%. The threshold is for comparing actual use with the plan, not automatic authorization to change a prescription.

**Tiếng Việt:** Mẫu nuôi, phác đồ nuôi và điều trị dùng ngưỡng sai lệch lượng do Expert đặt trong khoảng 0%–100%. Ngưỡng dùng để đối chiếu thực tế với kế hoạch, không tự cấp quyền thay đổi đơn thuốc.

### BR-44

**English:** Biomass-based dosing is allowed only from actual culture DOC30 for both production and treatment. Treatment days are not culture days; split instructions whose occurrences cross the DOC30 boundary.

**Tiếng Việt:** Cả nuôi và điều trị chỉ dùng liều theo sinh khối từ DOC30 thực tế của vụ. Ngày điều trị không phải tuổi nuôi; chỉ định có các lần dùng đi qua DOC30 phải được tách cho phù hợp.

### BR-45

**English:** FEEDING belongs to meals; CHEMICAL belongs to environmental treatment; MEDICINE/MINERAL may use a compatible route. Meal items use fixed or eligible biomass dosing; environmental items use fixed or water-volume dosing. OTHER uses fixed quantity only. Dose units must match the product’s declared conversion.

**Tiếng Việt:** FEEDING thuộc cữ ăn, CHEMICAL thuộc xử lý môi trường; MEDICINE/MINERAL dùng đường phù hợp đã khai. Trong cữ dùng lượng cố định hoặc sinh khối đủ điều kiện; xử lý môi trường dùng lượng cố định hoặc thể tích nước. OTHER chỉ dùng cố định. Đơn vị liều phải khớp quy đổi vật tư.

### BR-46

**English:** Only daily fixed-quantity FEEDING in kg or g may have a fixed daily increase within its prescribed range, at any DOC and in either protocol type. Keep the original dose anchor; other materials and biomass-based doses never receive this increase. The Expert checks total daily and course doses before submission.

**Tiếng Việt:** Chỉ FEEDING cố định bằng kg hoặc g, lặp hằng ngày, được tăng lượng cố định theo ngày trong khoảng đã chỉ định, ở mọi DOC và cả hai loại phác đồ. Giữ mốc liều gốc; vật tư khác và liều sinh khối không được cộng tăng tự động. Expert kiểm tra tổng liều ngày, liệu trình trước khi gửi.

### BR-47

**English:** Every template and protocol item has an execution window in whole minutes, defaulting to 30 and at least 10. Its deadline equals the planned occurrence time plus that window. This is a duration, not the actual execution time or a requirement to start 10 minutes after editing.

**Tiếng Việt:** Mỗi mục trong mẫu và phác đồ có khoảng thực hiện tính bằng số phút nguyên, mặc định 30, tối thiểu 10. Hạn cữ bằng giờ dự kiến cộng khoảng này. Đây là độ dài khoảng thực hiện, không phải giờ thực dùng hay yêu cầu bắt đầu sau lúc sửa 10 phút.

## 8. SCHEDULE

### BR-48

**English:** Operational schedules require an ACTIVE protocol, ACTIVE season and ACTIVE farm. APPROVED records Owner approval only; effectiveness must still be checked at the action time, even if a background job has not yet updated the displayed status.

**Tiếng Việt:** Sinh và thực hiện lịch cần phác đồ ACTIVE, vụ ACTIVE, trại ACTIVE. APPROVED chỉ ghi nhận Owner đã duyệt; khi thao tác vẫn phải kiểm tra hiệu lực thực tế dù job chưa cập nhật trạng thái hiển thị.

### BR-49

**English:** Generate only the remainder of today and the next two Vietnam calendar days. Treatment recovery may create an original occurrence still within its execution window, including across midnight; never shift doses, make up expired occurrences or recreate cancelled past slots.

**Tiếng Việt:** Chỉ sinh phần còn lại hôm nay và hai ngày Việt Nam tiếp theo. Phục hồi điều trị được sinh cữ gốc còn trong khoảng thực hiện, kể cả qua nửa đêm; không dời liều, bù cữ hết hạn hoặc sinh lại cữ quá khứ đã hủy.

### BR-50

**English:** An item and occurrence time have at most one non-cancelled schedule. Cancelled schedules retain their reason, actor or system origin and time; they never return to PLANNED. Completed occurrences cannot be regenerated or executed twice.

**Tiếng Việt:** Cùng mục và thời điểm chỉ có tối đa một lịch chưa hủy. Lịch hủy phải giữ lý do, người hoặc hệ thống thực hiện, thời điểm và không trở lại PLANNED. Cữ hoàn thành không được sinh hoặc thực hiện lần hai.

### BR-51

**English:** Missing, stale or invalid calculation inputs block only the affected occurrences. Notify responsible users and retry when valid data becomes available; do not assume biomass, water volume, quantity or a completed operation to fill the gap.

**Tiếng Việt:** Thiếu, quá hạn hoặc sai căn cứ tính thì chặn các cữ bị ảnh hưởng. Báo người phụ trách và tính lại khi có dữ liệu hợp lệ; không tự giả định sinh khối, thể tích, lượng dùng hoặc cữ hoàn thành để lấp chỗ thiếu.

### BR-52

**English:** Occurrence quantity is fixed, dose/kg × biomass kg, dose/m³ × water m³, or biomass × percentage/100, converted to a compatible unit; biomass percentage yields mass. Retain the planned quantity, inputs, source and calculation time separately from actual use. Later data must not overwrite the saved calculation.

**Tiếng Việt:** Lượng mỗi cữ bằng lượng cố định, liều/kg × sinh khối kg, liều/m³ × nước m³ hoặc sinh khối × tỷ lệ/100, quy về đơn vị phù hợp; phần trăm sinh khối cho khối lượng. Lưu lượng kế hoạch, đầu vào, nguồn, giờ tính riêng với thực dùng. Dữ liệu mới không sửa đè phép tính đã lưu.

### BR-53

**English:** Changes in representative biomass, population, water volume or source validity require prompt reconciliation of affected future PLANNED schedules. Cancel old calculations and create valid replacements together; if no valid basis remains, cancel and alert. Do not alter completed, overdue or manually cancelled occurrences.

**Tiếng Việt:** Đổi sinh khối đại diện, quần thể, thể tích hoặc hiệu lực nguồn phải đối soát sớm lịch PLANNED tương lai bị ảnh hưởng. Hủy phép tính cũ và tạo lịch thay thế cùng lần xử lý; hết căn cứ thì hủy và báo. Không sửa cữ hoàn thành, quá hạn hoặc đã hủy tay.

### BR-54

**English:** An unfinished occurrence becomes overdue only after its deadline, without a separate operation status or recalculation from later data. After an applied production plan’s final deadline, it becomes COMPLETED and unrecorded schedules are cancelled; a never-applied expired plan is CANCELLED.

**Tiếng Việt:** Cữ chưa làm chỉ quá hạn sau hạn chót, không thêm trạng thái vận hành hay tính lại bằng dữ liệu đến sau. Qua hạn cuối, bản nuôi đã áp dụng thành COMPLETED và hủy lịch chưa ghi nhận; kế hoạch chưa từng áp dụng đã hết thời gian thì CANCELLED.

## 9. EXECUTION

### BR-55

**English:** Only the current Technician of an ACTIVE season may record its water and health observations, AI requests and operation executions. An old assignment or notification does not authorize new records.

**Tiếng Việt:** Chỉ KTV đương nhiệm của vụ ACTIVE được ghi nước, sức khỏe, yêu cầu AI và thực hiện vận hành của vụ. Phân công hoặc thông báo cũ không cấp quyền ghi mới.

### BR-56

**English:** Execution requires a PLANNED occurrence under a currently effective protocol and the exact approved product. A Technician cannot substitute another product; a technical substitution requires a new approved protocol version.

**Tiếng Việt:** Thực hiện cần lịch PLANNED thuộc phác đồ đang có hiệu lực và dùng đúng vật tư đã duyệt. KTV không được thay vật tư khác; thay vật tư theo chuyên môn phải có phiên bản phác đồ mới được duyệt.

### BR-57

**English:** Record a positive actual quantity separately from the plan. Every nonzero quantity difference requires a reason, including differences within the threshold. Display variance and reasons for the Expert, without per-execution review or a notification solely for exceeding the threshold.

**Tiếng Việt:** Ghi lượng thực dùng dương riêng với kế hoạch. Mọi chênh lệch khác 0 đều cần lý do, kể cả trong ngưỡng. Expert xem sai lệch và lý do trong chi tiết, không đánh giá từng lần hoặc nhận thông báo chỉ vì vượt ngưỡng.

### BR-58

**English:** Record the actual execution time, never a future time. Timing is compared with the original planned time and deadline; a late execution completes the occurrence with a late label while the protocol is still effective. Unperformed work must not be recorded as consumption.

**Tiếng Việt:** Phải ghi giờ thực hiện thật, không ghi giờ tương lai. Đối chiếu với giờ dự kiến và hạn gốc; làm muộn khi phác đồ còn hiệu lực vẫn hoàn thành cữ kèm nhãn thực hiện muộn. Chưa làm thì không ghi tiêu hao.

### BR-59

**English:** Creating an execution, issuing eligible stock and completing the schedule must succeed together. Each schedule has at most one execution; retrying the same successful request returns its existing result without deducting stock again.

**Tiếng Việt:** Ghi thực hiện, xuất hàng hợp lệ và hoàn thành lịch phải cùng thành công hoặc cùng hủy. Mỗi lịch tối đa một lần thực hiện; gửi lại đúng yêu cầu đã thành công chỉ trả kết quả cũ, không trừ kho thêm.

### BR-60

**English:** No new execution may be recorded after the protocol completes, stops or is superseded, even with a claimed earlier execution time. Keep past facts and stock movements unchanged; do not add an off-schedule or post-stop reconciliation workflow.

**Tiếng Việt:** Sau khi phác đồ hoàn thành, dừng hoặc bị thay thế thì khóa ghi thực hiện mới, kể cả khai giờ đã làm trước đó. Giữ nguyên thực dùng, giao dịch cũ; không mở thêm luồng đối soát dùng ngoài lịch hoặc sau dừng.

## 10. WATER

### BR-61

**English:** Water inputs must be within project limits: temperature 0–50 °C, pH 0–14 and non-negative dissolved oxygen, salinity, ammonia, nitrite, alkalinity and hydrogen sulphide. Reject values outside the input limits, separately from warning thresholds.

**Tiếng Việt:** Chỉ số nhập phải trong giới hạn đồ án: nhiệt độ 0–50 °C, pH 0–14; oxy hòa tan, độ mặn, amoniac, nitrit, độ kiềm, hydro sunfua không âm. Từ chối giá trị ngoài giới hạn nhập, tách biệt với ngưỡng cảnh báo.

### BR-62

**English:** Saved water readings cannot be edited. The current Technician of an ACTIVE season may void an incorrect record with a reason; keep the original, actor and time, and exclude it from current statistics and calculations.

**Tiếng Việt:** Không sửa chỉ số nước đã lưu. KTV đương nhiệm của vụ ACTIVE được hủy hiệu lực bản ghi sai có lý do; giữ bản gốc, người hủy, thời điểm và loại bản đó khỏi thống kê, tính toán hiện hành.

### BR-63

**English:** A valid reading outside the warning range for the season’s shrimp type is still saved and alerts the Owner, current Technician and Expert. The warning does not automatically change a protocol or disease case.

**Tiếng Việt:** Chỉ số nhập hợp lệ nhưng vượt ngưỡng cảnh báo của loại tôm vẫn được lưu và báo Owner, KTV, Expert đương nhiệm. Cảnh báo không tự đổi phác đồ hoặc ca bệnh.

## 11. HEALTH

### BR-64

**English:** Health records cannot be edited; correcting one requires the current Technician to void it with a reason while the season is ACTIVE. Sample count, average weight and length are positive when supplied; mortality, population and biomass estimates are non-negative. Exclude voided data from calculations.

**Tiếng Việt:** Không sửa nhật ký sức khỏe; KTV đương nhiệm sửa sai bằng hủy hiệu lực có lý do khi vụ ACTIVE. Số mẫu, trọng lượng, chiều dài trung bình phải dương khi nhập; số chết, quần thể và sinh khối ước tính không âm. Bản đã hủy không được dùng tính toán.

### BR-65

**English:** Biomass dosing uses the latest suitable, positive, non-voided source from the same season, at most 168 hours old at each occurrence. The source must follow the latest partial harvest and remain representative after population changes; newer non-representative data cannot justify a dose.

**Tiếng Việt:** Liều sinh khối dùng nguồn phù hợp mới nhất, dương, chưa hủy, cùng vụ và không quá 168 giờ tại từng cữ. Nguồn phải sau lần thu tỉa gần nhất, còn đại diện khi quần thể thay đổi; dữ liệu mới nhưng không đại diện không đủ làm căn cứ liều.

### BR-66

**English:** Daily comments or population-only updates do not renew a weight sample’s age. With positive population and average weight, biomass kg = population × weight g / 1000, rounded to three decimals. Missing inputs must remain unknown rather than become an invented estimate.

**Tiếng Việt:** Nhận xét hằng ngày hoặc chỉ cập nhật số con không làm mới tuổi số cân. Khi có số con và trọng lượng trung bình dương, sinh khối kg = số con × trọng lượng g / 1000, làm tròn ba số lẻ. Thiếu đầu vào thì để chưa xác định, không tự đặt ước tính.

### BR-67

**English:** Mortality records newly observed deaths for the observation period, not a repeatedly entered cumulative total. Estimated live population already represents survivors; those deaths must not be subtracted from it again.

**Tiếng Việt:** Số chết là số mới quan sát trong khoảng theo dõi, không nhập lại tổng lũy kế nhiều lần. Quần thể sống ước tính đã là số còn sống; không trừ số chết vào đó thêm lần nữa.

### BR-68

**English:** When an effective protocol needs biomass within the three-day window, remind its current Technician within 24 hours before the first occurrence lacking a valid source, once per source episode. Partial harvest, voiding or population changes invalidating the source require immediate reminders for affected occurrences. Do not require sampling exactly on DOC30 or create tasks automatically.

**Tiếng Việt:** Khi phác đồ có hiệu lực cần sinh khối trong cửa sổ ba ngày, nhắc KTV trong 24 giờ trước cữ đầu thiếu nguồn hợp lệ, một lần theo đợt nguồn. Thu tỉa, hủy nguồn hoặc đổi quần thể làm nguồn mất đại diện thì nhắc ngay cho cữ bị ảnh hưởng. Không bắt chài đúng DOC30 hoặc tự tạo task.

## 12. SUPPLIER

### BR-69

**English:** The supplier directory belongs to one Owner and is shared across that Owner’s farms. Suppliers are manufacturers, distributors or both; only manufacturers or both may be a product’s manufacturer, while any eligible type may sell a stock receipt.

**Tiếng Việt:** Danh bạ nhà cung cấp thuộc một Owner, dùng chung các trại của Owner đó. Có loại NSX, phân phối hoặc cả hai; chỉ NSX hoặc cả hai được làm NSX vật tư, còn mọi loại đủ điều kiện được bán hàng trên phiếu nhập.

### BR-70

**English:** New products and receipts require active suppliers within the Owner’s directory. The manufacturer must have the manufacturer role; a seller or receipt-code holder is not automatically the manufacturer. Supplier deactivation does not invalidate existing eligible products or alter history.

**Tiếng Việt:** Vật tư, phiếu nhập mới phải chọn nhà cung cấp đang hoạt động thuộc Owner. NSX phải đúng loại; bên bán hoặc đứng tên mã tiếp nhận không tự được coi là NSX. Tắt nhà cung cấp không làm mất hiệu lực vật tư đủ điều kiện đã có hoặc đổi lịch sử.

### BR-71

**English:** A supplier’s name and type are locked once business records reference it; contact information may still change. A referenced manufacturer cannot become distributor-only.

**Tiếng Việt:** Tên, loại nhà cung cấp bị khóa khi đã có tham chiếu nghiệp vụ; thông tin liên hệ vẫn được sửa. NSX đang được tham chiếu không được đổi thành chỉ phân phối.

## 13. PRODUCT

### BR-72

**English:** Only the Farm Owner manages catalogue products for their farms. Each product permanently belongs to one farm; its name and stock unit together must be unique within that farm.

**Tiếng Việt:** Chỉ Farm Owner quản lý vật tư danh mục của trại mình. Mỗi vật tư gắn cố định một trại; tổ hợp tên và đơn vị kho phải duy nhất trong trại đó.

### BR-73

**English:** Each product has an operational category and one declared regulatory type: feed, environment, dual_purpose or medicine. Regulatory classification follows its label and dossier, not the operational category alone.

**Tiếng Việt:** Mỗi vật tư có nhóm sử dụng và một loại pháp lý: feed, environment, dual_purpose hoặc medicine. Loại pháp lý theo nhãn, hồ sơ, không chỉ suy ra từ nhóm sử dụng.

### BR-74

**English:** Catalogue products and saved proposals require a manufacturer, ingredients, usage instructions, registration or receipt number, antibiotic declaration and one to three label images. Each product has one compliance dossier. HTTPS evidence links are optional and never replace required label information.

**Tiếng Việt:** Vật tư danh mục và đề xuất được lưu phải có NSX, thành phần, hướng dẫn, mã đăng ký hoặc tiếp nhận, khai báo kháng sinh và một đến ba ảnh nhãn. Mỗi vật tư có một hồ sơ tuân thủ. Link bằng chứng HTTPS là tùy chọn, không thay dữ liệu nhãn bắt buộc.

### BR-75

**English:** Feed, environment and dual-purpose dossiers use receipt codes 01-, 02- and 03- respectively, followed by six digits from 000001 to 999999. Medicines use the circulation registration number on their label. The declarant must match the code to the actual product and manufacturer.

**Tiếng Việt:** Hồ sơ feed, environment, dual_purpose lần lượt dùng mã 01-, 02-, 03- kèm sáu chữ số từ 000001 đến 999999. Thuốc dùng số đăng ký lưu hành trên nhãn. Người khai phải đối chiếu mã đúng vật tư, NSX thực tế.

### BR-76

**English:** Medicines require a non-negative withdrawal period; other materials require one when their instructions specify it. Missing required values are not zero. Antibiotics must be medicine and belong only in approved case-linked treatment; non-antibiotic medicines may appear in production when indicated.

**Tiếng Việt:** Thuốc phải có ngày ngừng không âm; vật tư khác phải khai khi hướng dẫn có yêu cầu. Thiếu giá trị bắt buộc không được coi là 0. Kháng sinh phải là medicine, chỉ dùng trong điều trị đã duyệt gắn ca; thuốc không kháng sinh được dùng trong nuôi khi chỉ định cho phép.

### BR-77

**English:** Stock units are KG, G, L, ML, PACK and BOTTLE, without PCS. PACK/BOTTLE require a positive declared conversion and compatible unit. Stock units and packaging conversions cannot change after stock movement; another package size requires another product.

**Tiếng Việt:** Đơn vị kho gồm KG, G, L, ML, PACK, BOTTLE, không dùng PCS. PACK/BOTTLE phải có lượng quy đổi dương và đơn vị phù hợp. Đã có nhập xuất thì không đổi đơn vị, quy đổi; quy cách khác phải tạo vật tư riêng.

### BR-78

**English:** Validate full dossiers and configured prohibited ingredients when creating or editing professional product data or proposals; OCR suggestions require human confirmation. Later steps check current eligibility and the accepted saved facts, without repeating dossier entry validation. Policy changes require central reassessment, not assumed regulatory certification.

**Tiếng Việt:** Kiểm tra đủ hồ sơ, thành phần cấm đã cấu hình khi tạo hoặc sửa thông tin chuyên môn vật tư, đề xuất; gợi ý OCR phải có người xác nhận. Bước sau kiểm tra điều kiện hiện tại và dữ liệu đã chấp nhận, không lặp kiểm tra nhập hồ sơ. Đổi chính sách phải rà tập trung, không tự coi là chứng nhận pháp lý.

### BR-79

**English:** Stock or operational history, or any protocol submission, locks product identity, professional data, dossier and label images, including after rejection. Products referenced only by templates or unpublished drafts may be edited or deleted after confirming impacts; retain prescription data, invalidate affected templates and notify Experts. Stale selections must be reconfirmed before saving or submitting.

**Tiếng Việt:** Có lịch sử kho, vận hành hoặc từng gửi phác đồ duyệt thì khóa nhận dạng, chuyên môn, hồ sơ, ảnh nhãn, kể cả sau từ chối. Chỉ nằm trong mẫu hoặc nháp chưa gửi thì được sửa, xóa sau xác nhận ảnh hưởng; giữ nội dung kê, tắt mẫu bị ảnh hưởng và báo Expert. Lựa chọn cũ phải xác nhận lại trước khi lưu, gửi.

### BR-80

**English:** The Owner may deactivate a product even when stock remains. This blocks further use and cancels its unexecuted schedules while retaining stock and history. Reactivation does not automatically restore cancelled schedules or activate affected templates.

**Tiếng Việt:** Owner được tắt vật tư kể cả còn tồn. Việc này chặn dùng tiếp, hủy lịch chưa thực hiện nhưng giữ tồn và lịch sử. Bật lại không tự khôi phục lịch đã hủy hoặc bật các mẫu bị ảnh hưởng.

### BR-81

**English:** The Owner may change a non-negative low-stock threshold without changing the prescription or requiring Expert review. A threshold-only change does not invalidate selected material revisions; any resulting shortage follows the normal inventory-alert policy.

**Tiếng Việt:** Owner được đổi ngưỡng tồn không âm mà không đổi chỉ định hoặc yêu cầu Expert xem lại phác đồ. Chỉ đổi ngưỡng không làm lựa chọn vật tư mất hiệu lực; nếu phát sinh thiếu thì xử lý theo cảnh báo kho.

## 14. INVENTORY

### BR-82

**English:** Each receipt records one delivery with an active product, eligible supplier, manufacturer lot, positive quantity, non-negative purchase price and expiry date. Receipts for the same product and manufacturer lot share the same expiry date.

**Tiếng Việt:** Mỗi phiếu nhập ghi một lần giao với vật tư hoạt động, nhà cung cấp đủ điều kiện, lô NSX, lượng dương, giá mua không âm và hạn dùng. Các lần nhập cùng vật tư, lô NSX phải cùng ngày hết hạn.

### BR-83

**English:** Operations consume eligible lots by earliest expiry, then earliest receipt, using the product’s declared stock conversion. Expired or undated stock is ineligible. A lot remains usable through its expiry date in Vietnam time; expiration alone does not remove ledger stock.

**Tiếng Việt:** Vận hành xuất lô đủ điều kiện theo hạn sớm nhất, cùng hạn thì lần nhập sớm hơn, theo quy đổi kho đã khai báo. Lô hết hoặc thiếu hạn không được dùng. Hàng dùng được hết ngày hết hạn theo giờ Việt Nam; hết hạn không tự xóa tồn sổ.

### BR-84

**English:** Stock cannot become negative. Keep movement history; correcting stock requires a reason and a new adjustment rather than editing an earlier receipt or issue. Quantities and costs must reconcile with the recorded movements.

**Tiếng Việt:** Tồn không được âm. Giữ lịch sử nhập xuất; sửa sai phải có lý do và ghi điều chỉnh mới, không sửa phiếu nhập hoặc xuất trước đó. Lượng, giá vốn phải đối soát được với giao dịch đã ghi.

### BR-85

**English:** Schedule generation neither reserves nor deducts stock. Pond consumption is issued only through a Technician’s execution, linked to that execution and season; actual recording checks stock and lot eligibility.

**Tiếng Việt:** Sinh lịch không giữ trước hoặc trừ kho. Tiêu hao vận hành ao chỉ xuất qua lần thực hiện của KTV, gắn đúng lần thực hiện và vụ; khi ghi mới kiểm tra đủ tồn, điều kiện lô.

### BR-86

**English:** Only the Owner records manual inventory movements. A manual stock-out selects a receipt balance, keeps its unit cost and requires a reason, without exceeding that balance. It is for disposal, return or non-pond use, not a substitute for season execution.

**Tiếng Việt:** Chỉ Owner ghi nhập xuất thủ công. Xuất thủ công phải chọn phần tồn của phiếu nhập, giữ giá vốn, có lý do và không vượt lượng còn. Dùng cho tiêu hủy, trả hoặc sử dụng ngoài ao, không thay việc ghi thực hiện của vụ.

### BR-87

**English:** Stock changes, threshold edits and expiry checks assess usable stock and alert responsible users once per shortage episode; recovery or deactivation ends it. Insufficient eligible stock blocks execution, never silently reduces quantity. Remind the Owner within seven days before lot expiry and on expiry, without automatically disposing of stock.

**Tiếng Việt:** Nhập xuất, sửa ngưỡng và kiểm tra hạn phải xét tồn dùng được, báo người phụ trách một lần mỗi đợt thiếu; đủ lại hoặc tắt vật tư thì hết đợt. Thiếu hàng hợp lệ phải chặn thực hiện, không tự giảm lượng. Nhắc Owner trong bảy ngày trước hạn lô và ngày hết hạn, không tự tiêu hủy.

## 15. CASE

### BR-88

**English:** Only the current Technician of an ACTIVE season creates a case, initially OPEN and assigned to its current Expert. Each season has at most one unresolved case; record the same illness episode there. Linked AI results and related cases must belong to that season.

**Tiếng Việt:** Chỉ KTV đương nhiệm của vụ ACTIVE tạo ca, ban đầu OPEN và giao Expert hiện tại. Mỗi vụ có tối đa một ca chưa khép; triệu chứng cùng đợt ghi chung ca. AI, ca liên quan được gắn phải thuộc cùng vụ.

### BR-89

**English:** The current Technician and Expert may exchange NORMAL responses and attachments freely on an unresolved case. Replies are conversation links, not information-request states. Chat does not change the case, activate treatment or release production holds; old response types remain historical only.

**Tiếng Việt:** KTV và Expert đương nhiệm được trao đổi NORMAL, đính kèm trên ca chưa khép. Trả lời tin chỉ là liên kết trao đổi, không quản lý trạng thái yêu cầu thông tin. Chat không đổi ca, kích hoạt điều trị hoặc gỡ tạm hoãn nuôi; loại phản hồi cũ chỉ để đọc lịch sử.

### BR-90

**English:** The case flow uses OPEN, IN_TREATMENT, MONITORING and RESOLVED. Waiting for chat replies is not a separate state. Approval alone does not mean treatment started; IN_TREATMENT follows actual protocol effectiveness, and MONITORING follows completed or stopped treatment without an effective successor.

**Tiếng Việt:** Ca dùng OPEN, IN_TREATMENT, MONITORING, RESOLVED. Chờ trả lời chat không là trạng thái riêng. Duyệt chưa có nghĩa đã điều trị; IN_TREATMENT theo phác đồ thực sự có hiệu lực, MONITORING sau điều trị hoàn thành hoặc dừng mà chưa có bản kế tiếp hiệu lực.

### BR-91

**English:** The current Expert may resolve an OPEN or MONITORING case with a conclusion only when no treatment remains ACTIVE and production holds are properly handled. Cancel unapplied plans and delete only eligible unpublished final drafts together with closure. RESOLVED is final; a later illness requires a new case.

**Tiếng Việt:** Expert đương nhiệm được khép ca OPEN/MONITORING có kết luận khi không còn điều trị ACTIVE và đã xử lý đúng tạm hoãn nuôi. Khi khép phải hủy kế hoạch chưa áp dụng, chỉ xóa nháp cuối chưa gửi đủ điều kiện. RESOLVED không mở lại; đợt bệnh sau tạo ca mới.

### BR-92

**English:** Only the Technician may raise EMERGENCY_ALERT on an unresolved case. Notify the responsible Expert and Owner; the alert itself does not stop a protocol. The Expert decides the technical response, while approval remains the Owner’s authority.

**Tiếng Việt:** Chỉ KTV được gửi EMERGENCY_ALERT trên ca chưa khép. Báo Expert phụ trách và Owner; báo khẩn không tự dừng phác đồ. Expert quyết định chuyên môn, quyền duyệt vẫn thuộc Owner.

## 16. TREATMENT

### BR-93

**English:** The Expert sets a future treatment start, and the Owner must approve before it. Stage one starts on treatment day one with at least one actual occurrence; no occurrence precedes the anchor, and the final stage day must contain an occurrence. Late approval requires revision, not automatic dose shifting.

**Tiếng Việt:** Expert đặt mốc điều trị tương lai, Owner phải duyệt trước mốc. Giai đoạn đầu bắt đầu ngày điều trị 1, có cữ thực tế; không cữ nào trước mốc và ngày cuối giai đoạn cuối phải có cữ. Duyệt trễ phải sửa, không tự dời liều.

### BR-94

**English:** Effective treatment pauses production and cancels all its unexecuted material schedules. Treatment may include feeding and care that must continue, using the shared authoring rules, but cannot import a production template. Water and health logging remain available.

**Tiếng Việt:** Điều trị có hiệu lực làm tạm hoãn nuôi, hủy toàn bộ lịch vật tư nuôi chưa làm. Phác đồ điều trị được có thức ăn, chăm sóc cần tiếp tục, dùng quy tắc soạn chung nhưng không nạp mẫu nuôi. KTV vẫn đo nước, ghi sức khỏe.

### BR-95

**English:** After the final occurrence deadline of the full approved course, treatment becomes COMPLETED and remaining unrecorded schedules are cancelled. Completion means elapsed course time, not full adherence or recovery. Without immediate effective continuation, the case becomes MONITORING and production stays held; notify the Expert, Owner and current Technician after saving completion.

**Tiếng Việt:** Qua hạn cữ cuối của toàn liệu trình đã duyệt, điều trị thành COMPLETED, hủy lịch chưa ghi nhận. Đây là hết thời gian, không khẳng định đủ cữ hoặc khỏi bệnh. Không có bản kế tiếp hiệu lực ngay thì ca MONITORING, nuôi vẫn hoãn; báo Expert, Owner, KTV hiện tại sau khi lưu hoàn tất.

### BR-96

**English:** The Expert may prepare and submit a next treatment version while the current one runs. It requires Owner approval and its own start; the case stays IN_TREATMENT only while some treatment is effective. A future approved successor does not fill an actual gap or release production holds.

**Tiếng Việt:** Expert được tạo, gửi bản điều trị tiếp theo khi bản hiện tại còn chạy. Bản mới cần Owner duyệt, có mốc riêng; ca chỉ giữ IN_TREATMENT khi còn điều trị thực sự hiệu lực. Bản duyệt chờ tương lai không lấp khoảng trống điều trị hoặc gỡ hoãn nuôi.

### BR-97

**English:** Only the current Expert may stop treatment with a reason and explicit production hold/resume choice. Unstarted APPROVED becomes CANCELLED, without claiming treatment began. Stopping ACTIVE produces ABORTED, cancels unexecuted schedules and moves the case to MONITORING if no other treatment is effective. Preserve actual use and notify Owner/Technician.

**Tiếng Việt:** Chỉ Expert đương nhiệm dừng điều trị có lý do, chọn giữ hoặc cho nuôi tiếp. APPROVED chưa bắt đầu thành CANCELLED, không coi là đã điều trị. Dừng ACTIVE thành ABORTED, hủy lịch chưa làm, ca về MONITORING nếu không còn điều trị khác hiệu lực. Giữ thực dùng, báo Owner/KTV.

### BR-98

**English:** Care decisions open only for an unresolved post-treatment suspension, not a new OPEN case. Choices are “Continue monitoring, keep production paused” or “Allow production to resume”. Monitoring is selectable once per episode, is highlighted in the conversation and notifies Owner/Technician; an eligible approved successor awaiting its start is shown separately.

**Tiếng Việt:** Quyết định chăm sóc chỉ mở khi còn đợt tạm hoãn sau điều trị cần xử lý, không mở ở ca mới OPEN. Có “Tiếp tục theo dõi, tạm hoãn phác đồ nuôi” hoặc “Cho phép phác đồ nuôi chạy tiếp”. Mỗi đợt chỉ chọn theo dõi một lần, làm nổi bật trong chat, báo Owner/KTV; bản nối tiếp đã duyệt đủ điều kiện đang chờ mốc được hiển thị riêng.

### BR-99

**English:** Resuming production requires a second confirmation and rechecking the current approved production version, remaining future occurrences and valid calculation inputs. Resume at current DOC without catch-up or restoring manual cancellations. If the plan has ended or cannot generate schedules, explain the cause and direct the Expert to the season’s production plan; approval does not remove independent holds.

**Tiếng Việt:** Cho nuôi tiếp cần xác nhận lần hai, kiểm tra lại đúng bản nuôi đã duyệt, cữ tương lai còn lại, căn cứ hợp lệ. Chạy từ DOC hiện tại, không bù cữ hoặc phục hồi lịch hủy tay. Hết kế hoạch hay không sinh được phải báo đúng lý do, dẫn Expert tới phác đồ nuôi của vụ; duyệt không tự gỡ giữ độc lập.

### BR-100

**English:** Clinical closure is blocked while suitable production remains held or is temporarily blocked by missing inputs or unavailable materials. If no applicable production plan remains, the Expert may explicitly confirm closure without resuming it, releasing only this episode’s holds. Owner season closure still uses its separate administrative reason.

**Tiếng Việt:** Chưa khép chuyên môn khi bản nuôi còn phù hợp đang hoãn hoặc chỉ tạm thiếu căn cứ, vật tư dùng được. Nếu thực sự không còn bản nuôi áp dụng được, Expert được xác nhận khép mà không chạy lại nuôi, chỉ gỡ giữ của đợt này. Owner đóng vụ vẫn dùng nguyên nhân hành chính riêng.

## 17. HARVEST

### BR-101

**English:** Only the Owner records harvests for their ACTIVE season. Weight is positive; harvest time is not before stocking or in the future. The project has no minimum DOC for harvest; all other eligibility and withdrawal conditions still apply.

**Tiếng Việt:** Chỉ Owner ghi thu hoạch vụ ACTIVE của mình. Khối lượng dương, giờ thu không trước thả giống hoặc ở tương lai. Đồ án không chặn thu chỉ vì chưa đủ tuổi nuôi tối thiểu; vẫn phải đủ điều kiện và hết thời gian ngừng.

### BR-102

**English:** PARTIAL harvest may repeat and requires positive harvested and remaining live counts; FINAL occurs once and completes the season. Counts exceeding the available population estimate require a correction reason, retaining actual harvest data rather than forcing it to fit the old estimate.

**Tiếng Việt:** Thu PARTIAL được lặp, phải có số con thu và sống còn lại dương; FINAL chỉ một lần, hoàn thành vụ. Số con vượt ước tính quần thể cần lý do điều chỉnh, giữ số thu thực tế thay vì ép khớp ước tính cũ.

### BR-103

**English:** Food-sale harvest must wait for the latest withdrawal end from recorded use: actual time + max(recorded, current withdrawal days) × 24 hours. Missing required withdrawal data blocks harvest. Product deactivation, treatment completion and partial harvest never erase that requirement.

**Tiếng Việt:** Thu bán thực phẩm phải chờ mốc ngừng muộn nhất từ thực dùng: giờ dùng + max(ngày ngừng đã ghi, hiện tại) × 24 giờ. Thiếu dữ liệu ngừng bắt buộc phải chặn thu. Tắt vật tư, hoàn thành điều trị hoặc thu tỉa không xóa yêu cầu này.

### BR-104

**English:** Dead shrimp are recorded as mortality, never commercial harvest. Withdrawal restrictions do not prevent reporting deaths or cancelling a lost season with a reason.

**Tiếng Việt:** Tôm chết ghi vào hao hụt, không ghi thành thu thương mại. Thời gian ngừng không chặn báo số chết hoặc hủy vụ mất đàn có lý do.

### BR-105

**English:** Harvest size equals known harvested count / weight kg; revenue equals weight × price/kg, rounded to two decimals. Missing count or price leaves the corresponding result unknown; a declared zero price gives zero revenue.

**Tiếng Việt:** Cỡ thu bằng số con thu đã biết / khối lượng kg; doanh thu bằng khối lượng × giá/kg, làm tròn hai số lẻ. Thiếu số con hoặc giá thì kết quả tương ứng chưa xác định; giá khai rõ 0 mới cho doanh thu 0.

### BR-106

**English:** A repeated harvest request cannot create another harvest. New harvests must follow the latest recorded harvest time, and recording earlier actual material use must not invalidate withdrawal compliance of an existing harvest.

**Tiếng Việt:** Gửi lại yêu cầu thu không được tạo thêm lần thu. Lần thu mới phải sau lần đã ghi gần nhất; ghi thực dùng có giờ trước đó không được làm lần thu đã lưu vi phạm thời gian ngừng.

### BR-107

**English:** Remind only the Owner about the expected season end three days before, on the date and once overdue, while the season is ACTIVE. Reminders do not declare harvest eligibility, close the season or replace an actual harvest record.

**Tiếng Việt:** Chỉ nhắc Owner về ngày kết thúc dự kiến trước ba ngày, đúng ngày và quá mốc một lần khi vụ ACTIVE. Lời nhắc không xác nhận được phép thu, không tự đóng vụ hoặc thay bản ghi thu hoạch thật.

## 18. TASK

### BR-108

**English:** Only the Owner assigns tasks to ACTIVE Technicians under their management. Season-linked tasks go to that season’s current Technician; farm-level tasks may use another eligible Technician of the same Owner.

**Tiếng Việt:** Chỉ Owner giao việc cho KTV ACTIVE thuộc mình. Việc gắn vụ phải giao KTV đương nhiệm của vụ; việc cấp trại được giao KTV đủ điều kiện khác của cùng Owner.

### BR-109

**English:** Tasks start PENDING; only the assignee progresses PENDING → IN_PROGRESS → COMPLETED, without skipping, reversing or reopening terminal states. An unfinished task past its deadline has an overdue label, not a separate status, and may still be completed.

**Tiếng Việt:** Việc bắt đầu PENDING; chỉ KTV được giao chuyển PENDING → IN_PROGRESS → COMPLETED, không bỏ bước, đi lùi hoặc mở lại trạng thái kết thúc. Việc chưa xong qua hạn có nhãn quá hạn, không là trạng thái riêng và vẫn được hoàn tất.

### BR-110

**English:** Only the Owner cancels PENDING/IN_PROGRESS tasks, with a reason and retained progress history. A new or changed deadline must be more than 10 minutes ahead. Once work starts, assignment and title remain fixed; completion cannot precede start.

**Tiếng Việt:** Chỉ Owner hủy việc PENDING/IN_PROGRESS, có lý do và giữ lịch sử tiến độ. Hạn tạo mới hoặc sửa phải cách hiện tại hơn 10 phút. Đã bắt đầu thì giữ người được giao, tiêu đề; giờ hoàn thành không trước bắt đầu.

### BR-111

**English:** Task completion may include up to five distinct HTTPS evidence images; evidence is optional. A start-progress request cannot submit completion evidence.

**Tiếng Việt:** Khi hoàn thành việc được kèm tối đa năm ảnh minh chứng HTTPS khác nhau; không bắt buộc có ảnh. Thao tác bắt đầu việc không được gửi minh chứng hoàn thành.

### BR-112

**English:** Remind the assignee once at created time + 50% of the duration to the current deadline; deadline edits retain the original creation anchor. Overdue reminders go once to Technician and Owner per task/deadline/assignee. Closed-season tasks remain eligible; after downtime, overdue reminders replace missed halfway reminders.

**Tiếng Việt:** Nhắc KTV một lần tại giờ tạo + 50% khoảng đến hạn hiện tại; sửa hạn vẫn giữ mốc tạo gốc. Quá hạn báo KTV, Owner một lần theo task/hạn/người được giao. Việc cũ của vụ đóng vẫn được nhắc; sau downtime, việc đã quá hạn không phát bù mốc 50%.

## 19. NOTIFICATION

### BR-113

**English:** Operational notices follow each event’s affected Owner and current staff, not Admin or unrelated accounts. Save notices only for committed business changes and avoid duplicate inbox entries when reprocessing the same event. Receiving a replacement notice does not extend the replaced staff member’s access.

**Tiếng Việt:** Thông báo vận hành theo Owner, nhân sự hiện tại bị ảnh hưởng của từng sự kiện, không gửi Admin hoặc tài khoản không liên quan. Chỉ báo thay đổi nghiệp vụ đã lưu thành công, không tạo trùng hộp thư khi xử lý lại. Nhận tin bị thay thế không kéo dài quyền nhân sự cũ.

### BR-114

**English:** An account reads only its own notifications; first-read time is saved once, and marking all read does not delete them. Opening a linked resource still requires current ownership, assignment or permitted historical access; a push or drawer never bypasses authorization.

**Tiếng Việt:** Tài khoản chỉ đọc thông báo của mình; thời điểm đọc đầu lưu một lần, đọc tất cả không xóa tin. Mở nội dung liên kết vẫn phải có quyền sở hữu, phân công hoặc xem lịch sử được phép; push hay drawer không bỏ qua kiểm tra quyền.

### BR-115

**English:** Device push registration belongs to an authenticated live session and requires notification permission. Session refresh preserves the binding; expired or revoked sessions are not delivery targets. Registration failure does not remove inbox access, and provider acceptance does not mean receipt or reading. Retry may reuse the same notification identity.

**Tiếng Việt:** Đăng ký push thiết bị gắn với phiên đăng nhập hợp lệ, cần quyền thông báo. Refresh giữ liên kết; phiên hết hạn hoặc thu hồi không còn là đích gửi. Đăng ký lỗi vẫn xem được hộp thư; dịch vụ chấp nhận gửi không có nghĩa đã nhận hoặc đọc. Gửi lại có thể dùng cùng mã thông báo.

### BR-116

**English:** Remind the current Technician at occurrence time and after its deadline without changing operation status. After downtime, do not replay old due notices; group still-relevant overdue occurrences by season. Time-based recovery must not repeat notices or automatically complete missed work.

**Tiếng Việt:** Nhắc KTV đương nhiệm khi đến giờ và qua hạn cữ, không đổi trạng thái vận hành. Sau downtime không phát lại tin đến giờ cũ; gom các cữ quá hạn còn phù hợp theo vụ. Phục hồi theo thời gian không được báo lặp hoặc tự hoàn thành việc đã lỡ.

## 20. AI

### BR-117

**English:** Only the current Technician of an ACTIVE season may request disease-sign detection with at least one shrimp image. Keep inputs and result or failure details. Private AI history remains with its requesting Technician; replacement does not transfer that private history.

**Tiếng Việt:** Chỉ KTV đương nhiệm vụ ACTIVE được yêu cầu nhận diện với ít nhất một ảnh tôm. Giữ đầu vào, kết quả hoặc lỗi. Lịch sử AI riêng thuộc KTV đã yêu cầu; thay nhân sự không chuyển lịch sử riêng này.

### BR-118

**English:** Detection uses Healthy, BG, WSSV and WSSV_BG. Confidence below 80% is UNRECOGNIZED and must not display a disease as identified. Recognition status is separate from technical request success or failure.

**Tiếng Việt:** Nhận diện gồm Healthy, BG, WSSV, WSSV_BG. Tin cậy dưới 80% là UNRECOGNIZED, không hiện bệnh như đã nhận diện. Trạng thái nhận diện tách biệt thành công hoặc thất bại kỹ thuật của yêu cầu.

### BR-119

**English:** AI confidence is not confirmed diagnosis, clinical accuracy or shrimp-species identification. Results are advisory and cannot create, resolve or change cases automatically; the Technician may manually link their result only to a case in the same season.

**Tiếng Việt:** Tin cậy AI không phải chẩn đoán xác nhận, độ chính xác lâm sàng hoặc nhận diện loài tôm. Kết quả chỉ tham khảo, không tự tạo, khép, đổi ca; KTV chủ động gắn kết quả của mình vào ca cùng vụ.

## 21. RAG

### BR-120

**English:** Each chatbot conversation belongs to one Technician and season and is private to its owner. New questions require an ACTIVE Technician currently assigned to a season that is not COMPLETED or CANCELLED.

**Tiếng Việt:** Mỗi hội thoại chatbot thuộc một KTV và vụ, chỉ chủ hội thoại được xem. Hỏi mới cần KTV ACTIVE đang được phân công vào vụ chưa COMPLETED hoặc CANCELLED.

### BR-121

**English:** Chatbot results are ANSWERED, NO_SOURCE, LOW_MATCH or ERROR, with clear source limitations or error information. Answers are advisory: the chatbot cannot execute operations, approve protocols, change case or season states, or replace the Expert.

**Tiếng Việt:** Kết quả chatbot là ANSWERED, NO_SOURCE, LOW_MATCH hoặc ERROR, phải nêu rõ hạn chế nguồn hay lỗi. Chatbot chỉ tư vấn, không thực hiện vận hành, duyệt phác đồ, đổi ca, vụ hoặc thay Expert quyết định.

### BR-122

**English:** An ACTIVE Technician may rate their own non-empty, non-error answer from one to five stars, with an optional comment. Each question has at most one feedback entry, which its owner may update.

**Tiếng Việt:** KTV ACTIVE được chấm câu trả lời của mình có nội dung, không lỗi từ một đến năm sao, kèm nhận xét tùy chọn. Mỗi câu hỏi tối đa một đánh giá, chủ đánh giá được cập nhật.

## 22. KDM

### BR-123

**English:** Only Admin manages knowledge documents: PDF, DOCX, TXT or MD up to 10 MB with a title and category. Only active READY documents may supply new answers; processing needs no separate approval and does not certify factual accuracy. Deactivation retains prior conversations.

**Tiếng Việt:** Chỉ Admin quản lý tài liệu tri thức: PDF, DOCX, TXT, MD tối đa 10 MB, có tiêu đề, danh mục. Chỉ tài liệu READY đang bật được làm nguồn mới; không duyệt riêng sau xử lý và READY không chứng nhận chuyên môn. Tắt tài liệu vẫn giữ hội thoại cũ.

### BR-124

**English:** Metadata edits do not replace a document’s file or processed content. Retry a failed document on the same record; restoring a missing original requires a matching file. Only the current successfully processed content may be retrieved, and unavailable sources must not be presented as verified evidence.

**Tiếng Việt:** Sửa thông tin mô tả không thay tệp hoặc nội dung đã xử lý. Xử lý lại tài liệu lỗi dùng cùng bản ghi; khôi phục tệp gốc mất phải đúng tệp. Chỉ nội dung xử lý thành công hiện hành được truy hồi, không trình bày nguồn không còn dùng được như căn cứ đã xác minh.

### BR-125

**English:** Document usage counts ANSWERED chatbot answers that cite it. Each answer contributes at most one use per cited document, regardless of how many passages from that document were retrieved.

**Tiếng Việt:** Lượt dùng tài liệu là số câu trả lời ANSWERED có trích dẫn tài liệu. Mỗi câu trả lời tính tối đa một lượt cho mỗi tài liệu, dù truy hồi nhiều đoạn cùng tài liệu.

## 23. DASHBOARD

### BR-126

**English:** Dashboard figures use recorded data within the viewer’s authorized scope and selected period. Participation includes current and historical assignments; active and ended resources are distinguished. These figures do not automatically score or rank staff.

**Tiếng Việt:** Chỉ số tổng quan dùng dữ liệu đã ghi trong phạm vi quyền, kỳ được chọn. Tham gia nhân sự tính cả phân công hiện tại, lịch sử; phân biệt tài nguyên đang hoạt động và đã kết thúc. Không tự dùng các số này chấm điểm, xếp hạng nhân sự.

### BR-127

**English:** Reported revenue sums known harvest revenue and identifies unpriced harvests separately. All unpriced means undetermined revenue; no harvest means zero. Any total or margin based on incomplete revenue must be labelled incomplete.

**Tiếng Việt:** Doanh thu báo cáo cộng các khoản thu đã biết, tách các lần chưa có giá. Tất cả chưa có giá thì doanh thu chưa xác định; không thu thì bằng 0. Tổng thu hoặc chênh lệch dựa dữ liệu thiếu phải được ghi rõ chưa đầy đủ.

### BR-128

**English:** Material-use cost includes all product categories issued through pond executions, valued by actual receipt-layer cost and actual use time. Purchases and unrelated manual issues are excluded. Revenue minus this cost is material margin, not full farm profit.

**Tiếng Việt:** Chi phí sử dụng tính mọi nhóm vật tư xuất qua thực hiện ao, theo giá vốn phần nhập thực dùng và giờ dùng thật. Không tính tiền mua hoặc xuất thủ công không liên quan. Doanh thu trừ khoản này là chênh lệch sau vật tư, không phải lợi nhuận đầy đủ.
