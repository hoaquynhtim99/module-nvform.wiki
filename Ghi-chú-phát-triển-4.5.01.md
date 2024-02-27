### Gửi email sau khi trả lời biểu mẫu
```sql
ALTER TABLE `nv4_vi_nvform` ADD `sendmail` TINYINT(1) NOT NULL DEFAULT '0' COMMENT '1 thì gửi email cho user sau khi trả lời biểu mẫu' AFTER `export_handler`;
```

### Cho phép đính kèm nhiều file 

**Sửa themes/theme-cua-ban/css/nvform.css**
Nếu có file themes/theme-cua-ban/css/nvform.css thì thêm vào đầu   
```css
.mb-0 {
    margin-bottom: 0!important;
}
```

**Sửa themes/theme-cua-ban/js/nvform.js**
Nếu có file themes/theme-cua-ban/js/nvform.js thì:

Xóa đoạn
```js
    $('#upload_fileupload').change(function(){
         $('#file_name').val($(this).val().match(/[-_\w]+[.][\w]+$/i)[0]);
    });
```

Thay thế đoạn
```js
    $('#upload_fileimage').change(function(){
         $('#photo_name').val($(this).val().match(/[-_\w]+[.][\w]+$/i)[0]);
    });
```

Bằng
```js
    $('[data-click="nvform-picked-file"]').on('change', function() {
        var ipt = $(this);
        var iptFile = document.getElementById(ipt.attr('id'));
        var fileNames = [];
        if (iptFile.files && iptFile.files.length > 0) {
            if (iptFile.files.length > ipt.data('num')) {
                alert(ipt.data('errnum'));
                $(ipt.data('iptvalue')).val('');
                iptFile.value = '';
                return;
            }

            for (var i = 0; i < iptFile.files.length; i++) {
                if (iptFile.files[i].size > ipt.data('max')) {
                    alert(ipt.data('errsize'));
                    $(ipt.data('iptvalue')).val('');
                    iptFile.value = '';
                    return;
                }
                fileNames.push(iptFile.files[i].name);
            }
        } else {
            var m = ipt.val().match(/[-_\w]+[.][\w]+$/i);
            if (!!m) {
                fileNames.push(m[0]);
            }
        }
        $(ipt.data('iptvalue')).val(fileNames.join(', '));
    });

    // Chọn ảnh upload
    $('[data-click="nvform-pick-file"]').on('click', function() {
        $($(this).data('target')).trigger('click');
    });
```

**Sửa themes/theme-cua-ban/modules/nvform/view_answer.tpl**
Nếu có themes/theme-cua-ban/modules/nvform/view_answer.tpl thì tìm
```html
	<!-- BEGIN: other -->
	{ANSWER}
	<!-- END: other -->
```

Sửa thành
```html
    <!-- BEGIN: other -->
    <!-- BEGIN: text -->
    {ANSWER}
    <!-- END: text -->
    <!-- BEGIN: file -->
    <div style="word-break: break-all;">{ANSWER}</div>
    <!-- END: file -->
    <!-- END: other -->
```

**Sửa themes/theme-cua-ban/modules/nvform/viewform.tpl**
Nếu có themes/theme-cua-ban/modules/nvform/viewform.tpl thì tìm
```html
                <!-- BEGIN: file -->
                <div class="input-group">
                    <input type="text" class="form-control" id="photo_name" value="{QUESTION.value}" disabled> <span class="input-group-btn">
                        <button class="btn btn-default" onclick="$('#upload_fileimage').click();" type="button">
                            <em class="fa fa-folder-open-o fa-fix">&nbsp;</em> {LANG.file_selectfile}
                        </button>
                    </span>
                </div>
                <em class="help-block"><strong>{LANG.field_upload_ext_note}:</strong> {QUESTION.file_type}</em> <input type="file" name="question_file_{QUESTION.qid}" id="upload_fileimage" style="visibility: hidden;" />
                <!-- END: file -->
```

Sửa thành
```html
                <!-- BEGIN: file -->
                <div class="input-group">
                    <input type="text" class="form-control" id="photo_name_{QUESTION.qid}" value="{QUESTION.value}" disabled>
                    <span class="input-group-btn">
                        <button class="btn btn-default" data-click="nvform-pick-file" data-target="#upload_fileimage_{QUESTION.qid}" type="button">
                            <em class="fa fa-folder-open-o fa-fix">&nbsp;</em> {LANG.file_selectfile}
                        </button>
                    </span>
                </div>
                <i class="help-block mb-0"><strong>{LANG.field_upload_ext_note}:</strong> {QUESTION.file_type}. {QUESTION.hint_size}{QUESTION.hint_num}.</i>
                <input type="file" name="question_file_{QUESTION.qid}{QUESTION.input_multi}" data-click="nvform-picked-file" id="upload_fileimage_{QUESTION.qid}" data-iptvalue="#photo_name_{QUESTION.qid}" data-max="{QUESTION.max_length}" data-num="{QUESTION.multi_num}" data-errsize="{QUESTION.hint_size}" data-errnum="{QUESTION.errnum}" style="width: 1px; height: 1px; visibility: hidden;" {QUESTION.multiple}>
                <!-- END: file -->
```