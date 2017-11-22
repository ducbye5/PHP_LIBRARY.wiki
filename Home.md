# XTemplate - Tách mã PHP và HTML trong lập trình PHP

## Thao tác cơ bản
*đường dẫn tới thư viện*
``` code
include_once('./xtpl/xtemplate.class.php'); 
```
*khai báo file sử dụng xtemplate  $xtpl = new XTemplate('ten file hien thi(html)','duong dan thu muc');*
``` code
$xtpl = new XTemplate('vidu1.html');        
```
*Sử dụng cú pháp $xtpl->assign( 'Biến HTML', Giá trị ); để gán giá trị cho biến*
``` code
$giatri = 1;                          
$xtpl->assign( 'GIATRI', $giatri );    
```
*Đánh dấu khối cần thưc hiện các đoạn xtemplate. Khối lớn nhất là main sau đó là các khối nhỏ hơn theo cấp*
``` code
$xtpl->parse('main.table.row');    
```
*In khối ra màn hình*
``` code
$xtpl->text('main.table.row');    
```
*khai báo các khối có sử dụng xtemplate trong html*
``` code
<!-- BEGIN: main -->
{Nội dung file html}
<!-- END: main -->                    
```

## Vài ví dụ

**Ví dụ 1**
*Bạn tạo 1 file vd1.php với nội dung như sau*
``` code
<?php

// Chèn XTemplate vào dự án
require_once 'xtemplate.class.php'; //Lưu ý trỏ đúng đường dẫn thư viện

// Khởi tạo class, liên kết đến file giao diện (vd1.html) đặt ở thư mục nào đó hoặc để ngang cấp thì chỉ cần khai báo tên file . Ở đây mình dùng thư mục là /template
$xtpl = new XTemplate( 'vd1.html', 'template' );

// Gán giá trị cho biến
$string = 'Hello world!';

// Sử dụng assign, gán giá trị cho biến xtemplate là NOIDUNG
$xtpl->assign( 'NOIDUNG', $string );

// Sử dụng parse, khai báo khối chứa nội dung này
$xtpl->parse( 'main' );

// In nội dung khôi main ra màn hình
echo $xtpl->text( 'main' );
```
*Bạn cần tạo 1 file vd1.html với nội dung như sau*
``` code
<!-- BEGIN: main -->
{CONTENT}
<!-- END: main -->
```
**Ví dụ 2**



