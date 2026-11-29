# WebExit.jslib

**หมวด:** [WebGL — ปลั๊กอินและหน้าเว็บ](README.md)  
**ไฟล์จริง:** [`Assets/Plugins/WebGL/WebExit.jslib`](../../Assets/Plugins/WebGL/WebExit.jslib)  
**จำนวนบรรทัด:** 6

## หน้าที่
ปลั๊กอินปุ่ม EXIT บนเว็บ เรียก window.slimeExit ในหน้าเว็บ

## ฟังก์ชันในไฟล์

| บรรทัด | ฟังก์ชัน | คำอธิบาย (จากคอมเมนต์ในโค้ด) |
|---|---|---|
| 3 | `SlimeExit()` | - |

## โค้ดเต็ม

```javascript
// ปุ่ม EXIT บนเว็บ: เรียกฟังก์ชันในหน้า index.html (template SlimeFull) ให้ปิดเกมแล้วโชว์หน้าออกจากเกม
mergeInto(LibraryManager.library, {
  SlimeExit: function () {
    if (typeof window.slimeExit === 'function') setTimeout(window.slimeExit, 0); // รอให้ Unity จบเฟรมนี้ก่อนปิด
  }
});
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
