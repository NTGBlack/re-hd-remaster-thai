# RE HD Remaster แปลไทย — Thai translation mod for Resident Evil HD Remaster

**For Resident Evil / biohazard HD REMASTER (Steam, bhd.exe 1.1.0) · Windows · v1.0.1**

mod แปลไทย **ทั้งเกม** ทำงานในเกมโดยตรง ไม่แก้ไฟล์เกม — Thai translation of the whole game, runs inside the game, no game file is changed.

## ⬇️ ดาวน์โหลด / Download

**[Latest release](https://github.com/NTGBlack/re-hd-remaster-thai/releases/latest)** หรือ **[Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/277)**: `RE_HD_Remaster_Thai_<version>.zip` (ตรวจค่า SHA-256 ใน release notes)

![RE HD Remaster แปลไทย](assets/rehd-thai-title.jpg)
![บทสนทนาภาษาไทย](assets/rehd-thai-dialog.jpg)

## แปลอะไรบ้าง

- บทสนทนา คำบรรยาย และข้อความเวลาตรวจสอบสิ่งของ
- เอกสาร (ไฟล์) ทุกฉบับ
- ชื่อและคำอธิบายไอเทม (ตั้งให้ชื่อไอเทมเป็นอังกฤษได้)
- เมนู ตัวเลือก หน้าบันทึก/โหลด หน้าตั้งค่าภาษา
- รูปที่มีตัวหนังสือ: หน้าไตเติล เลือกตัวละคร/ความยาก หน้าสถานะ แผนที่ ตัวเลือก และ **คู่มือครบ 12 หน้า**
- ฟอนต์ **Kanit** สระและวรรณยุกต์วางถูกตำแหน่ง ไม่ทับกัน

![เมนูตัวเลือก](assets/rehd-thai-options.jpg)
![คู่มือภาษาไทย](assets/rehd-thai-manual.jpg)

## วิธีติดตั้ง

1. สำรองเซฟก่อน (`Steam\userdata\<id>\304240\remote`)
2. Steam → คลิกขวาที่เกม → **Manage → Browse local files**
3. แตกไฟล์ **ทั้งหมด** ลงโฟลเดอร์นั้น (`d3dx9_43.dll` ไว้ในโฟลเดอร์เดียวกับ `bhd.exe` (ไฟล์ .exe ของเกม) และมีโฟลเดอร์ `NTGBlack`)
4. เปิดเกม → **Options → Language → Display language** เลือก **ไทย** (อยู่ตำแหน่งเดิมของ English)

ตั้งค่าใน `NTGBlack\REHD_Thai.ini`: `ItemNames=thai` (ค่าเริ่มต้น) หรือ `ItemNames=english` (ชื่อไอเทมเป็นอังกฤษ คำอธิบายเป็นไทย)
ถอนการติดตั้ง: ลบ `d3dx9_43.dll` (ในโฟลเดอร์เดียวกับ `bhd.exe`) และ `NTGBlack\thai`, `NTGBlack\fonts`, `NTGBlack\REHD_Thai.ini`
ใช้ร่วมกับ [RE HD Remaster Cheat Menu](https://github.com/NTGBlack/re-hd-remaster-cheat-menu) ได้

แปลด้วยความช่วยเหลือของ AI และตรวจโดย NTGBlack เจอคำผิดหรือประโยคแปลก ๆ แคปหน้าจอแจ้งใน [Discord](https://discord.gg/U4ZAwR6mfP) ได้เลย (แนบ `NTGBlack\REHD_Thai_log.txt` ถ้าเป็นปัญหาการทำงาน)

---

### English
A Thai translation mod for Resident Evil HD Remaster (Steam). One `d3dx9_43.dll` plus the Thai text, images and the Kanit font in the `NTGBlack` folder. Text and images are replaced in memory while you play; no game file is changed.
**Install:** back up your save → extract **everything** into the game folder — the same folder as `bhd.exe` (the game's .exe) → start the game → Options → Language → Display language → **ไทย** (it replaces English).
**Uninstall:** delete `d3dx9_43.dll` and `NTGBlack\thai`, `NTGBlack\fonts`, `NTGBlack\REHD_Thai.ini`. Works together with the RE HD Remaster Cheat Menu.

## Links

🟠 [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/277) · 🌐 [Website](https://ntgblack.web.app/resident-evil-hd-remaster-thai) · 💬 [Discord](https://discord.gg/U4ZAwR6mfP) · 🧡 [Ko-fi](https://ko-fi.com/ntgblack)

Not affiliated with CAPCOM. Kanit font by Cadson Demak (SIL Open Font License 1.1). Uses MinHook (BSD-2-Clause). Mod source is not published.
