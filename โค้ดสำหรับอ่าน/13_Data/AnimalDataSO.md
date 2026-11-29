# AnimalDataSO.cs

**หมวด:** [Data — ข้อมูลตั้งค่า](README.md)  
**ไฟล์จริง:** [`Assets/Scripts/Data/AnimalDataSO.cs`](../../Assets/Scripts/Data/AnimalDataSO.cs)  
**จำนวนบรรทัด:** 12

## หน้าที่
ข้อมูลสัตว์ 1 ตัว: ชื่อคำตอบ ภาพสี และภาพเงา

## โค้ดเต็ม

```csharp
using UnityEngine;

// ข้อมูลสัตว์ 1 ตัวสำหรับฉาก Bonus time 
[CreateAssetMenu(fileName = "Animal", menuName = "Slime Eater/Animal Data")]
public class AnimalDataSO : ScriptableObject
{
    public string englishName;              // คำตอบ
    public Sprite fullColorSprite;          // ภาพสีจริง
    public Sprite silhouetteSprite;         // ภาพเงา
    public int LetterCount => string.IsNullOrEmpty(englishName) ? 0 : englishName.Length;
    public string Answer => englishName.Trim().ToUpperInvariant();
}
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
