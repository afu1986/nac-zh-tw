# NAC 車機台灣繁體中文

這份 NAC 車機繁體中文語系檔由我親自核對。**所有中文譯文都採用台灣慣用的說法，沒有美式中文，也沒有中國用語。**

例如，車機會提醒你「請打方向燈」、「請補充雨刷水」或「請踩下煞車踏板」。在設定選單裡，也會看到「調整螢幕亮度」和「搜尋藍牙裝置」。

## 下載與適用範圍

**[下載 OVIP_zh-ZH.qm](https://github.com/afu1986/nac-zh-tw/raw/refs/heads/main/OVIP_zh-ZH.qm)**（835 KiB）

請保留原檔名 `OVIP_zh-ZH.qm`，車機會依照這個檔名辨識「繁體中文」。

- **翻譯範圍**僅涵蓋 NAC 車機的原廠介面。TomTom 導航、CarPlay、Android Auto 和儀表板的文字不會變動。
- **有實機安裝紀錄的韌體版本**為 `44.07.33.32`、`44.07.05.22` 和 `44.06.44.22`。其他版本尚無實機安裝紀錄。

下載後可核對檔案的 SHA-256 值。

```text
5a917844bddd977d1b9d9e5afcc239cb655e3e091b6ca0882eb4499e64b71f73
```

## 前導步驟

操作前請先停妥車輛，確認供電穩定。若尚未設定車機的 SSH 連線，請先參考 [ludwig-v/open-my-nac](https://github.com/ludwig-v/open-my-nac) 的說明。確認電腦能透過 SSH 連上車機後，即可進行安裝。

## 安裝與還原

請先閱讀[完整的安裝與還原步驟](./AGENTS.md)。說明中的寫入指令只在電腦上模擬過，請逐步執行並核對結果。

將語系檔放到車機上的下列位置。

```text
/media/datastore/ui/HMILanguages/OVIP_zh-ZH.qm
```

> [!IMPORTANT]
> 如果車機上已有同名檔案，請先備份到電腦並核對 SHA-256。若原本沒有，請記下來，還原時會用到。請勿覆蓋原廠簡體中文檔 `zh-ZH.qm`，也不要更動同一資料夾中的其他檔案。

安裝完成後，重新啟動車機並核對檔案，再到語言設定選擇「繁體中文」。如果畫面一直停在載入中，請再正常重開一次車機。

## 相關專案

| 專案 | 功能 |
| --- | --- |
| [afu1986/NAC-Carplay-AndroidAuto-fullscreen](https://github.com/afu1986/NAC-Carplay-AndroidAuto-fullscreen) | 讓 Apple CarPlay 和 Android Auto 在 NAC Wave 4 WHD 車機上全螢幕顯示 |
| [smeukinou/AugmentedNacWave4](https://github.com/smeukinou/AugmentedNacWave4) | 改善 NAC Wave 4 的停車攝影機畫質、CarPlay 語音音量和收音機介面 |
| [Omelnyk55/nac_unchained](https://github.com/Omelnyk55/nac_unchained) | 提供多種可單獨安裝的功能，例如在儀表板上顯示手機導航地圖 |

## 歡迎追蹤

歡迎加入 Facebook 社團，分享你的用車經驗。

- [打造自己喜愛的法系愛車](https://www.facebook.com/groups/psacockpit/)
- [DS Club Taiwan](https://www.facebook.com/groups/DSclubTW/)
- [Peugeot 508 (R8) Taiwan](https://www.facebook.com/groups/508tw/)
- [法系車技術資源分享站 PSA PEUGEOT CITROEN](https://www.facebook.com/groups/799984850098684/)

也可以在 [Threads](https://www.threads.com/@ds.taiwan) 和 [Instagram](https://www.instagram.com/ds.taiwan/) 追蹤 **@ds.taiwan**。
