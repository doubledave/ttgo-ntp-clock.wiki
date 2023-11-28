
# Customizing Settings in the TTGO ESP32 T-Display Project

## Introduction
This guide will help you customize the settings in your TTGO ESP32 T-Display project. Look for the section separators in the code to easily locate different settings. 

The sections detailed below can be found in the project's [main code file](https://raw.githubusercontent.com/doubledave/ttgo-ntp-clock/tjb-doc_update/network_clock/network_clock.ino)

---

## WiFi Settings

### Overview
Change the WiFi settings to connect the device to your network.

### Customization Steps
1. **Locate Section Separator**:
   Look for the following separator in the code:
   ```c
   // ------------------------ WiFi Settings ------------------------
   ```
2. **Enter WiFi Credentials**: 
   Replace the placeholder values with your WiFi network's SSID and password.
   ```c
   const char* ssid = "****";
   const char* password = "****";
   ```

---

## NTP Server Settings

### Overview
Select an NTP server that is geographically closer to you for accurate time synchronization.

### Customization Steps
1. **Find Section Separator**:
   Locate this part of the code:
   ```c
   // ------------------------ NTP Settings ------------------------
   ```
2. **Set NTP Server**: 
   Replace the default NTP server address with your preferred one.
   ```c
   const char* ntpServer = "192.168.1.1";
   ```

---

## Screen Timeout Settings

### Overview
Adjust the screen timeout to control how long the display remains active before turning off.

### Customization Steps
1. **Locate Timeout Section**: 
   Find this section in the code:
   ```c
   // ------------------------ Screen Timeout Setting ------------------------
   ```
2. **Change Timeout Duration**: 
   Modify the value to set a different screen timeout duration.
   ```c
   const int SCREEN_TIMEOUT = 750;
   ```

---

## Time Zone and Daylight Saving Settings

### Overview
Configure the device to reflect your local time zone and daylight saving adjustments.

### Customization Steps
1. **Find Time Zone Section**: 
   Look for the following section in the code:
   ```c
   // Time zone and daylight saving settings
   ```
2. **Adjust Time Settings**: 
   Change the values to match your local time zone and daylight saving rules.
   ```c
   const long gmtOffset_sec = (-6 * 3600);
   const int daylightOffset_sec = 3600;
   ```

---

## Saving and Testing

After you've made your changes, save the updated code and upload it to your TTGO ESP32 T-Display. Test the device to ensure your settings are functioning as expected.

## Troubleshooting

If issues arise, double-check your changes for any errors. Pay special attention to the WiFi credentials and NTP server address. If problems continue, revert to the original settings and adjust them one at a time.

## Conclusion

Customizing the TTGO ESP32 T-Display project allows for a more personalized experience. If you have any questions or need further assistance, feel free to ask for help on the project's Issues page.
