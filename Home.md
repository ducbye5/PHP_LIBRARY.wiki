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
{'GIATRI'}
<!-- END: main -->                    
```

## Một vài ví dụ

**Ví dụ 1:Sử dụng xtemplate đơn giản**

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
?>
```
*Bạn cần tạo 1 file vd1.html với nội dung như sau*
``` code
<!-- BEGIN: main -->
{NOIDUNG}
<!-- END: main -->
```
*Chạy file vd1.php để xem kết quả nhé*

**Ví dụ 2:Sử dụng for trong extemplate**

*Tạo 1 file vd2.php với nội dung như sau*
``` code
<?php

// Chèn XTemplate vào dự án
require_once 'xtemplate.class.php';

// Khởi tạo class
$xtpl = new XTemplate( 'vd2.html', 'template' );

for( $i=0; $i<=100; $i++ )
{
	// Sử dụng assign, gán giá trị $i cho SO
	$xtpl->assign( 'SO', $i );
	// Sử dụng parse để đánh dấu khối chứa giá trị biến $i	// Cú pháp: Khối ngoài -> khối con, sử dụng dấu chấm
	$xtpl->parse( 'main.loop' );
}
// Sử dụng parse, khai báo khối chứa nội dung này
$xtpl->parse( 'main' );

// In nội dung khôi main ra màn hình
echo $xtpl->text( 'main' );
?>
```
*Tạo file vd2.html với nội dung như sau*
``` code
<!-- BEGIN: main -->
<ul>
	<!-- BEGIN: loop -->
	<li>{SO}</li>
	<!-- END: loop -->
</ul>
<!-- END: main -->
```
*Chạy file vd2.php để xem kết quả nhé*

**Ví dụ 3:Thao tác với mảng**

*Tạo file vd3.php với nội dung như sau*
``` code
<?php

$array_data = array
(        
          array
              (
		'ID' => 1,
		'first_name' => 'A',
		'last_name' => 'Nguyen Van'
	      ),
          array
              (
		'ID' => 2,
		'first_name' => 'B',
		'last_name' => 'Nguyen Van'
	      )
);

// Chèn XTemplate vào dự án
require_once 'xtemplate.class.php';
// Khởi tạo class
$xtpl = new XTemplate( 'vd3.html', 'template' );

foreach( $array as $rows )
{
	// Sử dụng assign, gán giá trị $rows cho DATA
	$xtpl->assign( 'DATA', $rows );
	// Sử dụng parse để đánh dấu khối chứa giá trị biến $rows
	// Cú pháp: Khối ngoài -> khối con, sử dụng dấu chấm
	$xtpl->parse( 'main.loop' );
}

// Sử dụng parse, khai báo khối chứa nội dung này
$xtpl->parse( 'main' );

// In nội dung khôi main ra màn hình
echo $xtpl->text( 'main' );
?>
```
*Tạo file vd3.html với nội dung như sau*
``` code
<!-- BEGIN: main -->
<table border="1">
	<tr>
		<td>ID</td>
                <td>Tên</td>
                <td>Họ - tên đệm</td>
	</tr>
	<!-- BEGIN: loop -->
	<tr>
		<td>{DATA.ID}</td>
                <td>{DATA.first_name}</td>
                <td>{DATA.last_name}</td>
	</tr>
	<!-- END: loop -->
</table>
<!-- END: main -->
```
*Chạy file vd3.php và xem kết quả*

**Tài liệu tham khảo thêm**

[mynukeviet.net](https://mynukeviet.net/lap-trinh-php/xtemplate-tach-ma-php-va-html-trong-lap-trinh-php-147.html)



