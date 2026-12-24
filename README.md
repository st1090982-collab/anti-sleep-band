# 防睡眠 Anti-Sleep

![專注時，別再睡著了](images/anti-sleep-promo-1.png)

**專注時，別再睡著了。** 靜止太久就震動叫醒你的小米手環小程式（Vela Quick App）。開啟後若手腕靜止超過設定時間，手環會震 2 秒、停 1 秒重複震動，直到你完成喚醒驗證才停止。

![靜止就震](images/anti-sleep-promo-2.png)
![依序點 1-2-3-4](images/anti-sleep-promo-3.png)
![照你的節奏設定](images/anti-sleep-promo-4.png)

## 功能

- 靜止偵測：加速度感測器判斷手腕靜止，時間可選 15 秒／30 秒／1 分鐘／2 分鐘
- 叫醒震動：震 2 秒、停 1 秒，無限重複，不會自己停
- 喚醒驗證：依序按隨機位置的大點點 1→2→3→4，按錯顯示「按錯了」1 秒後重新生成；可在設定關閉，改按「我醒了」直接停止
- 滑動關閉：由右向左滑到中間，避免誤觸
- 語言：繁體中文／简体中文／English，設定會記住
- 開發者模式：可看診斷資訊（move 值等）
- 完全離線，不用手機、不用網路

## 安裝

1. 到 Releases 下載最新 `.rpk`（目前 v1.7.3）
2. 用 AstroBox 或米壇（MiTan）把 `.rpk` 安裝到手環
3. 同 package 新版可直接覆蓋安裝，不用先解除安裝

## 支援機型（誠實分級）

| 機型 | 狀態 |
|---|---|
| 小米手環 10（212×520） | ✅ 實機測試（M2459B1，韌體 3.2.8） |
| 手環 10 NFC／11／11 NFC（212×520） | 🟡 模擬器測試通過，未實機驗證；NFC 只是多一顆晶片，預期可用 |
| 手環 9／9 NFC（192×490） | 🟡 模擬器測試通過，未實機驗證 |
| 手環 9 Pro／10 Pro（336×480） | 🟡 模擬器測試通過（v1.7.2 起版面適配），未實機驗證 |

中國版韌體 3.1.33 預期可用（基本 API），未實測。

## 重要限制

- **只能前台亮屏監測**：離開 App 或熄屏後監測會停止。小米手環 10 韌體未開放微服務／背景運行給第三方小程式（實測 serviceclient／audio／request 皆為 null）。
- 用加速度感測器判斷靜止，不是讀取手環內建睡眠狀態；安靜看書、看影片可能誤判，車上震動可能影響判斷。
- 監測時螢幕常亮，比較耗電。
- 開車時請勿操作手環；本 App 不能取代休息，累了請停車休息。

## 自己建置

需要 Node.js 18+。

```bash
cd quickapp
npm install
npm run build    # debug RPK
npm run release  # release RPK（需自備簽名鑰匙，見下）
```

簽名：官方流程自己產金鑰，放在 `quickapp/sign/private.pem` 與 `quickapp/sign/certificate.pem`：

```bash
mkdir -p quickapp/sign
openssl req -newkey rsa:2048 -nodes -keyout quickapp/sign/private.pem -x509 -days 3650 -out quickapp/sign/certificate.pem
```

⚠️ 私鑰不要 commit、不要上傳（`.gitignore` 已排除）。換憑證後手環上舊版可能需要先解除安裝。

## 授權

MIT License，見 [LICENSE](LICENSE)。

---

## English

**Don't fall asleep while you focus.** A Xiaomi Smart Band quick app (Vela) that vibrates to wake you when your wrist stays still too long. Vibration repeats (2s on, 1s off) until you pass the Wake Check: tap large dots 1→2→3→4 in order at random positions. Wrong tap regenerates. Wake Check can be turned off in Settings.

- Still time: 15s / 30s / 1 min / 2 min
- Slide-to-close (right to left, to the middle)
- Languages: Traditional Chinese / Simplified Chinese / English
- Fully offline

### Install

Download the `.rpk` from Releases and install via AstroBox or MiTan. New versions install over old ones (same package).

### Devices (honest status)

- Band 10 (212×520): tested on real device (M2459B1, fw 3.2.8)
- Band 10 NFC / 11 / 11 NFC, Band 9 / 9 NFC, Band 9 Pro / 10 Pro: emulator-tested only (Pro layout adapted in v1.7.2), not verified on real devices

### Limitations

- **Foreground only**: monitoring stops when you leave the app or the screen turns off; Band 10 firmware does not expose background services to third-party quick apps.
- Stillness is detected with the accelerometer, not the band's built-in sleep state; quiet reading may false-trigger.
- Screen stays on while monitoring. Do not operate the band while driving; rest when tired.

### Build

Node.js 18+, `cd quickapp && npm install && npm run release`. Generate your own RSA-2048 signing key into `quickapp/sign/` (see Chinese section); never commit the private key.

### License

MIT License, see [LICENSE](LICENSE).
