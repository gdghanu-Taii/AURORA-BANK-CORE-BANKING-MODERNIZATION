# 25 yêu cầu tra cứu dữ liệu

Mỗi dòng mô tả cách truy vết đề xuất trên mô hình logic. Các truy vấn chưa được thực thi trên PostgreSQL.

| ID | Câu hỏi | Bảng và cách truy xuất |
| --- | --- | --- |
| Q01 | Sở hữu tài khoản | account_owner → account; filter valid_from/to, customer_id. |
| Q02 | Người được ủy quyền | account_signatory → individual + account; lọc scope, hiệu lực. |
| Q03 | Lịch sử KYC | kyc_check → kyc_evidence → identity_document; sort checked_at. |
| Q04 | Quyền nhân viên quá khứ | employee_role → role_permission → permission; filter cả hai khoảng hiệu lực. |
| Q05 | Hạn chế tài khoản | account_restriction và fund_hold ACTIVE; theo thời điểm. |
| Q06 | Số dư khả dụng | account_balance.ledger_amount − held_amount − minimum effective (product_version/account_override), floor 0. |
| Q07 | Hold còn hiệu lực | fund_hold WHERE status=ACTIVE; history fund_hold_event. |
| Q08 | Hạn mức còn lại | limit_reservation, account_override/limit_rule. Tổng principal RESERVED+CONSUMED theo business_date/channel; lấy min các mức áp dụng. |
| Q09 | Phí áp dụng | transfer_txn → transfer_version → fee_rule; lấy fee snapshot. |
| Q10 | Số retry và gốc | transfer_request → transfer_txn → processing_attempt, payment_message; audit log theo request. COUNT DISTINCT event_id. |
| Q11 | Thông điệp mạng | payment_message WHERE event_id = ...; giữ hướng/kind/time/duplicate. |
| Q12 | Unknown | business_event WHERE status=UNKNOWN; join transfer_txn và active hold. |
| Q13 | Vòng duyệt | transfer_version theo version_no → approval_step; sort step_no. |
| Q14 | Xác nhận joint | account_mandate + account_owner tại thời điểm phiên bản; so danh sách transfer_confirmation đúng version. |
| Q15 | Bút toán theo giao dịch | journal WHERE event_id = ... → journal_line → gl_account. |
| Q16 | Cân bằng GL | GROUP BY journal_id, SUM DEBIT – SUM CREDIT = 0, chỉ POSTED. |
| Q17 | Số tiền đảo | reversal JOIN business_event COMPLETED, group original_event_id; so principal/fee gốc. |
| Q18 | TD sắp đáo hạn | term_contract ACTIVE, maturity_date trong window. |
| Q19 | Rate khác nhau | term_contract.annual_rate, product_version_id, value_date. |
| Q20 | Liên kết tái tục | term_contract.renewed_from_id; self-join, deposit_operation. |
| Q21 | Dòng trùng | report_row JOIN report_file; GROUP BY network/file/external_ref, giữ row_no; distinguish legitimate distinct record. |
| Q22 | Lịch sử đối soát | recon_result theo event_id/external_ref → recon_run; COUNT DISTINCT run_id. |
| Q23 | Người xử lý | recon_case.assigned_to JOIN employee; lịch sử ASSIGN trong recon_case_action. |
| Q24 | Nghĩa vụ chưa settle | settlement_item trừ SUM settlement_allocation với settlement_execution có event COMPLETED; group item, đúng direction. |
| Q25 | Giải thích số dư lịch sử | balance_snapshot revision được phê duyệt gần nhất + journal_line POSTED theo posting_date và account_id; tính Nợ/Có theo loại GL, đối chiếu statement. |
