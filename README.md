<div align="center">

# 📸 Photogrammetry

### My Lab — งานปฏิบัติการวิชา Photogrammetry

![Status](https://img.shields.io/badge/Status-Lab%201-blue?style=for-the-badge)
![Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Drive](https://img.shields.io/badge/Dataset-Google%20Drive-34A853?style=for-the-badge&logo=googledrive&logoColor=white)

</div>

---

## 📖 เกี่ยวกับโปรเจกต์

Repository นี้ใช้เก็บงานปฏิบัติการ (Lab) ของวิชา **Photogrammetry** ประกอบด้วยไฟล์ Notebook สำหรับประมวลผลภาพ และลิงค์สำหรับดาวน์โหลดภาพที่ใช้ในแต่ละ Lab

---

## 📂 โครงสร้างโปรเจกต์

```text
Lab1 Photogrametry/
├── 📁 data/
│   └── 📁 tablet/
│       ├── 📁 exif/                    # ข้อมูล EXIF ของภาพ
│       ├── 🖼️ IMG_20261214_......      # ภาพถ่ายแท็บเล็ตหลายมุมมอง
│       └── ...
├── 📓 Lab1_67070297_tablet.ipynb       # Notebook งาน Lab 1
└── 📄 README.md                        # ไฟล์ที่คุณกำลังอ่านอยู่
```

> ⚠️ โฟลเดอร์ `data/` **ไม่ได้อยู่ใน GitHub** ต้องดาวน์โหลดจาก Google Drive แล้ววางตามโครงสร้างด้านบน

---

## 🖼️ ชุดภาพสำหรับ Lab 1

ดาวน์โหลดไฟล์ภาพที่ใช้ใน **Lab 1** ได้จากลิงค์ด้านล่าง

<div align="center">

[![Download Images](https://img.shields.io/badge/⬇️%20ดาวน์โหลดภาพ-Lab%201-34A853?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1l6E7jxVDvYtKQlw8oyIwKyLRGgXr5S_j?usp=sharing)

</div>

🔗 **ลิงค์ตรง:** https://drive.google.com/drive/folders/1l6E7jxVDvYtKQlw8oyIwKyLRGgXr5S_j?usp=sharing

> 💡 **หมายเหตุ:** หลังดาวน์โหลดแล้ว ให้วางโฟลเดอร์ `data/` ไว้ในโฟลเดอร์เดียวกับ Notebook (ดูรายละเอียดในหัวข้อ "วิธีใช้งาน")

---

## 🚀 วิธีใช้งาน

1. **Clone** repository นี้
   ```bash
   git clone https://github.com/AungMoonLord/Photogrammetry.git
   cd Photogrammetry
   ```
2. **ดาวน์โหลดภาพ** จากลิงค์ Google Drive ด้านบน แล้วแตกไฟล์ (ถ้าเป็น .zip)
3. **วางโฟลเดอร์ `data/`** ไว้ในโฟลเดอร์เดียวกับไฟล์ Notebook ให้ได้โครงสร้างดังนี้
   ```text
   Lab1 Photogrametry/
   ├── data/
   │   └── tablet/        ← ภาพทั้งหมด + โฟลเดอร์ exif อยู่ในนี้
   ├── Lab1_67070297_tablet.ipynb
   └── README.md
   ```
4. **เปิด Notebook** ด้วย Jupyter หรือ Google Colab
   ```bash
   jupyter notebook Lab1_67070297_tablet.ipynb
   ```
5. **รันโค้ด** ทีละเซลล์ตามลำดับ

> 💡 **ถ้ารันบน Google Colab:** อัปโหลดโฟลเดอร์ `data/` ขึ้น Colab (หรือ Mount Google Drive) ให้ path ตรงกับที่โค้ดเรียกใช้ เช่น `data/tablet/`

---

## 🛠️ เครื่องมือที่ใช้

| เครื่องมือ | รายละเอียด |
|:---:|:---|
| 🐍 Python | ภาษาหลักสำหรับประมวลผล |
| 📓 Jupyter Notebook | สภาพแวดล้อมสำหรับเขียนและรันโค้ด |
| ☁️ Google Drive | แหล่งเก็บชุดภาพสำหรับ Lab |

---

## 📌 รายการ Lab

- [x] **Lab 1** — เสร็จเรียบร้อย
- [ ] Lab 2
- [ ] Lab 3

---

## 👤 ผู้จัดทำ

**AungMoonLord**
🔗 [GitHub Profile](https://github.com/AungMoonLord)

---

<div align="center">

⭐ ถ้าชอบโปรเจกต์นี้ อย่าลืมกด Star ให้ด้วยนะ ⭐

</div>
