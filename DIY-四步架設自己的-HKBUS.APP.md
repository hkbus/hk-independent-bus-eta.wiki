## 1. Register Github Account

第一步需要到 [Github](https://github.com/signup) 申請自己的 Github account。

填寫基本資料後基本上就可以了。
![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/5b4ce51a-c88e-484a-ac6e-b07dadfcfee1)

## 2. Fork project

登入你的 Github account 後，到 hkbus.app 的 [Github repository](https://github.com/hkbus/hk-independent-bus-eta) 按 Fork。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/c2def6c1-db76-4590-940a-7f5a80a29e23)

隨後把 Repository name 改為，_**<GITHUB_USER_NAME>**.github.io_，譬如我的 Github account name 為 chunlaw，則把 repository name 改為 **chunlaw.github.io**，見下圖。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/2c392f64-c5f4-4c3d-aaf1-5ec1de564e6d)

然後便可按 **Create fork**，完成後已代表你把 hkbus.app 的代碼備份到了自己的戶口了。

## 3. Build & Deploy the app

在代碼倉庫的頁面上方打橫的選項中，按 Actions （見下圖）。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/72d28413-5732-4af2-abe6-ae09ee7eb159)

跳到頁面確定讓 Github Actions 可以運行代碼倉庫裡的 Workflows，選 "I understand my workflows, go ahead and enable them"

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/9008d4a1-180d-40d9-83e7-2499dfbe54aa)

在新頁面中，選擇左方的 **Build & Deploy**，然後在右邊選擇 **Enable workflow**。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/eb836fa4-aad3-4fa2-90d9-73e481cbc3eb)

最後點選 **Run workflow** 開啟選單，再按 **Run workflow**。

重新整理後會看到 Github Actions 在運行整個 Build & Deploy 的流程。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/f87ac8a8-cc9d-4f99-8c52-3c5dc8fc82a5)

## 4. Launch

等待上述的流程完成。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/dfcd6cc1-7427-480f-96c2-008bc6865338)

再到 Settings -> Pages，在 Branch 的選項中揀選 **gh-pages**，然後按 Save。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/3c0cf076-c57b-4648-a991-edc8a66c7b42)

稍候片刻⋯⋯

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/32693967-c32c-4a62-b3ad-3f8ad5c24165)

你的 hkbus.app 便會出現在 _**https://<GITHUB_USER_NAME>**.github.io_ （例子為：[https://chunlaw.github.io/](https://chunlaw.github.io/)）上。

![image](https://github.com/hkbus/hk-independent-bus-eta/assets/4438690/db8f6c24-8887-4632-8b41-a5ecd46dbfdb)


