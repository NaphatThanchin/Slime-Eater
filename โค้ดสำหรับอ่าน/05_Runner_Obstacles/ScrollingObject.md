# ScrollingObject.cs

**หมวด:** [Runner/Obstacles — อุปสรรค](README.md)  
**ไฟล์จริง:** [`Assets/Scripts/Runner/Obstacles/ScrollingObject.cs`](../../Assets/Scripts/Runner/Obstacles/ScrollingObject.cs)  
**จำนวนบรรทัด:** 15

## หน้าที่
คลาสแม่ของทุกอย่างที่เลื่อนเข้าหาผู้เล่น (อุปสรรค ไอเทม) ลบตัวเองเมื่อผ่านกล้อง

## ฟังก์ชันในไฟล์

| บรรทัด | ฟังก์ชัน | คำอธิบาย (จากคอมเมนต์ในโค้ด) |
|---|---|---|
| 8 | `Update()` | - |
| 14 | `Despawn()` | - |

## โค้ดเต็ม

```csharp
using UnityEngine;

// คลาสแม่ของของในด่าน: เลื่อนเข้าหาผู้เล่นตามความเร็วโลกผ่านกล้องแล้วจะลบทิ้ง
public class ScrollingObject : MonoBehaviour
{
    public float despawnZ = -12f;

    protected virtual void Update()
    {
        transform.position += Vector3.back * WorldScroller.FrameDelta;
        if (transform.position.z < despawnZ) Despawn();
    }

    protected virtual void Despawn() => Destroy(gameObject);
}
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
