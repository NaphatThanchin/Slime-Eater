# Obstacle.cs

**หมวด:** [Runner/Obstacles — อุปสรรค](README.md)  
**ไฟล์จริง:** [`Assets/Scripts/Runner/Obstacles/Obstacle.cs`](../../Assets/Scripts/Runner/Obstacles/Obstacle.cs)  
**จำนวนบรรทัด:** 8

## หน้าที่
อุปสรรคพื้นฐาน กำหนดชนิด Low / High / Block / Falling / Platform

## โค้ดเต็ม

```csharp
using UnityEngine;

// สิ่งกีดขวาง: Low = หิน (กระโดด), High = ท่อนไม้สูง (สไลด์), Block = หินใหญ่ (หลบเลน), Falling = ต้นไม้ล้ม, Platform = ขอนยาวขึ้นได้
public class Obstacle : ScrollingObject
{
    public enum Kind { Low, High, Block, Falling, Platform }
    public Kind kind = Kind.Low;
}
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
