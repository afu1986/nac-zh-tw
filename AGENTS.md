# NAC 台灣繁體中文：安裝說明（給 AI Agent）

把 `OVIP_zh-ZH.qm` 放到車機的這個位置：

```
/media/datastore/ui/HMILanguages/OVIP_zh-ZH.qm
```

- 檔名不能改，車機靠檔名辨識「繁體中文」。
- 不要動同資料夾的 `zh-ZH.qm`（原廠簡中）和其他檔案。
- SHA-256：`5a917844bddd977d1b9d9e5afcc239cb655e3e091b6ca0882eb4499e64b71f73`
- 裝過的韌體：44.07.33.32、44.07.05.22、44.06.44.22。其他版本沒有實機紀錄，先告訴使用者。

## 安裝

車輛停妥、供電穩定，並先取得使用者同意。電腦要能 `ssh root@車機IP`，密碼由使用者自己輸入。

**1. 檢查（只讀取）**

```sh
ssh root@車機IP 'grep BUILD_ID /etc/os-release; grep /mnt/mmc_ovip /proc/mounts; readlink -f /media/datastore; df -k /mnt/mmc_ovip; sha256sum /media/datastore/ui/HMILanguages/*zh-ZH.qm'
```

`/mnt/mmc_ovip` 應為 `/dev/mmcblk1p2`、`ext4`、`ro`，`/media/datastore` 應指向 `/mnt/mmc_ovip/media/datastore`，可用空間至少 2 MB。不同就停下來問使用者。

**2. 備份**：若車上已有 `OVIP_zh-ZH.qm`，先存回電腦，並核對雜湊與步驟 1 相同。沒有就跳過，記下「原本沒有」。

```sh
ssh root@車機IP 'cat /media/datastore/ui/HMILanguages/OVIP_zh-ZH.qm' > OVIP_zh-ZH.備份.qm
```

**3. 上傳並寫入**

```sh
ssh root@車機IP 'cat > /tmp/zh-tw.qm' < OVIP_zh-ZH.qm
```

```sh
ssh root@車機IP 'sh -s' <<'NAC'
cd /media/datastore/ui/HMILanguages || exit 1
sha256sum /tmp/zh-tw.qm | grep -q '^5a917844bddd977d1b9d9e5afcc239cb655e3e091b6ca0882eb4499e64b71f73 ' || { echo "上傳的檔案不完整，未寫入"; exit 1; }
mount -o remount,rw /dev/mmcblk1p2 /mnt/mmc_ovip || exit 1
if cp -p en-EN.qm OVIP_zh-ZH.new && cat /tmp/zh-tw.qm > OVIP_zh-ZH.new && cmp /tmp/zh-tw.qm OVIP_zh-ZH.new && mv -f OVIP_zh-ZH.new OVIP_zh-ZH.qm
then echo "寫入完成"; else rm -f OVIP_zh-ZH.new; echo "寫入失敗"; fi
sync
mount -o remount,ro /dev/mmcblk1p2 /mnt/mmc_ovip
sha256sum OVIP_zh-ZH.qm
grep /mnt/mmc_ovip /proc/mounts
NAC
```

要看到「寫入完成」、雜湊相符、分割區為 `ro`。若只有改回 `ro` 時顯示 busy，重開後會恢復。

**4. 重開車機**，重跑步驟 1 核對，再請使用者到語言設定選「繁體中文」。若切換後停在載入畫面，再正常重開一次。

## 還原

先在車機切回其他語言。原本有檔案就把備份寫回（雜湊換成備份的）；原本沒有就把分割區改為可寫，只刪除 `OVIP_zh-ZH.qm`，再改回唯讀。完成後重開。

## 注意

- 上面的寫入指令只在電腦上模擬過，請逐步執行並核對輸出。
- 只翻譯車機原廠介面。TomTom 導航、CarPlay／Android Auto、儀表板的文字不會變。
