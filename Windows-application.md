#Windows application
ในการสร้างแอพพลิเคชั่นของวินโดว์นั้นจะต้องมีส่วนประกอบหลัก 2 ส่วนด้วยกัน ได้แก่
###1 ฟังก์ชัน WinMain()
 WinMain() ทำหน้าที่คล้ายกับฟังก์ชัน main ในภาษา C โดยทั่วไป ซึ่งจะถือเป็นจุดเริ่มต้นของการทำงานของ application
###2 windows function
 window function  จะต่างจากฟังก์ชันทั่วไปในภาษาซี เนื่องจากมันจะไม่ถูกเรียกใช้โดยตรงจาก WinMain() แต่จะถูกเรียกใช้จากระบบปฏิบัติการ ซึ่งจริงๆ แล้วโปรแกรมของเรานั้นเอง ที่จะเป็นผู้บอกให้ windows เรียกใช้ฟังก์ชันเหล่านี้ผ่านกระบวนการส่ง message
## หน้าที่ของ WinMain()
 WinMain() มีหน้าที่หลัก 3 อย่างคือ<br>
 1 การเตรียมงาน (initials )เช่นการขึ้นทะเบียนApplication และการสร้างวินโดว์เป็นต้น<br>
 2 การสร้าง message loop เพื่อส่ง message ไปยังระบบปฏิบัติการ เพื่อให้เรียกใช้วินโดว์ฟังก์ชั่น<br>
 3 การจบ application เมื่อได้รับแมสเสจ WM_QUIT<br>
```cpp
int WINAPI wWinMain(
    HINSTANCE hInst,
    HINSTANCE hPrevInst,
    LPWSTR lpCmdLine,
    INT nShowCmd )
{

}
```

