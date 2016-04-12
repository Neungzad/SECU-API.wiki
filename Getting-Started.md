# Table of contents
1. [Structure] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#1-structure)
1. Configuration 
1. Migration
1. Model
1. [Route] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#5-route-official-doc)
1. Controller
1. Domain
1. Testing

## 1. Structure
อธิบายถึงโครงสร้าง Folder ของโปรเจคนี้ โดยจะแสดงเฉพาะในส่วนของ folder ที่สำคัญ ๆ ดังนี้  

    SECU-API
       |- app/
       |    |- Http/
       |    |    |- Controllers/
       |    |    |- Domains/
       |    |    |     |-  examplePackage/
       |    |    |               |- exampleDomain.php
       |    |    |- routes.php
       |    |
       |    |- exampleModel.php
       |
       |- database/
            |- migrations/

* **app** - เก็บข้อมูลที่เกีี่ยวข้องกับการทำ api ทั้งหมด
* **Controllers/** - เป็นโฟลเดอร์ที่เก็บไฟล์ controller สำหรับควบคุมแต่ละ api
* **examplePackage/** - เป็นการจัดกลุ่ม(Package)ของ Domain Class  
* **exampleDomain.php** - เป็นไฟล์ Domain Class ที่เก็บพวก Business logic ของแต่ละ Controller 
* **routes.php** - เป็นไฟล์ที่ควบคุม Route โดยการ Mapping ระหว่าง URL กับ Controller
* **exampleModel.php** - เป็นไฟล์ model ที่อธิบายถึง Field และ relation ของแต่ละ class เพื่อทำ ORM
* **migrations/** - โฟลเดอร์สำหรับเก็บ Script สำหรับ migration  

## 2. Configuration

ทำการ Clone โปรเจคไปที่เครื่องของตัวเอง เข้าไปที่ Folder `SECU-API/` หลังจากนั้นแล้วใช้คำสั่ง `composer install` เพื่อโหลดไลบารี่ที่เกี่ยวข้อง หากสำเร็จจะพบว่ามีโฟลเดอร์ Vendor แสดงขึ้นมา ตาม path นี้

```
SECU-API/vendor/..
```

ทำการสร้าง `Database` ขึ้นมา อาจจะสร้างผ่าน phpmyadmin หรือโปรแกรมอื่น ๆ หลังจากนั้นทำการ `copy` ไฟล์ `SECU-API/.env.example` แล้วเปลี่ยนชื่อเป็น `SECU-API/.env` แก้ไขรายละเอียดให้ตรงกับฐานข้อมูลภายเครื่องเรา

```PHP
APP_ENV=local
APP_DEBUG=true
APP_KEY=dDW23POalijcJDiwjd

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=secu_db
DB_USERNAME=root
DB_PASSWORD=
```

## 3. Migration

ตอนนี้ในระบบได้มีการสร้าง migration file ไว้แล้ว เราสามารถสร้าง table โดยอัตโนมัติได้เลย โดยใช้คำสั่ง 

```
php artisan migrate:refresh --seed
```

### 3.1 ขั้นตอนการสร้าง Migration [Official Doc] (https://laravel.com/docs/5.0/migrations)

เราสามารถสร้าง database schema สำหรับ migration ได้ โดยการเปิด `terminal/command prompt` แล้วใช้คำสั่ง

```
php artisan make:migration create_courses_table –create=courses
```

มันจะทำการสร้าง migration file อยู่ภายใต้ `database/migration` หลังจากนั้นเราจะทำการแก้ไขไฟล์ และเพิ่มเติม field ที่ต้องการ

```PHP
class CreateCoursesTable extends Migration
{
    
    public function up()
    {
        Schema::create('course', function(Blueprint $table) {
            $table->bigIncrements('course_id');
            $table->string('course_number', 20);
            $table->string('course_name', 250);
            $table->text('course_description');
            // Constraints declaration
            $table->timestamps();
        });
    }

    public function down()
    {
        Schema::drop('course');
    }
}
```

รายละเอียดของ field แบบต่าง ๆ ดูได้จาก [writing-migrations] (https://laravel.com/docs/5.1/migrations#writing-migrations)

เพือที่จะสร้าง table ใน database ของเรา สามารถใช้คำสั่งนี้ 

```
php artisan migrate
```

## 4. Model



## 5. Route [Official Doc] (https://lumen.laravel.com/docs/5.2/routing)

ทำการเปิดไฟล์ `app/Http/routes.php` เราจะเห็นการตั้งค่าไฟล์

```PHP
$app->get('/', function() use ($app) {
    return "RESTful API for education management system in SDD term project";
});
```

จะมีลักษณะการทำงานเป็นแบบ 

```PHP
$app->get($uri, $callback);
```

โดยเราสามารถนำมาใช้งานโดยการกำหนด Route สำหรับ ตย. course ได้ดังนี้

```PHP
$app->group([
	'prefix' => '',
	'namespace' => 'App\Http\Controllers'],
	function($app) {
     
    /**
     * Routes for resource course
     */
    $app->get('course','CourseController@all');
    $app->get('course/{id}','CourseController@get');
    $app->post('course','CourseController@add');
    $app->put('course/{id}','CourseController@put');
    $app->delete('course/{id}','CourseController@remove');
    
    // ตย. สำหรับการเขียนเพิ่มขึ้นมา ที่นอกเหนือจาก CRUD
    $app->get('course/{courseId}/meta/{metaKey}','CourseController@getMetaByKey');

    // เวลาเพิ่ม route ใหม่ก็ต้องอยู่ภายในนี้นะครับ เพราะตั้งค่า namespace ไว้แล้ว
    # code here ! 
});
```

ซึ่งถ้าแสดงผลในรูปของตาราง เราจะแสดงได้ดังนี้ครับ 

| Url | Type | Controller | Description |
|---------------|----------|--------------|----------------------------------------------------------------|
| http://localhost/SECU-API/course | GET | CourseController@all | All Courses |
| http://localhost/SECU-API/course/{id} | GET | CourseController@get | Fetch Courses By id  |
| http://localhost/SECU-API/course | POST | CourseController@add | Create a course record |
| http://localhost/SECU-API/course/{id} | PUT | CourseController@put | Update Course by id |
| http://localhost/SECU-API/course/{id} | DELETE | CourseController@remove | Delete Courses by id |
| http://localhost/SECU-API/course/{courseId}/meta/{metaKey} | GET | CourseController@getMetaByKey | [example] Get only meta value |

## 6. Controller

## 7. Domain

## 8. Testing