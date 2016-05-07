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
```PHP
.
.
.
// สำหรับเรียกใช้งาน Domain ที่ต้องการ (ที่เก็บ Business logic)
use App\Http\Domains\CourseManagement\CourseDomain;

class OfferingCoursesController extends Controller {
     .
     .
     .
     /************************************************************
	 *     Get Course and assignments by course id              *
	 ************************************************************/

	public function getOfferingCourseAndAssignments($offeringCourseId)
	{
		$result = CourseDomain::getOfferingCourseAndAssignments($offeringCourseId);

		if(is_null($result)){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}

		return $this->respond(Response::HTTP_OK, $result);
	}
}
```
เราได้สั่งให้มันส่งค่า `$offeringCourseId` ไปที่ method `getOfferingCourseAndAssignments()` ที่อยู่ใน `CourseDomain`

### 3.ทำการสร้าง getOfferingCourseAndAssignments() ใน CourseDomain

/app/Http/Domains/CourseManagement/CourseDomain.php
```PHP 
// ดึง model ที่ต้องการมาใช้งาน 
use App\Course;
use App\OfferingCourse;

class CourseDomain {

	.
	.
	.

	public static function getOfferingCourseAndAssignments($offeringCourseId)
	{
		// code here
	}
}
```
เราจะทำการสร้าง method ว่าง ๆ ไว้ก่อน และหันไปทำ relation กันก่อน หลังจากนั้นค่อยกลับมาทำ

### 4. กำหนด Relation ของ Course, OfferingCourse, Assignment
/app/Course.php 
- สร้าง function `offeringCourses()` ขึ้นมา เพื่อเป็นตัวเชื่อมไปที่ `App\OfferingCourse`
```PHP
class Course extends Model {

	.
	.
	.

	public function offeringCourses()
	{
		return $this->hasMany("App\OfferingCourse", "course_id", "course_id"); // ตารางที่เราจะเชื่อมด้วย แบบ one-to-many 
	}

}

``` 

/app/OfferingCourse.php 
- สร้าง function `course()` ขึ้นมา เพื่อเป็นตัวเชื่อมไปที่ `App\Course` (เป็นขากลับของ one-many จากด้านบน)
- สร้าง function `assignments()` ขึ้นมา เพื่อเป็นตัวเชื่อมไปที่ `App\Assignment` 
```PHP
class OfferingCourse extends Model {

	.
	.
	.

	/* Relation */
	public function course()
	{
		return $this->belongsTo("App\Course", "course_id", "course_id");
	}

	public function assignments()
	{
		return $this->hasMany("App\Assignment", "offering_course_id", "offering_course_id");
	}	

}

``` 

/app/Assignment.php
- สร้าง function `OfferingCourse()` ขึ้นมา เพื่อเป็นตัวเชื่อมไปที่ `App\OfferingCourse` (เป็นขากลับของ one-many จากด้านบน)
```PHP
class Assignment extends Model {

	.
	.
	.

	/* Reletion */
	public function OfferingCourse()
	{
		return $this->belongsTo("App\OfferingCourse", "offering_course_id", "offering_course_id");
	}
}
``` 

### 5. กลับมาเขียน method getOfferingCourseAndAssignments()
หลังจากที่เราได้จัดการเรื่อง relation ของ model ที่เกี่ยวข้องครบแล้ว เราก็จะกลับมาทำการเขียน method ที่ค้างในข้อ 3 ซึ่งจะได้ดังนี้ 
```PHP 
// ดึง model ที่ต้องการมาใช้งาน 
use App\Course;
use App\OfferingCourse;

class CourseDomain {

	.
	.
	.

	public static function getOfferingCourseAndAssignments($offeringCourseId)
	{
		// ดึงข้อมูล offeringCourse by id
		$offeringCourse = OfferingCourse::find($offeringCourseId);

		/** 
		 * ดึงข้อมูลที่เป็น parent ของ OfferingCourse คือ Course
		 * (เกิดจากการกำหนด relation ใน file - OfferingCourse.php)
		 */  
		$offeringCourse['coures'] = $offeringCourse->course;   

		/**
		 * ทำการดึง assignments ที่อยู่ภายใต้ offering course มาทั้งหมด
		 * เก็บ assignments เข้าไปรวมกับ offering course เพื่อ return
		 * (เกิดจากการกำหนด relation ใน file - OfferingCourse.php)
		 */
		$offeringCourse['assignments'] = $offeringCourse->assignments;

		return $offeringCourse;
	}
}
```

### 6. ทดสอบการใช้งาน
API จะทำการ return ค่ามาตามภาพด้านล่าง โดยที่รายการ assignment ทั้งหมดของ Course นั้น ๆ จะถูกรวมเป็น array มา
![](https://dl.dropboxusercontent.com/s/bufsmf20453tvom/1462172371451.jpg?dl=0)