# firmware-oneplus-aston

Device-specific firmware for the OnePlus 12R (CPH2611, "aston", SM8550), for the
postmarketOS/Nura package `firmware-oneplus-aston`.

Origin: extracted unmodified from the phone's stock firmware as shipped with
crDroid 17.0 (build 20261117):
- `qcom/sm8550/oneplus/aston/`: ADSP, CDSP, modem (+ `modem_pr/`), IPA (`modem_b` partition)
- `qcom/sm8550/oneplus/aston-vendor/`: `a740_zap.mbn`, `vpu30_4v.mbn` (`vendor.img`)
- `dtb/qcom/sm8550-oneplus-aston-stock.dtb`: stock SoC base DTB (`vendor_boot`)

All files are proprietary and belong to their respective owners (Qualcomm, OnePlus).
They are redistributed here only so the device can be used with mainline Linux.
