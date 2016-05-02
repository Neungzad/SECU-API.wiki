## เรื่องของ Relation และตัวอย่างขั้นตอนการพัฒนา
จะเป็นการนำเสนอขั้นตอนในการพัฒนา API ของการใช้งานโดยมีเรื่อง relation เข้ามามีส่วนรวมที่ซับซ้อนขึ้นนิดหน่อย ซึ่งในโจทย์ของเราคือการต้องการ

```
ให้สามารถดึงข้อมูล Assignment ที่อยู่ภายใต้ Course มาแสดงได้ 
```

โดยตาม ER Diagram ที่เราได้มีการออกแบบไว้นั้น Model ที่เกี่ยวข้องจะมีความสัมพันธ์กันดังนี้

```
Coures (1) ----> (*) Offering Course (1) ----> (*) Assignment 
``` 

เพราะฉะนั้นแล้ว Offering course คือ model ที่เราสนใจจริง ๆ เพื่อไปดึงข้อมูลของ Assignment มา (ถ้ายัง งง ๆ ต้องดู ER อีกครั้งนึงครับ)

### 1. สร้าง Route สำหรับเรียกใช้งาน API

/app/Http/routes.php

```PHP
/**
 * Routes for resource offering-course
 */
$app->get('offering-course', 'OfferingCoursesController@all');
$app->get('offering-course/{id}', 'OfferingCoursesController@get');
$app->post('offering-course', 'OfferingCoursesController@add');
$app->put('offering-course/{id}', 'OfferingCoursesController@put');
$app->delete('offering-course/{id}', 'OfferingCoursesController@remove');

// ตย. การสร้าง route สำหรับดึง assignment จาก offering-course
$app->get('offering-course/{offeringCourseId}/assignments','OfferingCoursesController@getOfferingCourseAndAssignments');
```
เราจะทำการรับค่า `{offeringCourseId}` จาก URL

### 2. สร้าง Method ใน controller 
/app/Http/Controllers/OfferingCoursesController.php

