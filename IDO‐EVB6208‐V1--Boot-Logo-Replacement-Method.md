# 1. Create Images

Notes on boot logo image creation:

+ The image must be in BMP format.
+ The image size must not exceed 4 MB.
+ The maximum BMP bit depth is 32; setting it to 8 is recommended.
+ The logo image names are `logo.bmp` and `logo_kernel.bmp`.

## 1.1 Boot Logo Image Creation Tool

You can use a custom third-party tool or the tool we recommend. The tool link is as follows:

[https://online-converting.com/image/convert2bmp/#](https://online-converting.com/image/convert2bmp/#)

## 1.2 Tool Usage Tutorial and Image Generation

### 1.2.1 Change the Color Option to 8 and Keep Other Defaults

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Boot%20Logo%20Replacement%20Method/image2.png" width="1152.75" title="" crop="0,0,1,1" id="u5a5dcce1" class="ne-image">

### 1.2.2 Add a Custom Image

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Boot%20Logo%20Replacement%20Method/image3.png" width="1213.7" title="" crop="0,0,1,1" id="RlOpH" class="ne-image">

### 1.2.3 Wait for Generation to Complete After Adding

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Boot%20Logo%20Replacement%20Method/image4.png" width="1186.3166666666666" title="" crop="0,0,1,1" id="u68774cdc" class="ne-image">

### 1.2.4 Click [Download] After Generation

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Boot%20Logo%20Replacement%20Method/image5.png" width="1171.3" title="" crop="0,0,1,1" id="u5047377a" class="ne-image">

### 1.2.5 Copy the Downloaded Image and Rename Them to logo.bmp and logo_kernel.bmp

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Boot%20Logo%20Replacement%20Method/image6.png" width="213.76666666666668" title="" crop="0,0,1,1" id="u604058e3" class="ne-image">

# 2. Replace the Boot Logo

Replace `logo.bmp` and `logo_kernel.bmp` in the `kernel` directory of the SDK source code.

# 3. Compile Partitioned or Full Package

## 3.1 Partitioned

```bash
$ ./build.sh kernel
```

## 3.2 Full Package

```bash
./build.sh
```

# 4. Flash to the Development Board and Check the Effect

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Boot%20Logo%20Replacement%20Method/image7.png" width="1021.1333333333333" title="" crop="0,0,1,1" id="u79ec2f1a" class="ne-image">