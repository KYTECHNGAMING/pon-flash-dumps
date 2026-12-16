# pon-flash-dumps

Clean, verified SPI flash dumps for **GPON**, **EPON/XPON**, and **XGS-PON** ONT/ONU devices.

## Supported Devices

| Brand | Model | Technology | Flash Type / Size | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Nokia** | [G-010G-R](./Nokia/G-010G-R) | GPON | SPI NAND / NOR | Clean full dump |
| **ZTE** | [F601](./ZTE/F601) | GPON | SPI NAND / NOR | Clean full dump |

## Directory Structure

```text
├── Brand/
│   └── Model/
│       └── firmware_or_dump_file.bin
└── README.md
```

## Disclaimer & Usage Notes

* **Backup First:** Always back up your device's original flash (including calibration data, MAC address, GPON serial number, and PLOAM/password partitions) before flashing any dump.
* **Hardware Revisions:** Ensure your hardware revision and flash chip layout match the target dump before writing.
