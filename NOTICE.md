# NOTICE

## 授權

本庫發布的 runtime 模組 APK 為 [FongMi TV](https://github.com/FongMi/tv)
官方模組（[FongMi/Release · tag `module`](https://github.com/FongMi/Release/releases/tag/module)）
之**修改版本**（僅移除並重建 APK 簽章，內含之程式碼與資源之位元組
與原版相同）。

- 上游授權：GNU GPL-3.0（Copyright (c) FongMi 及貢獻者）
- 完整授權全文：https://www.gnu.org/licenses/gpl-3.0.html
- 原始碼對應：上游原始碼庫之對應版本（見上方連結）；本庫所加重簽
  步驟之工具腳本為通用工具（`zip`、`zipalign`、`apksigner`），無額
  外程式碼需要附帶

依 GPL-3.0 第 5 節，以修改版本形式散布時附本聲明與授權全文連結。

## 簽章憑證

| 用途 | 憑證 | SHA-256 指紋 |
|------|------|--------------|
| 重簽憑證（本庫 APK） | CN=FongMi TV Dev（tv-dev.jks） | `5e2b45f2b6e92512a501c106841b9632321aba16f9a29e70e5783ca1de9711f6` |
| 上游正式憑證 | CN=FongMi Official | 不适用於本庫發布物 |

安裝前請確認 App 主程式簽章指紋與上表「重簽憑證」一致，否則 App
的簽章釘選驗證（`verifyPackage`）會拒絕安裝。

## 免責

本庫為個人自用之分攤散布點，僅供持有合法授權之上游軟體使用者安裝。