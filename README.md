# garagepro_sdk
This is a repository for hosting GaragePro SDK library for enterprise clients. Please contact us for further information at fix@carpm.in

## Release Notes (Only for stable versions)

### Version 6 (0.0.6)
First release of the GaragePro SDK. This contains two features - Read Fault Codes and Clear Fault Codes in any vehicle (Only full scan allowed)

### Version 11 (0.1.1)
Added feature - Live Data in any vehicle

### Version 15 (0.1.5)
Fixed live data bugs and tata decoding

### Version 17 (0.1.7)
Added feature - Module wise Read Fault Codes and Clear Fault Codes

### Version 19 (0.1.9)
Added feature - Vin Check feature, can be run before scan, clear or live scan

### Version 21 (0.2.1)
Added feature - Added differentiation in Basic Live Data commands and Advanced Live Data commands. Now user has to select either basic or advanced commands to run.

### Version 22 (0.2.2)
Added feature - Added battery voltage command in live scan and in all module scan

### Version 24 (0.2.4)
Added feature - Added selectScanner() function to manually select the scanner

### Version 25 (0.2.5)
Added feature - Auto detect ECU for heavy commercial vehicles in Live Data scan


### Version 26 (0.2.6)
Live data basic command headers issue fixed.

### Version 28 (0.3.1)
Added feature - Client-managed connection (BYO connection) mode: the host app handles Bluetooth permissions, scanning, pairing and the connection (BLE GATT or classic), and hands it to the SDK via the new GProDeviceConnection. All flows (VIN, scan, clear, live scan) supported with no SDK dialogs - every result/failure arrives via callbacks. Requires the master credentials issued for this integration.
Added feature - Per-module completion callback (GProModuleScanListener) with locally decoded fault codes (Current/Pending/History, warning-light flag) and vehicle-level MIL ON/OFF - available in both connection modes.
Security - The SDK artifact is now fully obfuscated (R8).

### Version 29 (0.3.2)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.3.2

### Version 30 (0.3.3)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.3.3

### Version 31 (0.3.4)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.3.4

### Version 32 (0.3.5)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.3.5

### Version 33 (0.3.6)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.3.6

### Version 34 (0.3.7)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.3.7

### Version 35 (0.4.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.4.0

### Version 36 (0.4.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.4.1

### Version 37 (0.6.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.0

### Version 38 (0.6.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.1

### Version 39 (0.6.2)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.2

### Version 40 (0.6.3)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.3

### Version 41 (0.6.4)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.4

### Version 42 (0.6.5)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.5

### Version 43 (0.6.6)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.6

### Version 44 (0.6.7)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.7

### Version 45 (0.6.8)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.8

### Version 46 (0.6.9)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.9

### Version 47 (0.7.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.7.0

### Version 48 (0.7.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.7.1

### Version 49 (0.8.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.8.0

### Version 50 (0.8.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.8.1

### Version 51 (0.8.2)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.8.2

### Version 52 (0.8.3)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.8.3

### Version 53 (0.8.4)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.8.4

### Version 54 (0.8.5)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.8.5

### Version 55 (0.9.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.9.0

### Version 56 (0.9.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.9.1

### Version 57 (0.9.2)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.9.2

### Version 58 (0.10.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.10.0

### Version 59 (0.10.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.10.1

### Version 60 (0.11.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.11.0

### Version 61 (0.11.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.11.1

### Version 62 (0.12.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.12.0

### Version 63 (0.13.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.13.0

### Version 64 (0.14.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.14.0

### Version 65 (0.15.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.15.0

### Version 66 (0.16.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.16.0

### Version 67 (0.17.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.17.0

### Version 68 (0.18.0)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.18.0

### Version 69 (0.18.1)
See https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.18.1
