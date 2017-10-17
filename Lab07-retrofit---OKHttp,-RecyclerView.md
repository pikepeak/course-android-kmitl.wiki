lab07 
-ได้เรียนการเชื่อมต่อ Android Network Library ที่เป็นการเชื่อมระหว่าง mobile กับ Server 
-โดยตัวที่เเนะนำคือ Retroﬁt + OKHttp เพราะว่า support ทั้ง background thread, GSON/JACKSON
-โดยเเลกเปลี่ยนข้อมูลผ่าน JSON/XML
- JSON ของดีคือประหยัดBandwidth มีโครงสร้างคือเก็บข้อมูล เป็น Key-Value ทำให้อ่านง่าย
- ต้องขออนุญาตเชื่อมต่อ Internet ใน Manifest ﬁle
-กฏ Android : Android ไม่อนุญาตให้ เรียก Network จาก MainThread , Android ไม่อนุญาตให้ ยุ่งกับ View จาก Thread อื่น นอกจาก UIThread
- RecyclerView คือวิธีการเเสดงข้อมูลหลายอย่าง ได้หลายรูปแบบ
ประกอบด้วย 
1. RecyclerView เป็นวิวหลัก
2. ItemView เป็นวิวย่อย ที่แสดงแต่ละอัน
3. Adapter เป็นตัวจัดการวิว 