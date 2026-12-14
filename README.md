<div align="center">

<img src="screenshots/quickpad.png" width="76" alt="Quickpad">

# Quickpad

**เปิดแท็บ ลองโค้ด ดูผล แล้วกลับมาทำต่อได้ทันที**

Windows x64 &nbsp; · &nbsp; Portable &nbsp; · &nbsp; 6 ภาษา &nbsp; · &nbsp; Freeware

[**ดาวน์โหลดสำหรับ Windows**](https://github.com/DOITC2/Quickpad/releases/latest) &nbsp; · &nbsp; [มีอะไรใหม่](CHANGELOG.md) &nbsp; · &nbsp; [แจ้งปัญหา](https://github.com/DOITC2/Quickpad/issues)

<img src="screenshots/suggestions.png" alt="Quickpad แสดงคำแนะนำ C# บนธีม Dracula" width="900">

</div>

## ลองโค้ดแรกในหนึ่งนาที

1. เปิด [Releases](https://github.com/DOITC2/Quickpad/releases) แล้วดาวน์โหลด **Quickpad-1.6.0-x64.exe** และ **SHA256SUMS.txt** จากส่วน Assets
2. ตรวจค่า SHA-256 ตามวิธีด้านล่าง เปิดไฟล์พกพา แล้วเลือกภาษาที่ขึ้น **Ready** จากมุมขวาบน
3. กด **Insert template** ในแท็บว่าง แล้วกด **Ctrl + Enter** เพื่อรัน ถ้าพร้อมใช้งานจะเห็น `Hello, World!` และ `Exit 0` ใน Output

Quickpad ใช้เครื่องมือภาษาจากเครื่องคุณ ติดตั้งเฉพาะภาษาที่ต้องการรัน แล้วเลือก **Refresh Runtimes** จากเมนู F1 หากยังไม่มีเครื่องมือก็เขียนและบันทึกไฟล์ได้

| ภาษา | เครื่องมือ | ภาษา | เครื่องมือ |
| --- | --- | --- | --- |
| Python | Python 3 | JavaScript | Node.js |
| C | GCC | C++ | G++ |
| C# | .NET SDK หรือ csc | Rust | rustc |

## ทำงานในหน้าต่างเดียว

| ลองทำสิ่งนี้ | วิธีใช้ |
| --- | --- |
| เทียบวิธีแก้โจทย์ | เปิดหลายแท็บ เลือก **Compare** แล้วเปิดเลื่อนพร้อมกัน |
| หาคำสั่งที่จำไม่ได้ | กด **F1** แล้วค้นหาชื่อคำสั่ง ภาษา แท็บ หรือธีม |
| เติมโค้ด | กด **Ctrl + Space** แล้วเลือกด้วย **Tab** หรือ **Enter** |
| ทดสอบคำสั่ง | กด **Ctrl + Shift + T** เพื่อเปิด PowerShell ในแท็บใหม่ |
| ตั้งเวลาพัก | เลือกรูปนาฬิกา แล้วเริ่ม Focus, Break หรือตั้งปลุก |
| กลับมาทำต่อ | กด **Ctrl + Shift + Space** เพื่อซ่อนหรือเรียกหน้าต่าง ดูคีย์จริงจากแถบด้านบน |

<table>
<tr><td width="50%"><img src="screenshots/clock.png" alt="นาฬิกาจับเวลาและเตือนพัก"></td><td width="50%"><img src="screenshots/mocha.png" alt="ปรับสีธีม Catppuccin Mocha"></td></tr>
<tr><td align="center"><b>จับเวลาและเตือนพัก</b></td><td align="center"><b>ธีมสำเร็จรูปและสีที่ปรับเองได้</b></td></tr>
</table>

## เปิดพร้อม Windows

เปิด **Settings → Windows startup** หรือกด **F1** พิมพ์ `เปิดเครื่อง` แล้วเลือกโหมดและกด **Save startup** การตั้งค่านี้มีผลตอนลงชื่อเข้า Windows ครั้งถัดไปสำหรับบัญชีปัจจุบัน

| โหมด | เมื่อเข้าสู่ระบบ |
| --- | --- |
| Off | เปิดเองเมื่อต้องการ เป็นค่าเริ่มต้น |
| Open the window | เปิดหน้าต่างพร้อมแท็บเดิม |
| Start in System Tray | ทำงานเบื้องหลัง คลิกไอคอนใน Tray หรือใช้คีย์ลัดเพื่อแสดงหน้าต่าง |

Quickpad ใช้ไฟล์ `.exe` ที่แสดงในหน้าตั้งค่าโดยตรง เก็บไว้ในโฟลเดอร์ที่ไว้ใจได้และเข้าถึงได้ตอนลงชื่อเข้าใช้ หากย้ายไฟล์ เปลี่ยนชื่อ หรือเปลี่ยนรุ่น ให้เลือก **Quit Quickpad** จาก Tray แล้วเปิดไฟล์ใหม่ด้วยตัวเอง เข้าเมนูเดิมและเลือก **Use this file** เพื่อเปลี่ยนพาธ ถ้า Windows ปิดรายการไว้ ให้กด **Enable startup** เฉพาะเมื่อต้องการเปิดอีกครั้ง เลือก **Off** ก่อนลบโปรแกรมเพื่อเอารายการเริ่มอัตโนมัติออก

![ตัวเลือกเปิดพร้อม Windows](screenshots/startup.png)

## ตรวจไฟล์และอัปเดต

เปิด PowerShell ในโฟลเดอร์ดาวน์โหลด แล้วเปรียบเทียบผลกับรายการใน `SHA256SUMS.txt` ของรุ่นเดียวกัน

~~~powershell
Get-FileHash -Algorithm SHA256 .\Quickpad-1.6.0-x64.exe
~~~

รุ่นนี้ยังไม่มีลายเซ็นดิจิทัลของผู้เผยแพร่ ค่าแฮชช่วยตรวจว่าไฟล์ตรงกัน หากค่าไม่ตรงกันอย่าเปิดไฟล์

กด **F1 → Check for updates** หรือเปิด **Settings → Check for updates** แอปจะขอข้อมูลรุ่นล่าสุดจาก GitHub เมื่อกดตรวจเท่านั้น เลือก **Open GitHub Releases** เพื่อดาวน์โหลดเอง จากนั้นเลือก **Quit Quickpad** ใน System Tray ก่อนเปิดไฟล์ใหม่

> [!IMPORTANT]
> รันเฉพาะโค้ด โปรแกรมแปลภาษา และคำสั่งที่คุณไว้ใจ โปรแกรมที่รันและ Terminal มีสิทธิ์ของบัญชี Windows ที่เปิดแอป Quickpad จดจำแท็บ โค้ด และข้อมูล Input บนเครื่องเป็นข้อความที่ไม่ได้เข้ารหัส หลีกเลี่ยงการวางรหัสผ่านหรือคีย์ลับ [อ่านเพิ่มเติม](SECURITY.md)

## สิทธิ์การใช้และการติดต่อ

ใช้ได้ฟรีทั้งส่วนตัว การศึกษา และเชิงพาณิชย์ สงวนสิทธิ์ในโค้ดของ Quickpad ห้ามขายต่อ ดัดแปลง หรือแจกไฟล์ต่อ หากจะแนะนำเพื่อน โปรดแชร์ [ลิงก์ดาวน์โหลดทางการ](https://github.com/DOITC2/Quickpad/releases)

[เงื่อนไขฉบับเต็ม](LICENSE.txt) · [เครดิตและสิทธิ์ไลบรารี](THIRD_PARTY_NOTICES.md) · [ซอร์ส FFmpeg และส่วนประกอบภายนอก](SOURCES.md) · [รายงานปัญหาอย่างปลอดภัย](SECURITY.md)

© 2026 DOITC2
