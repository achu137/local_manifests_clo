### im maked normal 
```
# Kernel
git clone https://github.com/Jprimero15/android_kernel_xiaomi_sdm439-4.19 -b vic kernel/xiaomi/sdm439

# HALs
git clone https://github.com/MI439-CLO/android_hardware_mithorium-4.19 -b vic hardware/mithorium-4.19
git clone https://github.com/Mi-Thorium/android_hardware_qcom_audio_mithorium -b mithorium/LA.UM.9.6.4.r2-03900-89xx.QSSI13r2.0 hardware/mithorium-4.19/audio-hal
git clone https://github.com/MI439-CLO/android_hardware_qcom_display_mithorium -b vic hardware/mithorium-4.19/display-hal
git clone https://github.com/Mi-Thorium/android_hardware_qcom_media_mithorium -b mithorium/LA.UM.9.6.4.r2-03900-89xx.QSSI13r2.0 hardware/mithorium-4.19/media-hal

# Dependencies
git clone https://github.com/Gtajisan/android_vendor_qcom_opensource_display-commonsys-intf -b vic hardware/mithorium-4.19/display
git clone https://github.com/MI439-CLO/android_vendor_qcom_opensource_display-commonsys -b vic hardware/mithorium-4.19/display-commonsys

# GPS
git clone https://github.com/MI439-CLO/android_hardware_qcom_gps -b uvite-legacy-component hardware/qcom-caf/gps-legacy

# Device
git clone https://github.com/Gtajisan/device_xiaomi_mi439 -b Evo/15-qpr2 device/xiaomi/mi439
git clone https://github.com/MI439-CLO/device_qcom_common -b vic-qpr1 device/qcom/common

# Vendor Blobs
git clone https://github.com/LOLZKERNEL/proprietary_vendor_xiaomi_mi439-4.19 -b vic vendor/xiaomi/mi439
git clone https://github.com/LOLZKERNEL/proprietary_vendor_qcom_common -b vauxite-qpr1 vendor/qcom/common

# Vendor Opensource
git clone https://github.com/MI439-CLO/android_vendor_qcom-opensource_core-utils -b vic vendor/qcom/opensource/core-utils
```
