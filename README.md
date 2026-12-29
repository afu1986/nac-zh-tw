# NAC 主機台灣繁體中文

**適用品牌**　Peugeot / Citroën / DS / OPEL

限搭載 **NAC 原廠主機** 的車款。安裝前請先確認主機型號與韌體版本。

## 前言

幾年前，為了讓 NAC 主機也能顯示繁體中文，我研究過如何重新封裝韌體，也試了許多其他方法。可惜都沒成功，一度覺得真的沒希望了。

這裡要特別感謝 **Vlud**！有了他的 [open-my-nac](https://github.com/ludwig-v/open-my-nac) 專案，我們才能透過 ESP32 取得 NAC 主機的 root 權限，打開這扇遲遲難以進入的大門！

Vlud 對我們法系車社群的貢獻非常大，請大家一定要跟他說聲謝謝！

這份 NAC 繁體中文語系檔改了好幾版，現在應該可以正式送給台灣的車友們使用囉！

**所有譯文都採用台灣慣用的說法，沒有美式中文，也沒有中國用語。**

**[下載 OVIP_zh-ZH.qm](https://github.com/afu1986/nac-zh-tw/raw/refs/heads/main/OVIP_zh-ZH.qm)**（835 KiB）

[安裝前先看](#安裝前先看) · [安裝與還原](#安裝與還原) · [語系選單全開](#語系選單全開) · [相關專案](#相關專案) · [客製化](#客製化) · [歡迎追蹤](#歡迎追蹤)

## 安裝前先看

翻譯範圍限於 **NAC 原廠主機介面**。TomTom 導航、Apple CarPlay、Android Auto 和儀表板的文字會維持原樣。

目前有實機安裝紀錄的 NAC 韌體版本如下。

`44.07.33.32`　`44.07.05.22`　`44.06.44.22`

其他版本尚無實機安裝紀錄。以上紀錄也未涵蓋四個品牌的所有車款。

### 前導步驟

1. **準備車輛**　請先停妥車輛，並確保操作期間供電穩定。
2. **確認連線**　若尚未設定 SSH，請先參考 [ludwig-v/open-my-nac](https://github.com/ludwig-v/open-my-nac)。確認電腦能透過 SSH 連上主機後，再繼續安裝。
3. **核對檔案**　請保留原檔名 `OVIP_zh-ZH.qm` 並核對 SHA-256。主機會依照這個檔名辨識「繁體中文」。

<details>
<summary>如何確認下載的語系檔完整？</summary>

在語系檔所在的資料夾開啟終端機，依照電腦的作業系統執行下列指令。

| 作業系統 | 核對 SHA-256 的指令 |
| --- | --- |
| macOS | `shasum -a 256 OVIP_zh-ZH.qm` |
| Windows PowerShell | `Get-FileHash .\OVIP_zh-ZH.qm -Algorithm SHA256` |
| Linux | `sha256sum OVIP_zh-ZH.qm` |

請比對以下 SHA-256 值，英文字母不分大小寫。若結果不符，請重新下載，先不要寫入主機。

```text
5a917844bddd977d1b9d9e5afcc239cb655e3e091b6ca0882eb4499e64b71f73
```

</details>

**如果到這裡你看不懂，請善用手邊可利用的 AI 工具，已經有不懂程式的車友自己成功完成了！**

## 安裝與還原

請先閱讀[完整的安裝與還原步驟](./AGENTS.md)。說明中的寫入指令只在電腦上模擬過，請逐步執行並核對結果。

> [!IMPORTANT]
> 請勿覆蓋原廠簡體中文檔 `zh-ZH.qm`，也不要更動同一資料夾中的其他檔案。

### 先備份，再安裝

請先檢查主機上是否已有這個檔案。

```text
/media/datastore/ui/HMILanguages/OVIP_zh-ZH.qm
```

| 安裝前的準備 | 日後的還原方式 |
| --- | --- |
| **已有同名檔案**<br>先備份到電腦，確認備份與原檔的 SHA-256 相同。 | 寫回原本的備份檔。 |
| **沒有同名檔案**<br>記下「原本沒有」，略過備份。 | 只移除這次新增的 `OVIP_zh-ZH.qm`。 |

### 切換成繁體中文

1. 寫入完成後，核對檔案的 SHA-256，並確認分割區已恢復唯讀。
2. 重新啟動主機，再次核對檔案和分割區狀態。
3. 到語言設定選擇 **「繁體中文」**。若畫面停在載入中，請再正常重開一次主機。

**需要還原時**，請先將主機切換到其他語言，再依照上表和[還原步驟](./AGENTS.md#還原)操作，完成後重新啟動主機。

## 語系選單全開

如果你的 NAC 主機語系選單裡沒有「繁體中文」選項，請使用 [Arduino + MCP2515 工具](https://vlud.net/nac-telecodage.html) 開通。已經看得到「繁體中文」的車友可以略過這一節。

請在 Arduino Console 依序輸入以下指令。每行結尾的 `[↵]` 表示按一下 Enter 鍵，不必輸入這個符號。

```text
>764:664[↵]
:D91C:03:03[↵]
2E0119FFFFFFFF[↵]
1103[↵]
```

## 相關專案

**[afu1986/NAC-Carplay-AndroidAuto-fullscreen](https://github.com/afu1986/NAC-Carplay-AndroidAuto-fullscreen)**<br>
讓 Apple CarPlay 和 Android Auto 在 NAC Wave 4 WHD 主機上全螢幕顯示。

**[smeukinou/AugmentedNacWave4](https://github.com/smeukinou/AugmentedNacWave4)**<br>
改善 NAC Wave 4 的停車攝影機畫質、CarPlay 語音音量和收音機介面。

**[Omelnyk55/nac_unchained](https://github.com/Omelnyk55/nac_unchained)**<br>
提供多種可單獨安裝的功能，例如在儀表板上顯示手機導航地圖。

## 客製化

如果你想要俏皮的「晶晶體」，或是[特別的客製化功能](https://www.threads.com/share/EURhwpBzh)，**請自己想辦法找到我！** 😉

## 歡迎追蹤

歡迎加入 Facebook 社團，和車友分享你的用車經驗。

- [打造自己喜愛的法系愛車](https://www.facebook.com/groups/psacockpit/)
- [DS Club Taiwan](https://www.facebook.com/groups/DSclubTW/)
- [Peugeot 508 (R8) Taiwan](https://www.facebook.com/groups/508tw/)
- [法系車技術資源分享站 PSA PEUGEOT CITROEN](https://www.facebook.com/groups/799984850098684/)

也可以在 [Threads](https://www.threads.com/@ds.taiwan) 和 [Instagram](https://www.instagram.com/ds.taiwan/) 追蹤 **@ds.taiwan**。

---

歡迎大家幫幫身邊有需要的人，或是樂捐給自己認同的公益團體。**不要給我錢啦！** 😄
