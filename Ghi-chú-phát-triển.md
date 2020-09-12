## 4.4.02

```sql
ALTER TABLE `nv4_vi_nvform_answer` 
ADD answer_ip varchar(45) NOT NULL DEFAULT '' COMMENT 'IP đã trả lời' AFTER answer_edit_time,
ADD answer_agent varchar(255) NOT NULL DEFAULT '' COMMENT 'Trình duyệt trả lời' AFTER answer_ip,
ADD secret_code varchar(32) NOT NULL DEFAULT '' COMMENT 'Mã bí mật' AFTER answer_agent,
ADD answer_code varchar(32) NOT NULL DEFAULT '' COMMENT 'Khóa lấy câu trả lời' AFTER secret_code,

ADD INDEX answer_ip (answer_ip),
ADD INDEX secret_code (secret_code),
ADD INDEX answer_code (answer_code);

ALTER TABLE `nv4_vi_nvform` ADD `export_handler` VARCHAR(100) NOT NULL DEFAULT '' COMMENT 'Trình xử lý xuất kết quả ngoài site' AFTER `status`;
```
