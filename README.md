# BMR Calculator App 💪

แอปพลิเคชันคำนวณค่า **BMR (Basal Metabolic Rate)** หรืออัตราการเผาผลาญพลังงานขั้นพื้นฐานของร่างกาย พัฒนาด้วย **React Native + Expo Router**

---

## 📱 ตัวอย่างหน้าจอ (Screenshots)

<p align="center">
  <img src="https://github.com/user-attachments/assets/d1f4a607-91be-4c22-b947-9248f6111bf0" width="300" alt="Splash Screen" />
  &nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/e4b707bb-55e7-435c-bc07-39ea51d99498" width="300" alt="BMR Calculator Screen" />
</p>

---

## ✨ ฟีเจอร์ (Features)

- 🎬 หน้า Splash Screen พร้อม Loading Indicator (หน่วงเวลา 3 วินาที ก่อนเข้าหน้าหลัก)
- 👤 เลือกเพศ ชาย / หญิง พร้อม UI ที่ไฮไลต์ปุ่มที่เลือก
- 📝 กรอก น้ำหนัก, ส่วนสูง, อายุ (รองรับ keyboard แบบตัวเลข)
- ✅ ตรวจสอบความถูกต้องของข้อมูล (Validation) ก่อนคำนวณ
- 🧮 คำนวณค่า BMR ตามสูตรมาตรฐาน Harris-Benedict
- 🎨 UI สวยงาม ใช้ฟอนต์ภาษาไทย **Kanit** จาก Google Fonts

---

## 🧮 สูตรการคำนวณ BMR

> **เพศชาย:** `BMR = 66 + (13.7 × น้ำหนัก kg) + (5 × ส่วนสูง cm) − (6.8 × อายุ)`
>
> **เพศหญิง:** `BMR = 665 + (9.6 × น้ำหนัก kg) + (1.8 × ส่วนสูง cm) − (4.7 × อายุ)`

---

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

| เทคโนโลยี | เวอร์ชัน |
|---|---|
| React Native | 0.81.5 |
| React | 19.1.0 |
| Expo SDK | ~54.0.33 |
| Expo Router | ~6.0.23 |
| TypeScript | ~5.9.2 |
| @expo-google-fonts/kanit | ^0.4.1 |

---

## 📂 โครงสร้างโปรเจกต์

```
rn-bmr-v2-app/
├── app/
│   ├── _layout.tsx      # Root Layout + โหลด Google Fonts
│   ├── index.tsx        # หน้า Splash Screen
│   └── bmr.tsx          # หน้าคำนวณ BMR หลัก
├── assets/
│   └── images/          # ไอคอนเพศชาย/หญิง และรูปภาพอื่นๆ
├── app.json             # Expo configuration
├── package.json
└── tsconfig.json
```

---

## 🚀 เริ่มต้นใช้งาน (Getting Started)

### 1. ติดตั้ง Dependencies

```bash
npm install
```

### 2. รันแอปพลิเคชัน

```bash
npx expo start
```

### 3. เปิดแอปบนอุปกรณ์

หลังจากรันคำสั่งข้างบน คุณสามารถเปิดแอปได้หลายช่องทาง:

- 📱 **Expo Go** (สแกน QR code บนมือถือ)
- 🤖 **Android Emulator**
- 🍎 **iOS Simulator**
- 🌐 **Web Browser** (กด `w` ใน terminal)

---

## 👨‍🎓 ผู้พัฒนา (Developer)

- **ชื่อ:** Chanathip Chueycherm
- **รหัสนักศึกษา:** 6852D10005
- **GitHub:** [@chanathip66](https://github.com/chanathip66)

---

## 📄 License

โปรเจกต์นี้จัดทำขึ้นเพื่อการศึกษา (Educational Purpose Only)

