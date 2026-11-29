# RunnerCamera.cs

**หมวด:** [Runner/Player — ผู้เล่นในฉากวิ่ง](README.md)  
**ไฟล์จริง:** [`Assets/Scripts/Runner/Player/RunnerCamera.cs`](../../Assets/Scripts/Runner/Player/RunnerCamera.cs)  
**จำนวนบรรทัด:** 36

## หน้าที่
กล้องตามหลังสไลม์ เอียงตอนเปลี่ยนเลน สั่นและหยุดภาพแวบหนึ่งตอนชน

## ฟังก์ชันในไฟล์

| บรรทัด | ฟังก์ชัน | คำอธิบาย (จากคอมเมนต์ในโค้ด) |
|---|---|---|
| 15 | `Shake(float power)` | - |
| 16 | `Tilt(int dir)` | เปลี่ยนเลน = กล้องเอียงนิดๆ |
| 17 | `HitStop()` | ชน = ภาพกระตุกซูมเข้าแวบหนึ่ง |
| 19 | `Awake()` | - |
| 21 | `LateUpdate()` | - |

## โค้ดเต็ม

```csharp
using UnityEngine;

// กล้องหลังสไลม์ มองไปข้างหน้า + สั่นตอนชน (มือถือแนวตั้งถอยกล้องให้เห็นทางเท่าคอม)
public class RunnerCamera : MonoBehaviour
{
    public Transform target;
    public Vector3 offset = new Vector3(0f, 3.2f, -6.2f);
    public Vector3 portraitOffset = new Vector3(0f, 3.4f, -6.2f);  // แนวตั้ง: มุมกว้างขึ้น (FOV 75) เห็นครบ 3 เลน
    public float lookAhead = 8f;          // มองไปข้างหน้ากี่เมตร
    [Range(0f, 1f)] public float followX = 0.7f;
    public float smooth = 8f;
    static float shakeTime, shakePower, tilt, punch;
    Camera cam;

    public static void Shake(float power) { shakeTime = 0.25f; shakePower = power; }
    public static void Tilt(int dir) => tilt = -dir * 4f;          // เปลี่ยนเลน = กล้องเอียงนิดๆ
    public static void HitStop() => punch = 1f;                     // ชน = ภาพกระตุกซูมเข้าแวบหนึ่ง

    void Awake() => cam = GetComponent<Camera>();

    void LateUpdate()
    {
        if (!target) return;
        bool portrait = cam.aspect < 1f;
        punch = Mathf.MoveTowards(punch, 0f, Time.deltaTime * 6f);
        tilt = Mathf.Lerp(tilt, 0f, Time.deltaTime * 6f);
        cam.fieldOfView = (portrait ? 75f : 60f) - punch * 5f;
        float x = target.position.x * (portrait ? 0.35f : followX);               // จอแคบ: ตามเลนน้อยลง ให้เห็นทุกเลนตลอด
        var off = portrait ? portraitOffset : offset;
        Vector3 pos = Vector3.Lerp(transform.position, new Vector3(x + off.x, off.y + target.position.y * 0.3f, off.z), 1f - Mathf.Exp(-smooth * Time.deltaTime));
        if (shakeTime > 0f) { shakeTime -= Time.deltaTime; pos += Random.insideUnitSphere * shakePower; }
        transform.position = pos;
        transform.LookAt(new Vector3(x, portrait ? 2.2f : 1f, portrait ? lookAhead + 14f : lookAhead)); // แนวตั้งเงยมองไกล: สไลม์อยู่ล่างจอ HUD อยู่บนท้องฟ้า
        transform.Rotate(0f, 0f, tilt, Space.Self);
    }
}
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
