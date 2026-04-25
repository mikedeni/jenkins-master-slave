# Jenkins Master-Slave Setup

## Objective
Set up a Jenkins Master-Slave architecture using Docker containers.

## Requirements
- Jenkins Master รันใน Docker container
- Jenkins Slave รันใน Docker container (คนละตัว)
- เชื่อมกันด้วย SSH
- รัน pipeline job บน slave ได้

---

## ขั้นตอนการทำทั้งหมด

### ขั้นที่ 1 — เตรียม Code (แก้ไฟล์)
ต้องเพิ่ม slave container เข้าโปรเจ็ค:
- สร้าง `jenkins-slave/Dockerfile` — image ของ slave
- แก้ `compose.yml` — เพิ่ม slave service

### ขั้นที่ 2 — รัน Docker
```bash
docker compose up -d
```
Master และ Slave จะรันขึ้นมาทั้งคู่

### ขั้นที่ 3 — ตั้งค่า Jenkins Master (ผ่าน Web UI)
1. เปิด browser ไป `http://localhost:8080`
2. ทำ initial setup (กรอก admin password)
3. ติดตั้ง plugin ที่แนะนำ

### ขั้นที่ 4 — เพิ่ม Slave Node (ผ่าน Web UI)
1. ไป Manage Jenkins → Nodes
2. เพิ่ม node ชื่อ `slave-01`
3. ใส่ IP ของ slave container + SSH credentials

### ขั้นที่ 5 — สร้าง Pipeline Job (ผ่าน Web UI)
1. สร้าง job แบบ Pipeline
2. ชี้ไปที่ `Jenkinsfile` ในโปรเจ็ค

### ขั้นที่ 6 — รัน Pipeline
1. กด Build Now
2. ดู log ว่ารันบน `slave-01` จริง
3. เห็น hostname, whoami, uname -a = สำเร็จ
