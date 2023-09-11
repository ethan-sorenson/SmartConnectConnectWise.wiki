Getting Started with the templates will require some prerequisite setup.

## Table of Contents

1. [ConnectWise Setup](#ConnectWise-Setup)
2. [Business Central Setup](#Business-Central-Setup)
3. [SmartConnect Setup](#SmartConnect-Setup)
4. [Template Integrations](Template-Integrations)
  
## ConnectWise Setup
Here are the steps to configure ConnectWise for the SmartConnect integrations.
### Configuration of the Accounting Package
In order for the integration to work correctly, we will need to make sure your Accounting Package is configured correctly. The accounting package is an important part of your setup. These settings will determine how ConnectWise PSA exports your transactions to Business Central.

1.  Set the **Accounting Package Setup** dropdown to **Other**.
2.  Set **Include Sales Tax** as **Checked**.
3.  Set **Transfer Expenses as a Bill** as  **Unchecked**.
4.  Set **Inventory SOH Option** as **Checked**.
5.  Set **Include COGS Entries** as **Checked**.
6.  In the COGS Segments section, choose the maximum number of segments a COGS account in your company will have. Ensure that each segment to be a part of your GL Account structure has a type of **Account**.

![image](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/2043342015131/original/p_IKdFJtEzGG_nHbdXv2PVJjmPGvhtgGPA.png?1653415435)
### Create your API Member
The following steps will walk you through how to create your API Member to connect with Mobius.
1. Log into ConnectWise PSA and navigate to: **System** > **Members** > **API Members** tab.
2. Then click the **(+)** to create a new API member. You will want the Member ID and Name to be easily identified for your connection to SmartConnect.
3. The **Role ID** can be *Admin* or custom defined role setup according to [this article](./ConnectWise%20Security).
 ![Imgur](https://i.imgur.com/S7N8HLJ.png)
4. Click **Save**.
5. After saving, click **API Keys**.
![Imgur](https://i.imgur.com/LwgQs3D.png)
6. Then click the **(+)** to create a new API Key.
7. Provide a **Description** for the API Key.
8. Click **Save**.
9. After Saving, copy the **Public Key** and **Private Key**. You will need these later for the setup in SmartConnect.
*Note: your key values will be different than the below screenshot.*
![Imgur](https://i.imgur.com/BDnffzJ.png)
## Business Central Setup
There are some customization requirements in Business Central. These customizations can be configured using these two extensions.
1. SmartConnect Change Tracking Extension can be installed from [App Source](https://appsource.microsoft.com/en-us/product/dynamics-365-business-central/PUBID.eone_solutions%7CAID.smartconnect_ct%7CPAPPID.5a676050-63c8-4492-838d-53fed19d3653?tab=Overview). Configuration and troubleshooting steps can be found in [this article](https://www.eonesolutions.com/help-article/configure-a-business-central-change-data-source/).
2. The SmartConnect for ConnectWise customizations Extension full install instructions can be found [here](https://github.com/ethan-sorenson/SmartConnectConnectWise/tree/main/Business%20Central%20Extension).

## SmartConnect Setup
Before the integration templates can be installed to Business Central, you will need to setup the ConnectWise and Business Central Connectors.
# 1. Import the ConnectWise REST Connector Definition
   1. Download the [ConnectWise 1.0.0.1.json](https://github.com/ethan-sorenson/SmartConnectConnectWise/tree/main/REST%20Connector) file.
   2. Import this into **SmartConnect** > **Maintenance** > **REST Services**.

![Imgur](https://i.imgur.com/Xt1vUXI.png)
   1. Click **Import Rest Service**.
   2. Upload the **ConnectWise 1.0.0.1.json** file.
# 2. Add a ConnectWise Connector
   1. In SmartConnect navigate to **Connections**.
   2. Click **+Create Connection**.
   3. Select **ConnectWise 1.0.0.1** as the connector.
   4. Follow the instructions on the connector to add new connector details.

![image](https://i.imgur.com/RPkJgzw.jpg)
# 3. Add a Business Central Connector
   1. In SmartConnect navigate to **Connections**.
   2. Click **+Create Connection**.
   3. Select **Dynamics 365 Business Central OData** as the connector.
   4. Follow the instructions in [this article](https://smartconnect.eonesolutions.com/knowledge-base/connecting-to-dynamics-365-business-central-using-an-oauth-token) to configure the connector.
## Template Integrations
After all the above setup is completed, you are ready to import the integrations. The integrations can be [found here](https://github.com/ethan-sorenson/SmartConnectConnectWise/tree/main/BC%20SmartConnect%20Maps) with full documentation for each standard integration.