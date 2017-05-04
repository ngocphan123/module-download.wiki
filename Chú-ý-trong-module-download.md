1. Code kiểm tra sự tồn tại của thư mục:<br/>
` if (!file_exists(NV_UPLOADS_REAL_DIR . '/' . $module_upload . '/' . 'temp')) {
    nv_mkdir(NV_UPLOADS_REAL_DIR . '/' . $module_upload, 'temp');
 }`
