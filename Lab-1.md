# ใบงานที่ 1 เรื่อง การเขียนโปรแกรม Win32 ด้วยภาษา C
##วัตถุประสงค์

1. เพื่อให้นักศึกษาสามารถบอกวิธีการเขียนโปรแกรมบน Windows ด้วยฟังก์ชัน Win32 API ได้
2. เพื่อให้นักศึกษาสามารถใช้เครื่องมือต่างๆ ในการสร้าง Application บน IDE ได้

##ลำดับการทดลอง

1. เรียกโปรแกรม Microsoft Visual Studio 
2. สร้าง Project ใหม่  โดยเลือกเมนู File >> New >> Project… (Ctrl+Shift+N) จะปรากฏหน้าต่าง New Project ดังรูปที่ 1 ให้ทำตามขั้นตอน 2.1 – 2.4
![](https://github.com/Desktop-Programming-Lab-2559/LAB-01/blob/master/imgs/pic1.png)
    2.1 ช่อง Templates: ให้เลือก Visual C++ และเลือกชนิด project เป็น Empty Project

    2.2 ช่อง Name: ให้ใส่ชื่อของ Project เป็น EasyWin32

    2.3 ช่อง Location: ให้เลือกตำแหน่งที่จะสร้าง Project

    2.4 ส่วนที่เหลือ ให้คงไว้ตามที่ปรากฏ กด OK 

3 เพิ่ม source code ให้กับ project โดยการเลือกเมนู PROJECT >> Add New Item…
   
    3.1 ตั้งชื่อไฟล์เป็น EasyMain.cpp
    3.2 กด Add เพื่อเพิ่มไฟล์


4 พิมพ์โปรแกรมดังต่อไปนี้ลงในไฟล์ EasyMain.cpp
 
```c 
#include <windows.h>
int WINAPI
WinMain(HINSTANCE hInst, HINSTANCE hPrev, LPSTR  lpCmdLine, int nCmdshow)
{
	MessageBox(NULL, "Hello World! This is my first win32 program!",
		"Lesson1", MB_OK);
	return 0;
}
```

**หมายเหตุ**
ใน Windows นั้น ฟังก์ชันแรกในโปรแกรมของเราที่จะถูกเรียกใช้คือ WinMain ต่างจากในภาษา C ที่ใช้ main()<br>
อ่านเพิ่มเติม 
* [WinMain entry point](https://msdn.microsoft.com/en-us/library/windows/desktop/ms633559(v=vs.85).aspx)
* [MessageBox](https://msdn.microsoft.com/en-us/library/windows/desktop/ms645505(v=vs.85).aspx)
* [HINSTANCE](https://msdn.microsoft.com/en-us/library/windows/desktop/aa383751(v=vs.85).aspx)

5 กดปุ่ม Ctrl+F5 เพื่อดูผลการทำงานของโปรแกรม

## บันทึกผลการทดลอง

 [ให้สรุปผลการทดลอง แล้ว commit changes จากนั้นให้ส่งไปที่ edmodo]

## คำถาม 
1. นักศึกษาพบปัญหาในการคอมไพล์โปรแกรมหรือไม่ ถ้าเจอให้บอกที่ผิดและแนวทางการแก้ไข
2. ให้ทดลองแก้ไข <code> MessageBox(...) </code> โดยการเปลี่ยน <code> MB_OK </code> เป็นค่าอื่นๆ  (ดูได้จากอ้างอิงด้านล่าง)

```c 
 	MessageBox(NULL, "Hello World! This is my first win32 program!", "Lesson1", MB_OK);
```
				


##[อ้างอิง](https://github.com/Desktop-Programming-Lab-2559/LAB-01/wiki/References)
WinMain (..), MessageBox(..) 
 
* [theForger's Win32 API Programming Tutorial](http://www.winprog.org/tutorial/start.html)
* [Win32 programming tutorials](http://www.win32developer.com/tutorial.shtm)


##ID ต่างๆ ที่น่าสนใจ

ID  | Icon
---|---
MB_ICONQUESTION | <img src="http://www.win32developer.com/images/iconquestion.jpg" alt="MB_ICONQUESTION" width="40" height="40">
MB_ICONWARNING |  <img src="http://www.win32developer.com/images/iconwarning.jpg" alt="MB_ICONWARNING" width="40" height="40">  
MB_ICONINFORMATION | <img src="http://www.win32developer.com/images/iconinformation.jpg" alt="MB_ICONINFORMATION" width="40" height="40"> 
MB_ICONERROR | <img src="http://www.win32developer.com/images/iconerror.jpg" alt="MB_ICONERROR" width="40" height="40"> 

นอกจาก element หลักๆ แล้ว เรายังสามารถใช้ไอคอนต่างๆ ร่วมกันได้  (เช่น Yes, No, Cancel, เป็นต้น)

ID  | Icon ต่างๆ 
---|---
MB_ABORTRETRYIGNORE | Abort, Retry และ Ignore
MB_CANCELTRYCONTINUE | Cancel, Try Again และ Continue
MB_HELP | Help
MB_OK | OK
MB_OKCANCEL | OK และ  Cancel
MB_RETRYCANCEL | Retry และ  Cancel
MB_YESNO | Yes และ No
MB_YESNOCANCEL | Yes, Noและ Cancel


เมื่อเรากดปุ่มต่างๆ บน messagebox ระบบจะส่ง message กลับมาตาม ID ของปุ่มที่เรากด ได้แก่
ID  |  เหตุการณ์ที่ส่ง ID กลับจาก MessageBox 
---|---
IDABORT | เมื่อกดปุ่ม Abort
IDCANCEL | เมื่อกดปุ่ม Cancel  
IDCONTINUE | เมื่อกดปุ่ม Continue 
IDIGNORE | เมื่อกดปุ่ม Ignore 
IDNO | เมื่อกดปุ่ม No 
IDOK | เมื่อกดปุ่ม OK 
IDRETRY | เมื่อกดปุ่ม Retry 
IDTRYAGAIN | เมื่อกดปุ่ม Try Again
IDYES | เมื่อกดปุ่ม Yes

ตัวอย่าง
```c 

  int nResult = MessageBox(NULL,
                   "An example of Cancel,Retry,Continue",
                   "Hello Message Box!",
                   MB_ICONERROR|MB_ABORTRETRYIGNORE);
```
