เรากรณีที่เราต้องการ UPDATE หรือ DELETE ข้อมูล เราต้องจะต้องทำการส่งค่าผ่าน form โดยมีเทคนิคดังนี้ครับ 

```ให้เราทำการสร้างตัวแปรแบบ Hidden แล้วส่ง _method ไปด้วย```

#### กรณี UPDATE - รับ input เป็น PUT 

```
<form ...>
  ...
  ...
  <input type="hidden" name="_method" value="PUT">
  <input type="submit" value="Submit">
</form>
```

#### กรณี DELETE - รับ input เป็น DELETE 

```
<form ...>
  ...
  ...
  <input type="hidden" name="_method" value="DELETE">
  <input type="submit" value="Submit">
</form>
```

