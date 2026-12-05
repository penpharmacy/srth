เวอร์ชันเซิร์ฟเวอร์กลาง (ไม่ต้องล็อกอิน / ผู้ใช้ไม่ต้องมี API key)

โครงสร้าง: index.html (GitHub Pages) → worker.js (Cloudflare Worker เก็บ API key) → Anthropic API

ตั้งค่า (ทำครั้งเดียว)
สมัคร Cloudflare (ฟรี) และติดตั้ง Node.js
แก้ wrangler.toml บรรทัด ALLOWED_ORIGINS เป็น origin ของเว็บคุณ เช่น https://somchai.github.io
ในโฟลเดอร์นี้รัน:
npx wrangler login
npx wrangler secret put ANTHROPIC_API_KEY     # วาง API key
npx wrangler secret put ACCESS_CODE           # ตั้งรหัสเข้าใช้งาน (แนะนำ)
npx wrangler deploy
จะได้ URL เช่น https://drug-proxy.xxx.workers.dev นำไปใส่ในตัวแปร PROXY_URL บรรทัดต้นๆ ของสคริปต์ใน index.html
อัปโหลด index.html ขึ้น GitHub → Settings → Pages → Deploy from a branch (main / root)
แจกลิงก์และรหัสเข้าใช้งานให้ผู้ใช้
ความปลอดภัย (สำคัญ)
API key อยู่ใน Cloudflare secret เท่านั้น ห้ามใส่ในโค้ด/ขึ้น GitHub
ถ้าไม่ตั้ง ACCESS_CODE ใครรู้ URL ของ Worker ก็ใช้ได้ (การเช็ค Origin กันได้เฉพาะบราวเซอร์ ไม่กันสคริปต์) ค่า API จะถูกใช้โดยคนอื่น จึงควรตั้งรหัสเสมอ และเปลี่ยนรหัสเมื่อหลุด
ตั้ง Spend limit ใน Anthropic Console เพื่อกันค่าใช้จ่ายเกิน
Worker ล็อกโมเดลและจำกัดจำนวนรูป/ขนาดข้อมูลไว้ฝั่งเซิร์ฟเวอร์ ผู้ใช้เปลี่ยนไม่ได้ ถ้าต้องการจำกัดความถี่ต่อผู้ใช้ ให้ตั้ง Rate limiting rule ใน Cloudflare Dashboard
ข้อมูลยา/ผู้ป่วยที่ส่งจะผ่าน Cloudflare และ Anthropic ตรวจนโยบายข้อมูลขององค์กรก่อนใช้จริง
ตรวจผลลัพธ์กับต้นฉบับทุกครั้ง
