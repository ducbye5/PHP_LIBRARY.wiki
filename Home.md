# XTemplate - Tách mã PHP và HTML trong lập trình PHP

## Thao tác cơ bản
*đường dẫn tới thư viện*
``` code
include_once('./xtpl/xtemplate.class.php'); 
```
*$xtpl = new XTemplate('ten file hien thi(html)','duong dan thu muc');*
``` code
$xtpl = new XTemplate('vidu1.xtpl');        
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
*khai báo các khối có sử dụng xtemplate trong html*
``` code
<!-- BEGIN: main -->
{Nội dung file html}
<!-- END: main -->                    
```

## Vài ví dụ



