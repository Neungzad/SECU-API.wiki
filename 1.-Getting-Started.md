# Table of contents
1. [Structure] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#1-structure)
1. [Configuration] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#2-configuration)
1. [Migration] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#3-migration-official-doc)
1. [Model] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#4-model-official-doc)
1. [Route] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#5-route-official-doc)
1. [Controller] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#6-controller-official-doc)
1. [Domain] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#7-domain)
1. [Testing] (https://github.com/Neungzad/SECU-API/wiki/Getting-Started#8-testing)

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

## 3. Migration [Official Doc] (https://laravel.com/docs/5.0/migrations)

ตอนนี้ในระบบได้มีการสร้าง migration file ไว้แล้ว เราสามารถสร้าง table โดยอัตโนมัติได้เลย โดยใช้คำสั่ง 

```
php artisan migrate:refresh --seed
```

### 3.1 ขั้นตอนการสร้าง Migration 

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

## 4. Model [Official Doc] (https://laravel.com/docs/5.1/eloquent)

ตอนนี้เราจะทำการสร้าง `Course model` ขึ้นมา ซึ่งจะอยู่ที่ `App/Course.php` 

```PHP
<?php namespace App;

use Illuminate\Database\Eloquent\Model;

class Course extends Model {

	protected $table = "course"; // ชื่อตาราง 

	protected $primaryKey = "course_id"; // ชื่อ field Primary Key

	protected $fillable = ["course_number", "course_name", "course_description"];  

	protected $dates = [];

	public static $rules = [
		// Validation rules
	];

	public function metas()
	{
		// กำหนด relation โดย CourseMeta model ที่เราจะเชื่อมด้วย เป็นแบบ one-to-many
		return $this->hasMany("App\CourseMeta", "course_id", "course_id");  
	}

}
```

ข้อมูลเกี่ยวกับ relation เพิ่มเติม [Eloquent: Relationships] (https://laravel.com/docs/5.1/eloquent-relationships)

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

## 6. Controller [Official Doc] (https://lumen.laravel.com/docs/5.2/controllers)

เราได้มีการสร้าง Controller ที่เป็นเหมือน Template สำหรับการทำ CRUD (Create, Read, Update, Delete) โดยมีอยู่ 2 ไฟล์ ได้แก่
* `App\Http\Controllers\RESTActions.php` - จะเป็น template ที่มี action สำหรับการทำ `CRUD ของ table ธรรมดา ไม่ได้มี meta table` 

```PHP
<?php namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\Response;

trait RESTActions {

	public function all()
	{
		$m = self::MODEL;
		return $this->respond(Response::HTTP_OK, $m::all());
	}

	public function get($id)
	{
		$m = self::MODEL;
		$model = $m::find($id);
		if(is_null($model)){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}
		return $this->respond(Response::HTTP_OK, $model);
	}

	public function add(Request $request)
	{
		$m = self::MODEL;
		$this->validate($request, $m::$rules);
		return $this->respond(Response::HTTP_CREATED, $m::create($request->all()));
	}

	public function put(Request $request, $id)
	{
		$m = self::MODEL;
		$this->validate($request, $m::$rules);
		$model = $m::find($id);
		if(is_null($model)){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}
		$model->update($request->all());
		return $this->respond(Response::HTTP_OK, $model);
	}

	public function remove($id)
	{
		$m = self::MODEL;
		if(is_null($m::find($id))){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}
		$m::destroy($id);
		return $this->respond(Response::HTTP_OK, "Deleted");
	}

    protected function respond($status, $data = [])
    {
    	return response()->json($data, $status);
    }

}
```

* `App\Http\Controllers\RESTMetaActions.php` - จะเป็น template ที่มี action สำหรับการทำ `CRUD ของ table ที่มี meta table`

```PHP
<?php namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\Response;

trait RESTMetaActions {

	public function all()
	{
		$m = self::MODEL;
		$mMeta = self::META_MODEL;
		$resule = [];

		$modelMajor = $m::all();
		foreach ($modelMajor as $key => $row) {
			$tempResult = $row;
			$tempResult['meta'] = $mMeta::where($row->getKeyName(), $row->getKey())->get();
			$resule[] = $tempResult;
		}

		return $this->respond(Response::HTTP_OK, $resule);
	}

	public function get($id)
	{
		$m = self::MODEL;
		$mMeta = self::META_MODEL;

		$model = $m::find($id);
		if(is_null($model)){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}

		$model['meta'] = $mMeta::where($model->getKeyName(), $model->getKey())->get();

		return $this->respond(Response::HTTP_OK, $model);
	}

	public function add(Request $request)
	{
		$m = self::MODEL;
		$this->validate($request, $m::$rules);
		$model = $m::create($request->all());
		if($model){
			// insert meta
			$mMeta = self::META_MODEL;
			$metaInputs = $request->input('meta');			
			foreach ($metaInputs as $key => $value) {				
				$metaRow[$model->getKeyName()] = $model->getKey();
				$metaRow[self::FIELD_METAKEY] = $key;
				$metaRow[self::FIELD_METAVALUE] = $value;

				$dataArr[] = $metaRow;
			}			
			$mMeta::insert($dataArr);
			
			// get all meta
			$model['meta'] = $mMeta::where($model->getKeyName(), $model->getKey())->get();
		}else{
			return $this->respond(Response::HTTP_NOT_FOUND);			
		}
		
		return $this->respond(Response::HTTP_CREATED, $model);
	}

	public function put(Request $request, $id)
	{
		$m = self::MODEL;
		$mMeta = self::META_MODEL;

		$this->validate($request, $m::$rules);
		$model = $m::find($id);
		if(is_null($model)){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}	
		$model->update($request->all());

		// delete meta 
		$mMeta::where($model->getKeyName(), $model->getKey())->delete();
		// insert meta
		$metaInputs = $request->input('meta');			
		foreach ($metaInputs as $key => $value) {				
			$metaRow[$model->getKeyName()] = $model->getKey();
			$metaRow[self::FIELD_METAKEY] = $key;
			$metaRow[self::FIELD_METAVALUE] = $value;

			$dataArr[] = $metaRow;
		}			
		$mMeta::insert($dataArr);

		// get all meta
		$model['meta'] = $mMeta::where($model->getKeyName(), $model->getKey())->get();

		return $this->respond(Response::HTTP_OK, $model);
	}

	public function remove($id)
	{
		$m = self::MODEL;
		$model = $m::find($id);
		if(is_null($model)){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}
		
		// delete meta
		$mMeta = self::META_MODEL;
		$mMeta::where($model->getKeyName(), $model->getKey())->delete();

		// delete major
		$m::destroy($id);

		return $this->respond(Response::HTTP_OK, "Deleted");
	}

    protected function respond($status, $data = [])
    {
    	return response()->json($data, $status);
    }

}
```

### 6.1 การสร้าง Controller โดยใช้งาน template 

ต่อมาเราจะทำการสร้าง `App\Http\Controllers\CourseController.php` โดย `Course Controller` มี `Meta Table` ด้วย เราจึงเขียน code ดังนี้

```PHP
<?php namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\Response;

// สำหรับเรียกใช้งาน Domain ที่ต้องการ (ที่เก็บ Business logic)
use App\Http\Domains\CourseManagement\CourseDomain;

class CourseController extends Controller {

	/************************************************************
	 *         Default CRUD (All,Create,read,update,delete)     *
	 ************************************************************/

	const MODEL = "App\Course";

	// เพิ่มเสำหรับ table ที่มี Meta
	const META_MODEL = "App\CourseMeta";    
	const FIELD_METAKEY = "course_metakey";  // meta_key field name
	const FIELD_METAVALUE = "course_metavalue"; // meta_value field name

	/**
	 * สำหรับ Meta ให้ใช้
	 * use RESTMetaActions;
	 *
	 * แต่ถ้า table ธรรมดาให้ใช้
	 * use RESTActions;
	 */
	use RESTMetaActions;  



	/************************************************************
	 *     Addition Custom function for each controller kub     *
	 ************************************************************/

	public function getMetaByKey($courseId, $metaKey)
	{
		$result = CourseDomain::getMetaByKey($courseId, $metaKey);

		if(is_null($result)){
			return $this->respond(Response::HTTP_NOT_FOUND);
		}

		return $this->respond(Response::HTTP_OK, $result);
	}	

}
```

## 7. Domain

ในส่วนนี้จะเป็นส่วนที่เราทำมาเพื่อเก็บในส่วนของ `Business logic` ของเราในแต่ละ module และ จะถูกเรียกใช้งานโดย `controller` (ตาม ตย. ด้านบน) ซึ่งต่อไปเราจะทำการสร้าง `app\Http\Domains\CourseManagement\CourseDomain.php` 

```PHP
<?php namespace App\Http\Domains\CourseManagement;

// ดึง model ที่ต้องการมาใช้งาน 
use App\Course;

class CourseDomain {

	public static function getMetaByKey($courseId, $metaKey)
	{
		// ดึงข้อมูล course by id
		$course = Course::find($courseId);

		// ทำการดึง meta ออกมาโดยใช้ ORM ที่ต้องกำหนดค่าความสัมพันธ์ที่ model 
		$keyValue = $course->metas->where('course_metakey', $metaKey)->first();

		// return เฉพาะค่า value ที่ต้องการเท่านั้น
		return $keyValue->course_metavalue;
	}

	/* 
	  Write your awesome function here ...
	*/
}
```

## 8. Testing

เราสามารถใช้งาน [POSTMAN] (https://www.getpostman.com/) ช่วยในการทดสอบ api ได้ 
`http://localhost/SECU-API/course`

| Url | Type | Controller | Description |
|---------------|----------|--------------|----------------------------------------------------------------|
| /course | GET | CourseController@all | All Courses |
| /course/{id} | GET | CourseController@get | Fetch Courses By id  |
| /course | POST | CourseController@add | Create a course record |
| /course/{id} | PUT | CourseController@put | Update Course by id |
| /course/{id} | DELETE | CourseController@remove | Delete Courses by id |
| /course/{courseId}/meta/{metaKey} | GET | CourseController@getMetaByKey | [example] Get only meta value |

![postman](https://www.getpostman.com/img/v2/homepage/light-theme-main-view-min.png)