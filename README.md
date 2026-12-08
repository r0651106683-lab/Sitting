ได้ครับ ด้านล่างเป็นเว็บต้นแบบชื่อ **sttting** สำหรับกรอกพรอมป์ต์และเลือกความยาววิดีโอ 30-60 วินาที

**ข้อสำคัญ:** โค้ดนี้ทำหน้าฟอร์มและส่งคำขอไปยัง `/api/generate` แต่ยังไม่ได้เชื่อม Google Flow จริง เพราะผลการค้นหาที่มีไม่ได้ระบุ API สำหรับสั่งสร้างวิดีโอโดยตรง จึงไม่ควรสร้าง endpoint ของ Google ขึ้นมาเอง เอกสาร Google ระบุว่าสร้างวิดีโอจากพรอมป์ต์ได้ และการอัปโหลดวิดีโอที่ยาวกว่า 30 วินาทีต้องตัดให้เหลือ 30 วินาทีใน Flow ดังนั้นยังยืนยันไม่ได้ว่ารองรับการสร้างวิดีโอ 30-60 วินาทีในครั้งเดียว

บันทึกโค้ดนี้เป็น `index.html` แล้วเปิดในเบราว์เซอร์ได้ ส่วนการสร้างวิดีโอจริงต้องมี backend ที่เชื่อมกับ API ที่ได้รับอนุญาต และรองรับความยาวดังกล่าว

```html
<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>sttting | AI Video Creator</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #101114;
      --panel: #191b20;
      --line: #30333b;
      --text: #f4f5f7;
      --muted: #a5a9b3;
      --accent: #a78bfa;
      --accent2: #7c3aed;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      background:
        radial-gradient(circle at top left, #28203f 0, transparent 35%),
        var(--bg);
      color: var(--text);
      font: 16px/1.55 system-ui, sans-serif;
    }

    main {
      width: min(900px, calc(100% - 32px));
      margin: 48px auto;
    }

    header { margin-bottom: 28px; }

    .brand {
      color: var(--accent);
      font-size: 14px;
      font-weight: 700;
      letter-spacing: .18em;
      text-transform: uppercase;
    }

    h1 {
      margin: 8px 0;
      font-size: clamp(32px, 6vw, 48px);
    }

    header p, .hint { color: var(--muted); }

    .card {
      padding: 24px;
      border: 1px solid var(--line);
      border-radius: 18px;
      background: color-mix(in srgb, var(--panel) 94%, transparent);
      box-shadow: 0 18px 60px #0005;
    }

    label {
      display: block;
      margin: 18px 0 8px;
      font-weight: 650;
    }

    textarea, input, select {
      width: 100%;
      padding: 13px 14px;
      border: 1px solid var(--line);
      border-radius: 10px;
      outline: none;
      background: #101216;
      color: var(--text);
      font: inherit;
    }

    textarea {
      min-height: 140px;
      resize: vertical;
    }

    textarea:focus, input:focus, select:focus {
      border-color: var(--accent);
    }

    .row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    button {
      width: 100%;
      margin-top: 22px;
      padding: 14px 18px;
      border: 0;
      border-radius: 10px;
      background: linear-gradient(100deg, var(--accent2), var(--accent));
      color: white;
      font: inherit;
      font-weight: 750;
      cursor: pointer;
    }

    button:disabled {
      opacity: .6;
      cursor: wait;
    }

    #status {
      margin-top: 16px;
      color: var(--muted);
      white-space: pre-wrap;
    }

    video {
      display: none;
      width: 100%;
      margin-top: 20px;
      border-radius: 12px;
      background: #000;
    }

    .notice {
      margin-top: 20px;
      padding: 14px;
      border: 1px solid #5b4a23;
      border-radius: 10px;
      background: #2b2415;
      color: #f3dda5;
      font-size: 14px;
    }

    @media (max-width: 620px) {
      main { margin: 28px auto; }
      .card { padding: 18px; }
      .row { grid-template-columns: 1fr; gap: 0; }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <div class="brand">sttting</div>
      <h1>สร้างวิดีโอด้วย AI</h1>
      <p>เขียนแนวคิด เลือกความยาว แล้วส่งคำขอไปยังระบบสร้างวิดีโอของคุณ</p>
    </header>

    <section class="card">
      <form id="videoForm">
        <label for="prompt">พรอมป์ต์วิดีโอ</label>
        <textarea id="prompt" required
          placeholder="ตัวอย่าง: ภาพยนตร์ท่องเที่ยวริมทะเลช่วงพระอาทิตย์ตก กล้องเคลื่อนช้า ๆ โทนอุ่น"></textarea>

        <div class="row">
          <div>
            <label for="duration">ความยาววิดีโอ</label>
            <select id="duration">
              <option value="30">30 วินาที</option>
              <option value="45">45 วินาที</option>
              <option value="60">60 วินาที</option>
            </select>
          </div>
          <div>
            <label for="aspect">สัดส่วนภาพ</label>
            <select id="aspect">
              <option value="16:9">แนวนอน 16:9</option>
              <option value="9:16">แนวตั้ง 9:16</option>
              <option value="1:1">สี่เหลี่ยม 1:1</option>
            </select>
          </div>
        </div>

        <button id="submitButton" type="submit">ส่งคำขอสร้างวิดีโอ</button>
        <div id="status" role="status"></div>
        <video id="resultVideo" controls></video>

        <div class="notice">
          ตัวอย่างนี้ยังไม่มีการเชื่อมต่อ Google Flow โดยตรง ต้องตั้งค่า backend
          ที่รองรับ API อย่างถูกต้องก่อน ระบบจะส่งพรอมป์ต์ ความยาว และสัดส่วนภาพไปที่
          <code>/api/generate</code>
        </div>
      </form>
    </section>
  </main>

  <script>
    const form = document.getElementById("videoForm");
    const button = document.getElementById("submitButton");
    const statusBox = document.getElementById("status");
    const video = document.getElementById("resultVideo");

    form.addEventListener("submit", async (event) => {
      event.preventDefault();

      const requestData = {
        prompt: document.getElementById("prompt").value.trim(),
        durationSeconds: Number(document.getElementById("duration").value),
        aspectRatio: document.getElementById("aspect").value
      };

      if (!requestData.prompt) {
        statusBox.textContent = "กรุณากรอกพรอมป์ต์ก่อน";
        return;
      }

      button.disabled = true;
      statusBox.textContent = "กำลังส่งคำขอ...";
      video.style.display = "none";

      try {
        const response = await fetch("/api/generate", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(requestData)
        });

        const result = await response.json();

        if (!response.ok) {
          throw new Error(result.error || "ระบบสร้างวิดีโอยังไม่พร้อมใช้งาน");
        }

        if (result.videoUrl) {
          video.src = result.videoUrl;
          video.style.display = "block";
          statusBox.textContent = "สร้างวิดีโอสำเร็จ";
        } else {
          statusBox.textContent =
            result.message || "รับคำขอแล้ว แต่ยังไม่มีลิงก์วิดีโอกลับมา";
        }
      } catch (error) {
        statusBox.textContent =
          "เชื่อมต่อ backend ไม่สำเร็จ: " + error.message +
          "\nต้องสร้าง endpoint /api/generate เพื่อเชื่อมกับบริการสร้างวิดีโอ";
      } finally {
        button.disabled = false;
      }
    });
  </script>
</body>
</html>
```

เอกสารอ้างอิง: [สร้างวิดีโอใน Google Flow](https://support.google.com/flow/answer/16353334) และ [ตัดต่อวิดีโอและสร้างฉากใน Google Flow](https://support.google.com/flow/answer/16935718?hl=th)
