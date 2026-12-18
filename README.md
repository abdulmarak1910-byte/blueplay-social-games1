# BLUEPLAY — Social Games

แพลตฟอร์มเกมจำลองเพื่อความบันเทิง ใช้เครดิตทดลองเท่านั้น

## ขอบเขต
- เครดิตทดลองไม่มีมูลค่าเงินจริง
- ไม่มีฝากเงิน ถอนเงิน โอนเครดิต หรือแลกรางวัล
- ไม่มีเครื่องมือแทรกแซงผลเกมเพื่อเอาเปรียบผู้เล่น

## ติดตั้ง
1. Node.js 20+
2. สร้าง PostgreSQL database และรัน `schema.sql`
3. คัดลอก `.env.example` เป็น `.env` แล้วกำหนด `DATABASE_URL` และ `SESSION_SECRET`
4. รัน `npm install` และ `npm start`
5. เปิด `http://localhost:3000`

## Render
Build Command: `npm install`; Start Command: `npm start`; ตั้งค่า `DATABASE_URL`, `SESSION_SECRET`, `NODE_ENV=production` ใน Environment

สถานะ: Starter project สำหรับพัฒนา ยังไม่ได้เชื่อมฐานข้อมูลหรือ Deploy ใช้งานจริง


## F1 Admin Console
- Admin URL: `/admin.html`
- Configure Render environment variables: `ADMIN_USERNAME` and `ADMIN_PASSWORD` (at least 14 characters), plus `DATABASE_URL`, `SESSION_SECRET`, and `NODE_ENV=production`.
- On startup, the server provisions the configured admin account and creates the audit table.
- Admins can search members, add/remove **demo credits only**, suspend/restore member accounts, and issue a one-time temporary password reset. All admin actions are audited.
- Never put secrets in source control. Change the admin password by updating `ADMIN_PASSWORD` in Render and restarting after arranging the account credential update; do not share temporary passwords in public channels.
- This project deliberately has no real-money deposits, withdrawals, cash-out, or per-player win-rate manipulation.
