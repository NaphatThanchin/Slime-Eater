# MenuManager.cs

**หมวด:** [Menu — เมนูหลัก ร้านค้า ภารกิจ](README.md)  
**ไฟล์จริง:** [`Assets/Scripts/Menu/MenuManager.cs`](../../Assets/Scripts/Menu/MenuManager.cs)  
**จำนวนบรรทัด:** 78

## หน้าที่
เมนูหลัก: ปุ่ม PLAY (เปิดหน้าตั้งชื่อ) SETTINGS (เสียง บันทึก สอนเล่นใหม่ รีเซ็ต) และ EXIT (บนเว็บเรียกปลั๊กอิน WebExit)

## ฟังก์ชันในไฟล์

| บรรทัด | ฟังก์ชัน | คำอธิบาย (จากคอมเมนต์ในโค้ด) |
|---|---|---|
| 21 | `Start()` | - |
| 30 | `StartGame()` | - |
| 38 | `ConfirmName()` | บันทึกชื่อแล้วเข้าเกม |
| 48 | `OnEnable()` | คอม: กด Enter = เข้าเกม |
| 49 | `OnDisable()` | - |
| 50 | `OnNameSubmit(string _)` | - |
| 52 | `CloseName()` | - |
| 55 | `OpenSetting()` | - |
| 56 | `CloseSetting()` | ปิดแล้วบันทึกเสียงด้วย |
| 57 | `SaveGame()` | ปุ่มบันทึกเกม |
| 58 | `ShowSaveTime()` | - |
| 59 | `ReplayTutorial()` | - |
| 62 | `AskReset()` | - |
| 63 | `CancelReset()` | - |
| 64 | `ConfirmReset()` | โหลดเมนูใหม่ให้ตัวเลขเป็นค่าเริ่มต้น |
| 67 | `ExitGame()` | - |

## โค้ดเต็ม

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.SceneManagement;

// หน้าเมนูหลัก: PLAY (ตั้งชื่อก่อนเล่น) / SETTINGS (เสียง + บันทึกเกม) / EXIT
public class MenuManager : MonoBehaviour
{
    public string runnerScene = "RunnerScene";
    public GameObject settingPanel;
    public TMP_Text saveStatus;      // เวลาบันทึกล่าสุด
    public GameObject namePanel;     // หน้าตั้งชื่อ
    public TMP_InputField nameInput;
    public TMP_Text nameWarning;
    public GameObject resetPanel;    // ยืนยันลบข้อมูล

    public GameObject exitButton;    // ออกเกม (บนเว็บ = ปิดเกมแล้วขึ้นหน้าขอบคุณ)
#if UNITY_WEBGL && !UNITY_EDITOR
    [System.Runtime.InteropServices.DllImport("__Internal")] static extern void SlimeExit(); // Plugins/WebGL/WebExit.jslib
#endif

    void Start()
    {
        Time.timeScale = 1f;
        settingPanel.SetActive(false);
        namePanel.SetActive(false);
        resetPanel.SetActive(false);
    }

    // ปุ่ม PLAY -> เปิดหน้าตั้งชื่อ (ใส่ชื่อเดิมไว้ให้)
    public void StartGame()
    {
        nameInput.text = SaveData.PlayerName;
        nameWarning.text = "";
        namePanel.SetActive(true);
        if (!PhoneKeyboard.Phone) { nameInput.Select(); nameInput.ActivateInputField(); nameInput.caretPosition = nameInput.text.Length; } // คอม: พิมพ์ได้ทันที Enter = เริ่ม
    }

    public void ConfirmName() // บันทึกชื่อแล้วเข้าเกม
    {
        string n = nameInput.text.Trim();
        if (n.Length == 0) { nameWarning.text = "กรุณาใส่ชื่อก่อนเริ่มเกม"; return; }
        SaveData.PlayerName = n;
        namePanel.SetActive(false);                       // ปิดกล่องพิมพ์ + แป้นพิมพ์มือถือทันที
        GameSession.Reset();
        SceneManager.LoadScene(runnerScene);
    }

    void OnEnable() { if (nameInput) nameInput.onSubmit.AddListener(OnNameSubmit); }   // คอม: กด Enter = เข้าเกม
    void OnDisable() { if (nameInput) nameInput.onSubmit.RemoveListener(OnNameSubmit); }
    void OnNameSubmit(string _) { if (namePanel.activeInHierarchy) ConfirmName(); }

    public void CloseName() => namePanel.SetActive(false);

    // ปุ่ม SETTINGS
    public void OpenSetting() { settingPanel.SetActive(true); ShowSaveTime(); }
    public void CloseSetting() { SaveData.Save(); settingPanel.SetActive(false); } // ปิดแล้วบันทึกเสียงด้วย
    public void SaveGame() { SaveData.Save(); ShowSaveTime(); }                  // ปุ่มบันทึกเกม
    void ShowSaveTime() => saveStatus.text = SaveData.D.savedAt == "" ? "ยังไม่เคยบันทึก" : "บันทึกล่าสุด " + SaveData.D.savedAt;
    public void ReplayTutorial() { SaveData.D.tutorialDone = false; SaveData.Save(); saveStatus.text = "รอบหน้าจะสอนเล่นอีกครั้ง"; }

    // รีเซ็ตข้อมูล (ถามยืนยันก่อน)
    public void AskReset() => resetPanel.SetActive(true);
    public void CancelReset() => resetPanel.SetActive(false);
    public void ConfirmReset() { SaveData.ResetAll(); SceneManager.LoadScene(SceneManager.GetActiveScene().name); } // โหลดเมนูใหม่ให้ตัวเลขเป็นค่าเริ่มต้น

    // ปุ่ม EXIT
    public void ExitGame()
    {
        SaveData.Save();
#if UNITY_WEBGL && !UNITY_EDITOR
        SlimeExit();                 // เว็บ: ออกจากเต็มจอ หยุดเกม/เสียง แล้วโชว์หน้า "ออกจากเกมแล้ว"
#endif
        Application.Quit();
#if UNITY_EDITOR
        UnityEditor.EditorApplication.isPlaying = false;
#endif
    }
}
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
