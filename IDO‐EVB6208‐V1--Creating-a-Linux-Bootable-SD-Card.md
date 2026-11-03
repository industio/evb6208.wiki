# 1. Download the Creation Tool

The SD boot card is created using **SDDiskTool**. Obtain the tool from the following link:

Dorbox at path:Dropbox/EVB6208/4.Software information/Tools/SD Boot Card Maker

# 2. Create the SD Boot Card

Before creation, connect the SD card to the computer.

Extract `SDDiskTool_v1.69.zip` and enter the extracted directory. Double-click to run `SD_Firmware_Tool.exe`:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Creating%20a%20Linux%20Bootable%20SD%20Card/image2.png" width="938.1817978472753" title="" crop="0,0,1,1" id="u6c3c49fc" class="ne-image">

Check the **[SD Boot]** option and click the **[Select Firmware]** button to select the firmware to flash:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Creating%20a%20Linux%20Bootable%20SD%20Card/image3.png" width="438.18180868448326" title="" crop="0,0,1,1" id="u510f2490" class="ne-image">

After selecting the firmware, click the **[Start Creating]** button to start flashing the firmware:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Creating%20a%20Linux%20Bootable%20SD%20Card/image4.png" width="438.18180868448326" title="" crop="0,0,1,1" id="ue7f4f4b2" class="ne-image">

Select **[Yes (Y)]**:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Creating%20a%20Linux%20Bootable%20SD%20Card/image5.png" width="438.18180868448326" title="" crop="0,0,1,1" id="ua70234ab" class="ne-image">

After flashing is complete, a **"Disk upgrade successful"** pop-up appears. Click the **[OK]** button:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Creating%20a%20Linux%20Bootable%20SD%20Card/image6.png" width="438.18180868448326" title="" crop="0,0,1,1" id="uf6a0cd9f" class="ne-image">

Remove the SD card from the computer and close the **SD_Firmware_Tool** software.

# 3. Boot from the SD Card

Insert the created SD boot card into the SD card slot on the mainboard. After the mainboard is powered on, it can boot from the SD card.