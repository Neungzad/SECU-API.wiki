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

## 3. Migration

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