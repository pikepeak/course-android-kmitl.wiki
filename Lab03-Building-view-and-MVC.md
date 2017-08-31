สิ่งที่ได้ศึกษาในหัวข้อนี้คือ
1. การทำงานขอ android เป็น Single thread
2. จำนวนlayoutบน app android ไม่ควรเกิน 3-5 ชั้น
3. หลักการเขียน android ที่ดีควรเป็น MVC
4. model คือ สิ่งที่ใช้จัดเก็บข้อมูล หริือ เรียกข้อมูลมาจากdatabase ในรูปแบบของ object
5. view คือ ส่วนเเสดงผลที่รับข้อมูลจาก model เพื่อเปลี่ยนแปลงการเเสดงผล เเละ รวมไปถึงระบบเสียงด้วย
   ใน android จะถูก extend มาจากclass View เพื่อใช้งาน override method ที่มีผลในการเเสดงผล
6. Controller คือ ส่วนในการรับการตอบสนองจากการดักจับ action หรือ input ที่เกิดขึ้น เพื่อประมวลผลเเละนำไปupdate ใน model
7. การพัฒนา app บนandroid ต้องระวังการที่app ปิดตัวลงเนื่องจากทำงานไม่ได้เกิด error บนตัวcode

สิ่งที่ได้เรียนรู้จากlabนี้
1. เราสร้างclassประเภท model เพื่อเก็บข้อมูลหรือเปลี่ยนเเปลงค่าในรูป object 
2. เราจะส่งค่าจากmodel ไป view ด้วยการจากวิธีการสร้าง interface ใน model เเล้วให้ MainActivity implements method ซึ่งใน method
   จะเรียก method จาก object ที่เป็น View
3. เราสามารถเรียก override method onTouchEvent เพื่อรับ action จากบนหน้าจอได้
4. พิกัดที่ได้จากการ touch/press(onTouchEvent) จะไม่ตรงกับค่า Viewที่เราได้สร้างขึ้น

สิ่งที่ได้ทำเพิ่มเติมจากการบ้าน
1. เเต่ละจุดจะทุก random สี
2. เลือกลบจุดที่ต้องการออกได้ ด้วยการ touch/press ซ้ำที่จุดเดิม