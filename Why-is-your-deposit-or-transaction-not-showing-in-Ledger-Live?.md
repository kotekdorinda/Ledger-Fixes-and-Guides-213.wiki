Are you missing an asset or can’t see a deposit from an exchange to your Ledger account in Ledger Live? This article will help you find your coins. There might be a number of reasons why your transaction doesn’t show in Ledger Live. We’ll go through the most common ones. Please follow each step in order.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



#### **Balance looking off or missing a transaction?**

If your transaction is showing as completed from the sender but doesn’t show in your Ledger wallet, the most common cause is an outdated version of Ledger Live.

![images/8507036470301.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4402560627601A?oid=00D06000001SxsQ)
 

To check your Ledger Live version, go to **Settings** –> **About** the version number will be displayed under **Version**.

![images/8506995450269.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4402560627601B?oid=00D06000001SxsQ)

If your version is **outdated**, please download and update the latest version via [this link](https://support.ledger.com/article/4404389606417-zd).

## Check Ledger Live Status

Ledger Live is powered by nodes run by Ledger. These nodes help Ledger Live read blockchain activity and keep track of transactions. When a node experiences performance issues, it can prevent Ledger Live from “seeing” incoming transactions to your device and record them in the **Last Operations** section in Ledger Live. You can check the performance of these nodes in the [Status page](https://status.ledger.com/). Nodes experiencing issues or outages will show in Orange or Red.

[<img height="932" width="1903" alt="images/4402647276049.gif" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_4402560627601C.gif" />](https://support.ledger.com/hc/article_attachments/4402647276049)

Node issues are typically fixed within a few days but more severe outages can last longer. Once fixed, Ledger live should display the correct amount.

## Clear cache

Transactions to and from your Ledger device are downloaded from blockchain networks and displayed in Ledger Live. This data, also known as *cache*, is stored on your computer and optionally encrypted with your password. Clear cache to delete the downloaded data and force a full resynchronization with the network.

1. Click on **Settings**.
2. Click the **Help** tab.
3. Click the **Clear** button to clear cache.
4. Click **Confirm** after reading the instructions. The application will then reopen to your dashboard.

Once Ledger Live has finished synchronizing, your balance should be correct.

[<img height="550" width="1360" alt="images/4402642096401.gif" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_4402560627601D.png" />](https://support.ledger.com/hc/article_attachments/4402642096401)

## Check if you used the correct network to receive your assets

When receiving assets on your Ledger account from the exchange, you may be given a choice of network for withdrawal. It is crucial to choose the correct network so you can see your assets on the account in Ledger Live. If you’ve chosen the wrong network, it could be the reason why you can’t see your assets in Ledger Live. [Learn more](https://support.ledger.com/article/7782669175581-zd)

<img height="748" width="1259" alt="images/7784160376605.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_4402560627601E.gif" />

*Please note: The above infographic illustrates how the Ethereum network functions when receiving assets. Other blockchain operate differently.*

## Remove and re-add the account

Ledger Live Desktop Ledger Live Mobile

You can remove an account from the secondary account menu or from the account page.   

From the secondary account menu

1. Go to the **Accounts** page.
2. In the **Accounts** page, right-click on the account you want to remove. 
3. Select **Edit account**.
   The **Edit account** window appears. 
4. Click the **Delete** button. <img height="305" width="514" alt="images/14716597915293.gif" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4402560627601F?oid=00D06000001SxsQ" />

From the account page

1. Go to the **Accounts** page.
2. Click on an account to view its details.
3. Click the wrench icon in the top-right corner to open the **Edit account** window.
4. Click the **Delete** button. <img height="305" width="514" alt="images/14716597922973.gif" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4402560627601G?oid=00D06000001SxsQ" />

To **add the account back** in Ledger Live again, please see [this article](https://support.ledger.com/article/4404389482641-zd).

## Look for the missing token using Zerion

If you’re unable to locate a token transaction or deposit from an exchange to your Ledger within your Ledger Live account, **Zerion** may help. Zerion, a comprehensive portfolio manager, can be found in the **Discover** section of Ledger Live. It’s designed to detect and allow you to manage balances of unsupported ERC20 and BEP20 tokens.

To use Zerion, navigate to the **Discover** section in Ledger Live, open the **Zerion** app, and head to the ‘**Tokens**‘ section. Remember to select the **‘All Networks**‘ filter to search for your token on all different blockchains.

![images/14716928274717.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4402560627601I?oid=00D06000001SxsQ)

Should your token appear, it will be marked with the icon of the network on which it was deposited.
 

<img height="1001" width="1920" alt="images/14716928288029.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_4402560627601J.png" />

In case the network is supported by Ledger Live, you can return to the **Accounts** section in Ledger Live and add a corresponding account. If Ledger Live supports the token on that network, it will be displayed within your account. If it doesn’t, you can still manage your assets through Zerion while awaiting official support.

To request the addition of token support, visit our Developer Portal at [https://developers.ledger.com/docs/token/evm-chains-tokens/](https://developers.ledger.com/docs/token/evm-chains-tokens/)

Upon approval of your support request, your token will be included in a subsequent Ledger Live update, so keep your application updated.

## Deactivate discreet mode

Discreet mode enables you to manage your crypto assets in Ledger Live while keeping sensitive account details, such as your account balance or value, confidential. When discreet mode is activated, your total balances and transaction amounts are concealed, replaced with asterisks/stars (**£\*\*\* or $\*\*\***), and shielded from prying eyes.

Should you notice your account balance or value displayed as asterisks in Ledger Live, simply click the eye icon in the top right corner of the Ledger Live app to deactivate discreet mode.

![images/15406634655901.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4402560627601K?oid=00D06000001SxsQ)