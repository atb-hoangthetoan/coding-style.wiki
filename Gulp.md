### Cài đặt  

##### * install nodejs
```$ sudo apt-get install nodejs```

#### * install npm
```$ sudo apt-get install npm```

#### * update nodejs lastest version
```  $ npm install -g n  ```  
  
``` $ n latest  ```  

#### * install gulp
```$ npm install -g gulp```

### Sử dụng  

Tạo file gulpfile.js lưu trong thư mục gốc của dự án, các task sẽ được định nghĩa trong file này.  

```javascript  
var gulp = require('gulp');
 
gulp.task('default', function(){
   // Default task code
});
```  
Để chạy file gulpfile.js chúng ta dùng lệnh:

`$ gulp`  

Mặc định khi chạy gulp command không có tham số, Gulp sẽ ngầm thực thi task default, nếu muốn chạy với một task nào đó, chúng ta dùng cú pháp:  

`$ gulp {task_name}`

#### Chú ý: trong monipla task_name = compileSass

## Ví dụ  

Cần viết task minify với mục đích minify các file Javascript.   

* Đầu tiên, cần cài đặt gulp-uglify plugin:  

`$ npm install gulp-uglify`

* Cập nhật file gulpfile.js:  

```javascript 

var gulp = require('gulp'),
  uglify = require('gulp-uglify');

gulp.task('minify', function () {
    gulp.src('js/*.js')
       .pipe(uglify())
       .pipe(gulp.dest('build'))
});  

```  

* Sau đó dùng lệnh:  

`$ gulp minify`  

## Chú ý

function gulp.src() sẽ định nghĩa điều kiện lọc các files cho một task.  
Có thể tham khảo một số quy tắc dưới đây:

* js/app.js tìm chính xác file.
* js/*.js tìm kiếm tất các file kết thúc bằng `.js và nằm trong thư mục js.
* js/**/*.js tìm kiếm tất cả các file kết thúc bằng .js ở trong thư mục js/ và tất cả thư mục con của nó.
* !js/app.js tìm kiếm tất cả các file trong thư mục ngoại trừ file app.js
* *.+(js|css) tìm kiếm tất cả các file trong thư mục root có đuôi là .js và .css.  

Có thể kết hợp nhiều điều kiện bằng cách đưa vào mảng:  

` gulp.src(['js/*.js', '!js/**/*.min.js'])`


