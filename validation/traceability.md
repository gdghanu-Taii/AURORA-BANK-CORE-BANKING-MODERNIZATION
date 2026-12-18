# Truy vết yêu cầu nghiệp vụ

Đối chiếu mã mục trong BRD với các bảng trọng tâm và quy tắc của bản thiết kế.

| Mục BRD | Nghiệp vụ | Bảng thiết kế trọng tâm | Rules |
| --- | --- | --- | --- |
| 3.1 | Tổ chức, quyền | branch, department, employee_assignment, employee_role, role_permission | BR02, BR25 |
| 3.2 | CIF, KYC | customer, individual, corporate, identity_document, kyc_check, kyc_evidence, corporate_relation | BR01, BR03 |
| 3.3 | Product version | product, product_version, fee_rule, limit_rule | BR06, BR19 |
| 3.4 | Ownership/mandate | account, account_owner, account_mandate, account_signatory | BR04, BR05, BR12 |
| 3.5 | Status/restrictions | account_status_event, account_restriction | BR07 |
| 3.6 | Balance/hold | account_balance, fund_hold, fund_hold_event | BR09, BR15 |
| 3.7 | Phí/hạn mức | fee_rule, limit_rule, account_override, limit_reservation, transfer_version | BR06, BR10 |
| 3.8 | Internal transfer | transfer_request, transfer_version, transfer_txn, business_event | BR08, BR13, BR16 |
| 3.9 | Beneficiary/interbank | beneficiary, external_bank, payment_network, payment_message, processing_attempt | BR08, BR14, BR15 |
| 3.10 | Maker-Checker | transfer_version, approval_step, transfer_confirmation | BR11, BR12 |
| 3.11 | Ledger | gl_account, account_gl_mapping, journal, journal_line, account_balance | BR16, BR17 |
| 3.12 | Reversal | reversal, business_event, journal | BR18 |
| 3.13 | Term deposit | term_contract, maturity_instruction, interest_accrual, deposit_operation | BR19, BR20 |
| 3.14 | Recon & settlement | report_file, report_row, recon_run, recon_result, recon_case, settlement_batch, settlement_item, settlement_allocation | BR21–23 |
| 3.15 | Statement/EOD | journal, journal_line, balance_snapshot, eod_job_run | BR17, BR24 |

## Danh mục quy tắc

| ID | Quy tắc | Bảng liên quan | Cơ chế thực thi |
| --- | --- | --- | --- |
| BR01 | CIF có đúng một subtype phù hợp discriminator. | customer, individual, corporate | Deferred trigger/procedure; không kích hoạt CIF thiếu subtype. |
| BR02 | Một nhân viên một phòng ban quản lý chính tại một thời điểm; không self-manager hoặc vòng quản lý. | employee_assignment | EXCL, kiểm tra cây dưới transaction. |
| BR03 | KYC đủ điều kiện; lưu chứng từ và toàn bộ lần xác minh. | kyc_check, kyc_evidence, identity_document | FK, workflow; khóa lịch sử. |
| BR04 | SOLE đúng 1 cá nhân, JOINT >=2, CORPORATE đúng 1 tổ chức khi ACTIVE. | account, account_owner | Procedure kiểm tra count & subtype lúc kích hoạt/thay đổi. |
| BR05 | Ủy quyền doanh nghiệp có phạm vi, hiệu lực, hạn mức. | account_signatory, transfer_confirmation | XOR owner/signatory; kiểm tra quyền tại submit/execute. |
| BR06 | Phiên bản chính sách, mandate và ngoại lệ không overlap; rule phí chỉ khớp một cấu hình. | product_version, fee_rule, limit_rule, account_override, account_mandate | Range EXCL hoặc khóa kiểm tra; min<=max. |
| BR07 | Account status/blocks được kiểm tra trước debit/credit; closed không còn balance/hold/nghĩa vụ. | account, account_restriction, fund_hold | Atomic state transition, status_event. |
| BR08 | Số tiền dương, source khác destination; đích nội bộ XOR outside; VND. | transfer_version, transfer_request | CHECK đơn bảng; conditional FK và procedure. |
| BR09 | Available = max(0, ledger-held-min); phí/gốc không vượt khả dụng. | account_balance, fund_hold, product_version | Khóa account_balance, kiểm tra debit atomically. |
| BR10 | Hạn mức ngày tính gốc, gồm RESERVED và CONSUMED; FAILED release, không hoàn limit khi đảo ngày sau. | limit_reservation, limit_rule | Khóa tài khoản; kiểm tra các mức ALL và channel đang hiệu lực. |
| BR11 | Maker khác checker; phê duyệt tuần tự, đúng ngưỡng; sửa tạo version mới. | transfer_version, approval_step | UK version/step, kiểm tra actor/role hiệu lực, duyệt immutable. |
| BR12 | Xác nhận joint theo mandate đúng phiên bản; all owners xác nhận đủ; owner/signatory không bị thu hồi. | account_mandate, transfer_confirmation | Chốt tập chủ tại submit, kiểm tra lại hiệu lực trước post; thay đổi yêu cầu tạo phiên bản. |
| BR13 | Mỗi request chỉ một giao dịch gốc; retry cùng key/hash trả trạng thái đã có, khác hash reject. | transfer_request, transfer_version, transfer_txn, business_event | UK + transaction; revision dùng revision_key riêng. |
| BR14 | Thông điệp trùng vẫn lưu; chỉ final success đáng tin cậy mới post một lần. | payment_message, processing_attempt, event_status, journal | Dedupe xử lý theo mạng/message/ref; UK event/posting key; không suy success từ ACK. |
| BR15 | Timeout giữ UNKNOWN và hold; chỉ release khi definitive failure. | fund_hold, fund_hold_event, business_event | State machine, row lock. |
| BR16 | Journal POSTED >=2 dòng, debit = credit, tài khoản GL postable, từng amount > 0. | journal, journal_line, gl_account | Posting procedure/privilege, kiểm tra cân bằng trong transaction. |
| BR17 | Sổ chi tiết khách hàng khớp GL; chỉ ghi POSTED; balance projection không tự sửa. | journal_line, account_balance, account_gl_mapping | Procedure update và GL_VERIFY. |
| BR18 | Đảo một phần không vượt gốc/phí đã thu; cơ sở return và checker hợp lệ. | reversal, transfer_txn, journal | Khóa original_event và số dư; tổng khoản đảo COMPLETED + pending có giữ quyền; journal mới. |
| BR19 | Term rate đóng băng; tái tục tạo contract mới, không vòng lặp; một hợp đồng một account. | term_contract, product_version, maturity_instruction | UK + kiểm tra date, loại account, chủ sở hữu; độc nhất renewal. |
| BR20 | Lãi theo contract/date, job retry không tạo lãi trùng; rounding kiểm soát. | interest_accrual, business_event, eod_job_run | UK contract/accrual_date và event_key, đối chiếu cumulative rounding. |
| BR21 | Report giữ mọi raw row kể cả invalid/trùng; kết quả run trước bất biến. | report_file, report_row, recon_run, recon_result | File hash; UK file/row; không unique external_ref raw. |
| BR22 | Chênh lệch tạo case kiểm tra; không tự động post dựa riêng trên mismatch. | recon_case, recon_case_action, adjustment | Workflow maker/checker & chứng cứ; case action liên kết correction. |
| BR23 | Phân bổ settlement không vượt từng nghĩa vụ, đúng batch/direction; chỉ execution COMPLETED tính thực trả. | settlement_item, settlement_execution, settlement_allocation | Khóa batch/item, kiểm tra sum; UK execution/item. |
| BR24 | Ngày nghiệp vụ, posting/value date riêng; snapshot và EOD retry không ghi sổ trùng. | journal, balance_snapshot, eod_job_run | Business date controlled; UK account/day/revision, event_key. |
| BR25 | Không xóa giao dịch đã ghi sổ, quản lý audit và metadata file riêng tư. | journal, journal_line, audit_log, file_asset | Quyền DB + immutable append-only, audit truy cập. |
