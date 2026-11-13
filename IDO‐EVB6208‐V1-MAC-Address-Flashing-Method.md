# 1. Install Flashing Tool

Obtain path:

Dropbox: EVB6208/4.Software information/Tools/RK SN Writer Tool

After extracting `RKDevInfoWriteTool` on the computer, enter the extracted directory, double-click to run `RKDevInfoWriteTool.exe`, and follow the prompts to install.

After installation, open the flashing tool:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image2.png" width="500" title="" crop="0,0,1,1" id="w6ELS" class="ne-image">

# 2. Configure Flashing Tool

Click the **[Settings]** button:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image3.png" width="500" title="" crop="0,0,1,1" id="FsyqX" class="ne-image">

In the pop-up window, select the **[LAN MAC]** page:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image4.png" width="500" title="" crop="0,0,1,1" id="uca4ca342" class="ne-image">

Check **[Multi-LANMAC]** -> click the **[MAC0]** button, check **[Select]**, and choose the **[Auto-increment]** method:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image5.png" width="500" title="" crop="0,0,1,1" id="ubc529aad" class="ne-image">

Then fill in the starting MAC address, prefix, and count:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image6.png" width="500" title="" crop="0,0,1,1" id="ub2498508" class="ne-image">

Click the **[MAC1]** button, check **[Select]**, and choose the **[Auto-increment]** method:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image7.png" width="500" title="" crop="0,0,1,1" id="u66a5a30e" class="ne-image">

Then fill in the starting MAC address, prefix, and count:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image8.png" width="500" title="" crop="0,0,1,1" id="ub3f9568a" class="ne-image">

Finally click **[Save]**.

MAC0 corresponds to writing to the eth1 NIC, and MAC1 is written to the eth0 NIC.

# 3. Write

Put the mainboard into Loader mode. At this time, click the **[Write]** button to write the MAC address:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image9.png" width="500" title="" crop="0,0,1,1" id="u7c2cb3de" class="ne-image">

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image10.png" width="500" title="" crop="0,0,1,1" id="u78f3b7fa" class="ne-image">

# 4. Read MAC Address

## 4.1 Read with RKDev Tool

With the development board in Loader mode, click Read to verify whether the MAC address was written successfully, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image11.png" width="500" title="" crop="0,0,1,1" id="ued075c2b" class="ne-image">

## 4.2 Linux

Enter the system and execute the following command to verify whether the MAC address was written successfully:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20MAC%20Address%20Flashing%20Method/image12.png" width="697" title="" crop="0,0,1,1" id="u39670e69" class="ne-image">