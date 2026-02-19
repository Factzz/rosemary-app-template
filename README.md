# 🛠️ Rosemary OS Developer Kit

ยินดีต้อนรับนักพัฒนา! Repository นี้คือชุดเครื่องมือและเทมเพลตสำหรับสร้างแอปพลิเคชัน (Plugins/Apps) เพื่อนำไปแสดงผลบนหน้าร้านค้า (Store) ของ **Rosemary OS** แอปของคุณจะเป็นไฟล์ HTML/JS/CSS แบบ Single File Component ที่ถูกดึงเข้าไปรันในหน้าระบบของ Rosemary OS ได้อย่างแนบเนียนเสมือนเป็น Native App 

---

## 🚀 เริ่มต้นการสร้างแอป

1. **Fork** repository นี้ไปยัง GitHub ของคุณ
2. แก้ไขไฟล์ `app-template.html` เพื่อสร้าง UI และเขียน Logic การทำงานของคุณ
3. อัปโหลดรูป **Icon** และ **Cover** ขึ้น GitHub ของคุณ
4. ส่งแอปของคุณขึ้น **Rosemary Store** (ดูวิธียื่นขอลง Store ในหัวข้อด้านล่าง)

---

## 📚 SDK Documentation (API Reference)

เรามี `RosemarySDK` ให้นักพัฒนาเรียกใช้งานเพื่อสื่อสารกับฮาร์ดแวร์ ESP32 ได้โดยตรงอย่างง่ายดาย

### 1. การนำเข้า SDK (Import)
คุณสามารถดึง SDK เข้ามาใช้งานใน `<script type="module">` ได้ทันที
```javascript
import { RosemarySDK } from './js/sdk.js';
2. ดึงข้อมูลระบบ RosemarySDK.getSystemInfo()
ใช้อ่านข้อมูลปัจจุบันทั้งหมดของระบบ เช่น อุณหภูมิ, ความชื้น, สถานะปั๊ม, ข้อมูลต้นไม้ทุกโซน

JavaScript
const sysInfo = await RosemarySDK.getSystemInfo();

// ตัวอย่างการเรียกใช้ข้อมูล
console.log("อุณหภูมิปัจจุบัน:", sysInfo.env.temp); 
console.log("รายการต้นไม้ทั้งหมด:", sysInfo.plants);   
3. สั่งงานบอร์ด RosemarySDK.updatePlantConfig(plantId, config)
สั่งเปลี่ยนค่าเป้าหมายความชื้น (threshold) หรือระยะเวลารดน้ำ (duration) ของต้นไม้

⚠️ หมายเหตุ: หากระยะเวลา (duration) ถูกตั้งค่าเกิน 60 วินาที ระบบหลักจะเข้าสู่โหมด App Control โดยอัตโนมัติ พร้อมแสดงหน้าต่างว่าแอปของคุณกำลังควบคุมระบบอยู่

JavaScript
await RosemarySDK.updatePlantConfig(12345, { 
    threshold: 40,  // รดน้ำเมื่อความชื้นต่ำกว่า 40%
    duration: 1800  // สั่งรดน้ำเป็นเวลา 1,800 วินาที
});

// แนะนำให้เรียกคำสั่งนี้ต่อท้าย เพื่อบังคับให้ UI หน้าหลักของระบบอัปเดตข้อมูลทันที
if(window.loadData) window.loadData();
4. แสดงการแจ้งเตือน window.showToast(message)
เรียกใช้แจ้งเตือนแบบ Pop-up เด้งขึ้นมาจากด้านล่างจอ (Native Toast ของระบบ)

JavaScript
if(window.showToast) {
    window.showToast("บันทึกการตั้งค่าสำเร็จ!");
}
📦 วิธีส่งแอปขึ้น Rosemary Store (Submit App)
เมื่อคุณเขียนแอปเสร็จและ Push โค้ดทั้งหมดขึ้น GitHub ของคุณแล้ว ให้ทำตามขั้นตอนนี้เพื่อนำแอปเข้า Store เพื่อให้ผู้ใช้คนอื่นดาวน์โหลด:

ไปที่ Repository หลักของร้านค้า: rosemary-store

เปิดไฟล์ apps.json และกดแก้ไข (Edit)

นำข้อมูล JSON ด้านล่างนี้ไปต่อท้าย Array เดิม (อย่าลืมใส่ลูกน้ำ , คั่นระหว่างแอปตัวก่อนหน้า)

กดสร้าง Pull Request (PR) และรอการอนุมัติจากทีมงาน

ตัวอย่างข้อมูลสำหรับเพิ่มลงใน apps.json
JSON
{
    "id": "your-app-id",
    "name": "ชื่อแอปของคุณ",
    "desc": "คำอธิบายแอปสั้นๆ (แสดงในหน้าร้านค้า)",
    "icon": "fa-star",         
    "color": "#FF9500",        
    "version": "1.0.0",
    "author": "ชื่อนักพัฒนา (ของคุณ)",
    "readmeUrl": "[https://raw.githubusercontent.com/username/repo/main/README.md](https://raw.githubusercontent.com/username/repo/main/README.md)",
    "coverImg": "[https://raw.githubusercontent.com/username/repo/main/assets/cover.jpg](https://raw.githubusercontent.com/username/repo/main/assets/cover.jpg)",
    "devImg": "[https://avatars.githubusercontent.com/u/your_github_id](https://avatars.githubusercontent.com/u/your_github_id)",
    "appUrl": "[https://raw.githubusercontent.com/username/repo/main/app.html](https://raw.githubusercontent.com/username/repo/main/app.html)",
    "contributors": []
}
💡 Tip: ไอคอนแอป (icon) รองรับคลาสของ FontAwesome 6 Free (เช่น fa-bolt, fa-robot, fa-leaf) สามารถค้นหาไอคอนได้ฟรีที่ fontawesome.com/search