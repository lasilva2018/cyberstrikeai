---
name: wireless-hardware-attack
description: >-
  Wireless/hardware:WiFi PMKID/WPS/Evil Twin,BLE,Zigbee,NFC,SDR,UART/JTAG/SPI,Side channel,fault injection.Use when attacking WiFi, BLE, RFID, SDR, or hardware interfaces.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Wireless / hardware attack

```
=== Wireless/hardware ===
WiFi: aircrack-ng/PMKID(hcxdumptool+hashcat)/WPS reaver/Evil Twin | BLE: gatttoolenumerateGATT/Unauthenticated read/write/Just Works
Zigbee killerbee | NFC/RFID proxmark3Clone/MIFARE mfoc | LoRa/SDR rtl-sdr+gnuradioReplay
hardware: UARTScan baud rate to getshell | JTAG/SWDRead/write firmware | SPI flash dump | Side channelDPA/Timing | Fault Injection(Voltage/Clock glitch skips authentication) | binwalk -Me
```

