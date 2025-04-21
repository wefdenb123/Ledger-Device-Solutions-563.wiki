This tutorial describes how to connect your Ledger device to Metamask on a desktop or laptop computer.

[How to set up Metamask  with Ledger Wallet](https://youtu.be/0uXbMWnweC0)

#### **MetaMask USB connectivity issues**

* We’re aware of ongoing problems connecting Ledger devices to MetaMask on Firefox on desktop.
  * **Firefox** users: **Firefox 114 broke U2F compatibility** –  disrupting the ability to connect Ledger or any other hardware wallets to MetaMask. Please use **other browsers** which support U2F or WebHID connection method type (eg. Chrome, Brave).
  * Track the incident status and any identified workarounds here:
    [April 2023 MetaMask USB connectivity issues](https://support.ledger.com/article/10525823141917-zd)
* You can follow us on X at [@Ledger\_Support](https://twitter.com/Ledger_Support) for updates.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)


## Before you start

* Update Ledger Live to the latest version.
* Connect your Ledger device to Ledger Live and check that it has the latest OS (firmware) version. 
* Make sure the latest version of the **Ethereum (ETH)** app is installed on your Ledger device.

After completing these steps, **close Ledger Live** as it may cause conflicts with MetaMask.

## Connect your Ledger Ethereum (ETH) account to MetaMask

#### **Can you secure an existing Metamask account with a Ledger device?**

You cannot secure an existing MetaMask account with your Ledger device. If you wish to secure funds currently in a MetaMask account, you must create a new Ledger account through Ledger Live or connect an existing Ledger account to MetaMask. Then, you can transfer funds from the MetaMask account to the Ledger account via a regular transaction on the blockchain.

1. Go to [https://metamask.io/download/](https://metamask.io/download/) and click **Install MetaMask** for your browser.

   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404366864657A?oid=00D06000001SxsQ)
2. **Add** the MetaMask extension to your browser

   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404366864657B?oid=00D06000001SxsQ)
3. **Pin** the extension to your browser and select **Create a new wallet**.

   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404366864657C?oid=00D06000001SxsQ)

   **Important note**We wanted to bring to your attention an important reminder regarding the use of MetaMask with your Ledger device.
   * Please do **not** import your **Ledger** 24-word recovery phrase into MetaMask through the “**Import an existing wallet**” option. This would turn your Ledger device into a [hot wallet](https://www.ledger.com/academy/glossary/hot-wallet#:~\:text=What%20is%20a%20Hot%20Wallet,digital%20assets%20stored%20on%20it.) and compromise the security of your assets.
   * Additionally, do **not** import a secret recovery phrase provided by MetaMask into your Ledger device. MetaMask phrases are generated online and are not secure for cold storage purposes.
4. Agree to the **terms** then choose a password and select **Create a new wallet**.
5. Since we’re using a Ledger wallet, we won’t need to secure our MetaMask wallet, select **Remind me later** then **Skip**.

   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404366864657E?oid=00D06000001SxsQ)
    
6. Select **Got it!**
7. Let’s now connect your Ledger. Plug your device into your computer and **open the Ethereum (ETH) app** on your Ledger device by navigating to the **Ethereum** icon and pressing both buttons simultaneously.
   Your Ledger device should display: **Application is ready**.

   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404366864657G?oid=00D06000001SxsQ)
    
8. Open the account settings and select **Hardware wallet**.

   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404366864657H?oid=00D06000001SxsQ)
    
9. Select **Ledger,** and click **Continue.**
   After a brief moment, a list of accounts appears. These are your Ledger accounts.
10. **Select an account** by ticking the box then click **Unlock.**


    **Which account should I unlock?**
    * The first Ethereum (ETH) account you created in Ledger Live (Ethereum 1) will show at the top of the list (index 1).
    * You can create multiple Ethereum accounts at the same time by ticking multiple boxes and selecting **Unlock**. This is useful if you wish to segregate your Ethereum assets. [Learn more](https://www.ledger.com/academy/segregate-crypto-assets).

      ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404366864657K?oid=00D06000001SxsQ)
11.

All done! Your Ledger Ethereum account and ETH balance appear in MetaMask. All Ledger accounts connected to MetaMask will be displayed with a “LEDGER” tag. 

<img height="929" width="1679" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_4404366864657L.jpg" />

#### **I am confused, is my Ledger account now “in MetaMask”?**

**No**, even though your Ledger Ethereum account is visible in MetaMask, the private keys (recovery phrase) responsible for managing that account are still safeguarded by your Ledger device. MetaMask does not have any access to your private keys. Your Ledger device utilizes MetaMask purely as a **visual interface**, similar to Ledger Live.