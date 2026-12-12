# Module-Kit

TV-fongmi（FongMi TV 衍生版）**Runtime 模組配發點**。

App 內建的模組管理頁會從這裡的下載目錄（catalog）取得各 runtime 模組的
APK 並經 PackageInstaller 安裝。本庫只放**重簽版**模組 APK 與目錄檔，
不放原始碼（原始碼見上游）。

## 目錄（Catalog）

```
https://github.com/wclinRD/Module-Kit/releases/download/module/catalog.json
```

App 端於編譯時燒錄此 URL（Gradle 屬性 `tvRuntimeCatalog` →
manifest meta-data `com.fongmi.runtime.catalog`）。

## 元件

| 模組 | 封裝名 | 版本 | 說明 |
|------|--------|------|------|
| nodejs | com.fongmi.runtime.nodejs | 1.0.8 | Node.js 爬蟲執行環境（libnode.so） |
| python | com.fongmi.runtime.python | 1.1.4 | Python 爬蟲執行環境（Chaquopy） |
| quickjs | com.fongmi.runtime.quickjs | 1.1.4 | QuickJS 輕量爬蟲執行環境 |

## 為何是「重簽版」

App 的 `RuntimeModule.verifyPackage()` 釘選「模組與主 App 同憑證」。
開發版 App 以開發憑證（`tv-dev.jks`，CN=FongMi TV Dev）簽章，
官方原版模組 APK 採 FongMi Official 憑證，安裝時必被判
`Invalid runtime signer` 而拒。因此本庫發布的 APK 為**以開發憑證
重簽**的版本（移除原有 v1/v2/v3 簽章後以 `apksigner` 重新簽署，
payload 與原版位元組相同，SHA-256 見 catalog）。

> 適用對象：以同一組開發憑證（指紋見 NOTICE.md）簽章的 App 版本。
> 換憑證或改用正式版 App 時，請改用官方來源。

## 更新流程

浮動標籤 `module`：更新時刪除舊 release 與標籤後重新發布，
catalog 與資產 URL 保持不變。

```bash
gh release delete module --cleanup-tag -y --repo wclinRD/Module-Kit
gh release create module --repo wclinRD/Module-Kit \
  --title "Runtime Modules" --notes "..." \
  runtime-*.apk catalog.json
```

## 授權

上游專案採 GPL-3.0，詳見 [NOTICE.md](NOTICE.md)。
