# Danh mục bảng theo phân hệ

Định nghĩa từng trường nằm tại mục 2.3 trong [bản thiết kế](database-design.pdf).

| STT | Tên bảng | Phân hệ (Module) | Mô tả nghiệp vụ |
| --- | --- | --- | --- |
| 01 | branch | ORG | Chi nhánh ngân hàng |
| 02 | department | ORG | Phòng ban tại chi nhánh |
| 03 | employee | ORG | Hồ sơ nhân viên |
| 04 | employee_assignment | ORG | Lịch sử phòng ban và quản lý trực tiếp |
| 05 | role | ORG | Vai trò nghiệp vụ |
| 06 | permission | ORG | Quyền thực hiện chức năng |
| 07 | role_permission | ORG | Quyền được cấp cho vai trò |
| 08 | employee_role | ORG | Lịch sử cấp/thu hồi vai trò nhân viên |
| 09 | customer | CIF | Hồ sơ CIF chung cho cá nhân và tổ chức |
| 10 | individual | CIF | Thông tin chuyên biệt khách hàng cá nhân |
| 11 | corporate | CIF | Thông tin chuyên biệt khách hàng tổ chức |
| 12 | customer_contact | CIF | Thông tin liên hệ có lịch sử |
| 13 | identity_document | CIF | Giấy tờ định danh và phiên bản |
| 14 | corporate_relation | CIF | Người đại diện/chủ hưởng lợi theo thời gian |
| 15 | kyc_check | CIF | Mỗi lần thẩm định khách hàng |
| 16 | kyc_evidence | CIF | Liên kết bằng chứng bất biến với lần KYC |
| 17 | product | ACC | Danh mục sản phẩm ngân hàng |
| 18 | product_version | ACC | Cấu hình sản phẩm có hiệu lực |
| 19 | fee_rule | ACC | Biểu phí theo sản phẩm, kênh, ngưỡng và thời gian |
| 20 | limit_rule | ACC | Hạn mức sản phẩm theo phạm vi và thời gian |
| 21 | account | ACC | Tài khoản khách hàng do ngân hàng quản lý |
| 22 | account_owner | ACC | Chủ sở hữu tài khoản có hiệu lực |
| 23 | account_mandate | ACC | Quy tắc xác nhận tài khoản chung |
| 24 | account_signatory | ACC | Ủy quyền giao dịch cho cá nhân |
| 25 | account_override | ACC | Ngoại lệ số dư tối thiểu/hạn mức |
| 26 | account_status_event | ACC | Lịch sử thay đổi trạng thái tài khoản |
| 27 | account_restriction | ACC | Hạn chế Debit/Credit/Full; giữ tiền do fund_hold |
| 28 | external_bank | PAY | Danh mục ngân hàng đối tác |
| 29 | payment_network | PAY | Mạng thanh toán bên ngoài |
| 30 | beneficiary | PAY | Danh sách người thụ hưởng lưu của khách hàng |
| 31 | transfer_request | PAY | Yêu cầu gốc và định danh idempotency do kênh cung cấp |
| 32 | transfer_version | PAY | Nội dung từng phiên bản yêu cầu; đóng băng sau gửi duyệt |
| 33 | transfer_confirmation | PAY | Xác nhận của từng chủ/người có quyền cho từng phiên bản |
| 34 | approval_step | PAY | Kế hoạch và quyết định phê duyệt từng cấp của phiên bản |
| 35 | business_event | PAY | Định danh chung cho mọi nghiệp vụ tài chính |
| 36 | event_status | PAY | Lịch sử trạng thái nghiệp vụ |
| 37 | transfer_txn | PAY | Giao dịch chuyển tiền gốc đã được cấp định danh |
| 38 | payment_message | PAY | Nhật ký mọi lần gửi/nhận kể cả phản hồi trùng |
| 39 | processing_attempt | PAY | Lịch sử lần xử lý nội bộ Retry/Query/Post |
| 40 | fund_hold | PAY | Khoản giữ tiền cho giao dịch chuyển |
| 41 | fund_hold_event | PAY | Lịch sử vòng đời khoản giữ tiền |
| 42 | limit_reservation | PAY | Giữ hạn mức tiền gốc theo giao dịch và ngày |
| 43 | reversal | PAY | Yêu cầu/giao dịch đảo từng phần có liên kết gốc |
| 44 | cash_operation | PAY | Nộp/rút tiền mặt tại quầy |
| 45 | adjustment | PAY | Điều chỉnh kế toán có kiểm soát |
| 46 | gl_account | GL | Danh mục tài khoản kế toán phân cấp |
| 47 | account_gl_mapping | GL | Ánh xạ sản phẩm với GL theo thời gian |
| 48 | journal | GL | Nhóm bút toán ghi sổ kép bất biến |
| 49 | journal_line | GL | Chi tiết Nợ/Có; account_id khi thuộc sổ chi tiết |
| 50 | account_balance | GL | Projection đồng bộ với journal, không phải nguồn gốc |
| 51 | balance_snapshot | GL | Số dư cuối ngày theo ngày nghiệp vụ |
| 52 | term_contract | DEP | Hợp đồng tiền gửi cố định; tái tục tạo hợp đồng mới |
| 53 | maturity_instruction | DEP | Lịch sử chỉ thị đáo hạn |
| 54 | interest_accrual | DEP | Lãi tính theo kỳ/ngày, một dòng mỗi ngày hợp đồng |
| 55 | deposit_operation | DEP | Nghiệp vụ mở, đáo hạn, tất toán hoặc tái tục |
| 56 | report_file | REC | Tệp báo cáo gốc từ mạng thanh toán |
| 57 | report_row | REC | Dòng nguyên bản; không ép unique external_ref |
| 58 | recon_run | REC | Từng lần chạy đối soát |
| 59 | recon_run_file | REC | Các tệp đưa vào một lần chạy |
| 60 | recon_result | REC | Kết quả bất biến từng lượt đối chiếu |
| 61 | recon_candidate | REC | Các ứng viên cho kết quả mơ hồ |
| 62 | recon_case | REC | Hồ sơ xử lý chênh lệch, theo dõi xuyên các lần chạy |
| 63 | recon_case_action | REC | Nhật ký xử lý và liên kết kết quả/bút toán khắc phục |
| 64 | settlement_batch | REC | Phiên nghĩa vụ quyết toán của mạng |
| 65 | settlement_item | REC | Cấu phần nghĩa vụ; số tiền có chiều payable/receivable |
| 66 | settlement_execution | REC | Một lần thực hiện quyết toán |
| 67 | settlement_allocation | REC | Phân bổ thực trả vào từng cấu phần |
| 68 | file_asset | OPS | Metadata tệp riêng tư, đối tượng mã hóa |
| 69 | audit_log | OPS | Dấu vết thao tác append-only; tham chiếu logic có kiểm soát |
| 70 | eod_job_run | OPS | Các lần chạy tác vụ cuối ngày, kể cả retry |
