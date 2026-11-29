# MissionPanel.cs

**หมวด:** [Menu — เมนูหลัก ร้านค้า ภารกิจ](README.md)  
**ไฟล์จริง:** [`Assets/Scripts/Menu/MissionPanel.cs`](../../Assets/Scripts/Menu/MissionPanel.cs)  
**จำนวนบรรทัด:** 67

## หน้าที่
หน้าภารกิจ: แท็บหลัก/ประจำวัน/ต่อเนื่อง แบ่งหน้า และปุ่มกดรับรางวัลรวม

## ฟังก์ชันในไฟล์

| บรรทัด | ฟังก์ชัน | คำอธิบาย (จากคอมเมนต์ในโค้ด) |
|---|---|---|
| 21 | `Start()` | - |
| 23 | `Open()` | - |
| 32 | `Close()` | - |
| 33 | `Claim()` | - |
| 34 | `ShowTab(int t)` | - |
| 35 | `ShowPage(int p)` | - |
| 37 | `Refresh()` | - |
| 61 | `FirstOpenPage()` | หน้าแรกที่ยังทำไม่ครบ |

## โค้ดเต็ม

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

// หน้าภารกิจ 3 แท็บ: ประจำวัน / หลัก 9 หน้า (หน้าที่ทำครบหายไป) / ต่อเนื่อง
public class MissionPanel : MonoBehaviour
{
    public GameObject panel, pagesRoot;
    public Image[] tabs;                 // ปุ่มแท็บ 3 อัน
    public GameObject[] pageButtons;     // เลขหน้า 1-9
    public GameObject[] rows;            // 3 แถว
    public TMP_Text[] texts;
    public Image[] bars;
    public TMP_Text pageTitle, footer;
    public MenuShop shop;                // อัปเดตเหรียญหลังรับรางวัล
    public GameObject claimButton;       // ปุ่มรับรางวัลภารกิจที่ทำครบ (กดรับเอง)
    public TMP_Text claimText;
    static readonly Color TabOn = new Color(1f, 0.62f, 0.15f), TabOff = new Color(0.2f, 0.55f, 0.6f);
    int tab = 1, page;

    void Start() => panel.SetActive(false);

    public void Open()
    {
        MissionSystem.CheckAll();
        tab = 1;
        page = FirstOpenPage();
        panel.SetActive(true);
        Refresh();
    }

    public void Close() => panel.SetActive(false);
    public void Claim() { int got = MissionSystem.ClaimAll(); if (claimText) claimText.text = "ได้รับ +" + got.ToString("N0"); Refresh(); }
    public void ShowTab(int t) { tab = t; Refresh(); }
    public void ShowPage(int p) { page = p; Refresh(); }

    void Refresh()
    {
        for (int t = 0; t < tabs.Length; t++) tabs[t].color = t == tab ? TabOn : TabOff;
        pagesRoot.SetActive(tab == 1);
        for (int p = 0; p < pageButtons.Length; p++) pageButtons[p].SetActive(!MissionSystem.PageDone(p));
        if (MissionSystem.PageDone(page)) page = FirstOpenPage();
        pageTitle.text = tab == 0 ? "ภารกิจประจำวัน (สุ่มใหม่ทุกวัน)" : tab == 2 ? "ภารกิจต่อเนื่อง (ทำครบแล้วเป้าเพิ่มขึ้น)"
                       : MissionSystem.AllMainDone ? "ทำภารกิจหลักครบทุกหน้าแล้ว!" : "หน้า " + (page + 1) + " / " + MissionSystem.Pages;
        footer.text = MissionSystem.Footer(tab);
        var list = MissionSystem.Rows(tab, page);
        for (int r = 0; r < rows.Length; r++)
        {
            rows[r].SetActive(r < list.Count);
            if (r >= list.Count) continue;
            var m = list[r];
            texts[r].text = m.title + "\n<size=70%>" + (m.done ? "สำเร็จแล้ว" : m.progress.ToString("N0") + " / " + m.target.ToString("N0")) + "   รางวัล " + m.reward.ToString("N0") + " เหรียญ</size>";
            bars[r].fillAmount = m.done ? 1f : (float)m.progress / m.target;
        }
        if (claimButton) claimButton.SetActive(MissionSystem.PendingCount > 0);
        footer.gameObject.SetActive(MissionSystem.PendingCount == 0);          // ปุ่มรับรางวัลอยู่ที่เดียวกับข้อความท้าย
        if (claimText && MissionSystem.PendingCount > 0) claimText.text = "รับรางวัล " + MissionSystem.PendingCount + " รายการ  +" + MissionSystem.PendingTotal.ToString("N0");
        shop.Refresh();
    }

    static int FirstOpenPage() // หน้าแรกที่ยังทำไม่ครบ
    {
        int p = 0;
        while (p < MissionSystem.Pages - 1 && MissionSystem.PageDone(p)) p++;
        return p;
    }
}
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
