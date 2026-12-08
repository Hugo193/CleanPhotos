# House Type Selector — สเปกเว็บ (WordPress + Elementor Pro + Crocoblock)

> เอกสารรวมรายละเอียดระบบ "เลือกแบบบ้าน / แปลนบ้าน" บนหน้าโปรเจกต์
> อัปเดต: 2026-12-08

---

## 1. เป้าหมาย

สร้างหน้าโปรเจกต์อสังหาที่ให้ผู้ใช้:

1. **เลือกแบบบ้าน** (ขั้นตอนที่ 1) — จากแบบบ้านที่ผูกกับโปรเจกต์นั้น
2. **เลือกชั้น** (ขั้นตอนที่ 2) — แล้วแสดงแปลนของชั้นนั้น
3. ดู **สเปก** ของแบบบ้านที่เลือก

ทั้งหมดสลับ **ทันทีโดยไม่รีโหลดหน้า**

อ้างอิงดีไซน์: หน้า "HOUSE TYPE / แบบบ้าน" (การ์ดเลือกแบบซ้าย, viewer แปลนตรงกลาง, สเปกล่างซ้าย, แกลเลอรี thumbnail)

---

## 2. ประเภทโปรเจกต์ (polymorphic)

โปรเจกต์แยกเป็น 4 ประเภท แต่ลดรูปเป็น pattern เดียวกันได้:

| ประเภท | "ยูนิต/แบบ" คือ | ชั้น |
|---|---|---|
| บ้าน | แบบบ้าน (Residence I, II, …) | ชั้น 1, 2, … |
| ทาวน์เฮาส์ | แบบบ้าน | ชั้น |
| ออฟฟิศ | อาคาร | ชั้น |
| คอนโด | อาคาร (Building A, B) | ชั้น |

> หลักการกลาง: **โปรเจกต์ → มีหลาย "ยูนิต" → แต่ละยูนิตมีหลาย "ชั้น" + แปลน + สเปก**

---

## 3. สถาปัตยกรรมข้อมูล (เลือกแบบ CPT + Relations)

### 3 ชั้นข้อมูล

1. **Project** (CPT เดิม — meta box โครงการ)
   - ข้อมูลระดับโครงการ: ชื่อ, ที่ตั้ง, โลโก้, แผนที่ ฯลฯ
   - เพิ่มฟิลด์ `project_type` (house / townhouse / office / condo)

2. **แบบบ้าน / Unit** (CPT)
   - สเปก: `price_start`, `land_size`, `usable_area`, `house_dimension`, `bed_bath`, `parking`, `gallery`, `pdf_file`, `tour_360_url`
   - ผูกกับ Project ด้วย **Relation (Project → Unit, One to Many)**

3. **แปลนชั้น / Floors** (CPT แยก) — *ยืนยันจาก QA ว่าเป็น CPT ไม่ใช่ repeater*
   - `floor_name` (ชื่อชั้น), `floor_desc` (คำอธิบาย)
   - `site_plan_img` (แปลนสี), `floor_plan_img` (แปลนขาวดำ)
   - ผูกกับ Unit ด้วย **Relation (Unit → Floor, One to Many)**

### Relations ที่ต้องมี (2 อัน)

```
Project  → แบบบ้าน (Unit)    [One to Many]
แบบบ้าน  → แปลนชั้น (Floor)   [One to Many]
```

> JetEngine → Relations → สร้างให้ครบทั้งสองอัน (เปิด "Register separate meta box")

---

## 4. การดึงข้อมูลให้ตรงขอบเขต (Query Builder)

### 4.1 Units ของโปรเจกต์ปัจจุบัน

- JetEngine → Query Builder → Posts Query
- Post Type = **แบบบ้าน (Unit)**
- แท็บ **"Posts & Terms Relations"**:
  - Relationship = Project → Unit
  - Get = **Children**
  - Object ID = **`%current_id%`** (= โปรเจกต์หน้านั้น)

### 4.2 Floors ของยูนิตปัจจุบัน

- Query Builder → Posts Query
- Post Type = **แปลนชั้น (Floor)**
- แท็บ **"Posts & Terms Relations"**:
  - Relationship = Unit → Floor
  - Get = **Children**
  - Object ID = **`%current_id%`** (= ยูนิตที่กำลังวนอยู่ใน listing)

> ⚠️ แท็บ "Posts & Terms Relations" จะโผล่ต่อเมื่อ **(a) มี Relation สร้างไว้แล้ว** และ **(b) JetEngine เวอร์ชันใหม่พอ** — ถ้าไม่เห็นแท็บ: เช็ก 2 ข้อนี้

---

## 5. โครงสร้างหน้า + CSS Class

```
.ht-app                         ← Container นอกสุด (ครอบทั้ง select และ houses)
├─ .ht-select                   ← Listing Grid: ปุ่มเลือกแบบบ้าน (query 4.1)
│   └─ .ht-select-item          ← root ของ item ปุ่ม (คลิกแล้ว active)
│
└─ .ht-houses                   ← Listing Grid: viewer (query 4.1 เดียวกัน ลำดับเดียวกัน)
     └─ .ht-house               ← root ของ item (1 แบบบ้าน)
          ├─ .ht-floors         ← Listing Grid: ปุ่มชั้น (query 4.2, scope ตาม unit)
          │    └─ .ht-floor-btn ← root ของ item ปุ่มชั้น
          ├─ .ht-spec           ← บล็อกสเปก
          └─ .ht-plans          ← Listing Grid: รูปแปลน (query 4.2)
               └─ .ht-plan      ← root ของ item รูปแปลน 1 ชั้น
```

### จุดสำคัญ

- **`.ht-select` และ `.ht-houses` ใช้ query เดียวกัน** → unit ชุดเดียวกัน ลำดับตรงกัน (JS จับคู่ด้วย index)
- **floors ต้องอยู่ *ข้างใน* `.ht-house`** (ไม่ใช่ listing แยกระดับหน้า) และ scope ตาม unit ปัจจุบัน
- **ปิด "item link" และ "lazy load"** ของทุก Listing Grid
- class ใส่ที่ **Container บนสุด** ของแต่ละ Listing Item (ไม่ใช่ widget ลูก)

### การตั้ง class ใน Elementor

เลือก element → **Advanced → CSS Classes** → พิมพ์ชื่อ class (ไม่มีจุด)
ใช้ Navigator (`Ctrl/Cmd + I`) ช่วยเลือก container บนสุดให้ตรงตัว

---

## 6. CSS (ฉบับใช้งาน)

```css
/* ---- ตัวแปรปรับแต่ง ---- */
:root {
  --ht-accent: #1e3a5f;
  --ht-accent-soft: #eef2f7;
  --ht-border: #e5e7eb;
  --ht-radius: 14px;
}

/* 1) CORE — สลับโชว์ (จำเป็น) */
.ht-house { display: none; }
.ht-house.is-active { display: block; }
.ht-plan { display: none; }
.ht-plan.is-active { display: block; }

/* 2) ACTIVE — ปุ่มเลือกแบบบ้าน (คลิกแล้วไฮไลต์การ์ด, ไม่มีไอคอนติ๊ก) */
.ht-select-item {
  cursor: pointer;
  border: 1px solid var(--ht-border);
  border-radius: var(--ht-radius);
  transition: border-color .15s, box-shadow .15s, background .15s;
}
.ht-select-item:hover { border-color: var(--ht-accent); }
.ht-select-item.is-active {
  border-color: var(--ht-accent);
  background: var(--ht-accent-soft);
  box-shadow: inset 0 0 0 1px var(--ht-accent);
}

/* 3) ACTIVE — ปุ่มชั้น */
.ht-floor-btn {
  cursor: pointer;
  border: 1px solid var(--ht-border);
  border-radius: 12px;
  transition: border-color .15s, background .15s;
}
.ht-floor-btn:hover { border-color: var(--ht-accent); }
.ht-floor-btn.is-active {
  border-color: var(--ht-accent);
  background: var(--ht-accent-soft);
}

/* 4) กันเหนียว — ปิดลิงก์ในตัว Listing Grid ของปุ่มเลือกแบบ */
.ht-select a.jet-listing-dynamic-link__link,
.ht-select .jet-engine-listing-overlay-link { pointer-events: none; }

/* 5) LAYOUT — จัดคอลัมน์ใน Elementor เอง (ไม่ใส่ที่นี่) */
```

---

## 7. JavaScript (ฉบับใช้งาน)

วางที่ HTML widget (รวม `<script>`) หรือ Code Snippets (ตัด `<script>` ออก)

```html
<script>
(function () {
  'use strict';

  function initApp(root) {
    var selBtns = root.querySelectorAll('.ht-select .ht-select-item');
    var houses  = root.querySelectorAll('.ht-houses .ht-house');
    if (!selBtns.length || !houses.length) return;

    function selectFloor(houseEl, i) {
      var btns  = houseEl.querySelectorAll('.ht-floor-btn');
      var plans = houseEl.querySelectorAll('.ht-plan');
      btns.forEach(function (b, n)  { b.classList.toggle('is-active', n === i); });
      plans.forEach(function (p, n) { p.classList.toggle('is-active', n === i); });
      updateBreadcrumb(houseEl);
    }

    function selectHouse(i) {
      selBtns.forEach(function (b, n) { b.classList.toggle('is-active', n === i); });
      houses.forEach(function (h, n)  { h.classList.toggle('is-active', n === i); });
      root.classList.add('step1-done');
      var house = houses[i];
      if (house) selectFloor(house, 0);
      updatePdf(i);
    }

    function updateBreadcrumb(houseEl) {
      var bc = root.querySelector('.ht-breadcrumb');
      if (!bc) return;
      var activeSel   = root.querySelector('.ht-select-item.is-active');
      var activeFloor = houseEl.querySelector('.ht-floor-btn.is-active');
      var houseName = activeSel   ? (activeSel.getAttribute('data-name') || activeSel.textContent.trim()) : '';
      var floorName = activeFloor ? (activeFloor.getAttribute('data-name') || activeFloor.textContent.trim()) : '';
      bc.textContent = [houseName, floorName, 'แปลนบ้าน'].filter(Boolean).join(' › ');
    }

    function updatePdf(i) {
      var pdf = root.querySelector('.ht-pdf');
      if (!pdf) return;
      var house = houses[i];
      var url = house ? house.getAttribute('data-pdf') : '';
      if (url) { pdf.setAttribute('href', url); pdf.style.display = ''; }
      else     { pdf.style.display = 'none'; }
    }

    selBtns.forEach(function (b, i) {
      b.addEventListener('click', function () { selectHouse(i); });
    });

    root.addEventListener('click', function (e) {
      var fb = e.target.closest('.ht-floor-btn');
      if (!fb) return;
      var houseEl = fb.closest('.ht-house');
      if (!houseEl) return;
      var list = Array.prototype.slice.call(houseEl.querySelectorAll('.ht-floor-btn'));
      selectFloor(houseEl, list.indexOf(fb));
    });

    selectHouse(0);
  }

  function initAll() {
    document.querySelectorAll('.ht-app').forEach(initApp);
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initAll);
  } else {
    initAll();
  }
})();
</script>
```

### ส่วนเสริม (ไม่บังคับ)

- **Breadcrumb:** วาง element class `ht-breadcrumb` 1 จุด → JS เติมข้อความให้
- **ปุ่ม PDF:** แนะนำวางปุ่ม **ใน `.ht-house`** แล้วตั้ง Link = Dynamic → Meta Field `pdf_file`
  (ไม่ต้องพึ่ง JS เพราะปุ่มสลับตามการ์ดอยู่แล้ว)

---

## 8. หลักการทำงาน (สรุป)

```
1. เซิร์ฟเวอร์ query units "ของโปรเจกต์นี้" → เรนเดอร์ทุกใบลงหน้า (ซ่อนด้วย CSS)
2. หน้าโหลดเสร็จ → JS โชว์ใบแรก + ชั้นแรก
3. คลิกเลือกแบบบ้าน → JS สลับ .is-active + display (จับคู่ด้วย index)
4. คลิกเลือกชั้น → JS สลับ .ht-plan ภายในการ์ดที่ active
```

ข้อดี: ไม่รีโหลด, ไม่มี AJAX delay, JS สั้น
เหมาะกับโปรเจกต์ละไม่กี่แบบบ้าน (กรณีนี้ 3 แบบ = เหมาะมาก)

---

## 9. ปัญหาที่เจอจาก QA + สิ่งที่ต้องแก้

ตรวจหน้า `qa-lpn-project-a` พบว่า:

- ❌ **ไม่มี `.ht-houses` / `.ht-house` ในหน้าเลย** → JS `return` เพราะ `houses.length = 0`
- ❌ Listing ของ floors ถูกติด class `ht-select` / `ht-select-item` (ผิด) ทำให้ถูกนับเป็นปุ่มเลือกแบบบ้าน (เลยได้ `.ht-select-item` = 9 แทนที่จะเป็น 3)
- ❌ Query ของ floors ไม่ได้ scope → ดึง `[DEMO]` ของโปรเจกต์อื่นมาปน
- ✅ CSS ถูกต้องครบ (ไม่ใช่ต้นเหตุ)

### To-do แก้

- [ ] เอา class `ht-select`/`ht-select-item` ออกจาก Listing ของ floors (widget 1914720 / template 2874)
- [ ] เปลี่ยน class ใน template floors เป็น `ht-floor-btn` / `ht-plan`
- [ ] สร้าง `.ht-houses` ใน container ที่ว่างอยู่ (17ca3ac) + วาง Listing Grid ของ Unit (query เดียวกับ selector) + item class `ht-house`
- [ ] ย้าย Listing floors เข้าไป **ใน** `.ht-house` + ตั้ง query scope ตาม unit (`%current_id%`)
- [ ] ตั้ง Relation: Project→Unit และ Unit→Floor ให้ครบ
- [ ] ยืนยัน `.ht-select-item` = 3 และ `.ht-house` = 3 (เท่ากัน)

---

## 10. เช็กลิสต์ทดสอบ (Console)

```js
document.querySelectorAll('.ht-app').length                          // 1
document.querySelectorAll('.ht-app .ht-select .ht-select-item').length // = จำนวนแบบบ้าน
document.querySelectorAll('.ht-app .ht-houses .ht-house').length       // ต้องเท่ากับบรรทัดบน
```

คลิกแบบบ้านแล้ว:

```js
!!document.querySelector('.ht-select-item.is-active')  // true
!!document.querySelector('.ht-house.is-active')         // true
document.querySelector('.ht-house.is-active').querySelectorAll('.ht-floor-btn').length  // > 0
```

---

## 11. สภาพแวดล้อม

- WordPress (LocalWP) — `lpn-project-2.local`
- Elementor Pro + Crocoblock (JetEngine)
- หน้าทดสอบ: `/project/qa-lpn-project-a/`
- Query ที่ตรวจ: JetEngine Query id=30 (Post Type = แปลนชั้น)
