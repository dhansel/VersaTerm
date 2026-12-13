# VersaTerm User Manual

VersaTerm is a high-performance, versatile serial terminal running on the RP2040. It is designed to bridge the gap between modern connectivity and classic terminal experiences, supporting everything from standard ANSI/VT102 streams to legacy VT52 and Commodore-style PETSCII.

---

## 1. Introduction

VersaTerm provides a robust terminal interface with support for multiple display technologies and input methods. Whether you are connecting to a modern Linux server via USB CDC or a vintage microcomputer via RS-232, VersaTerm adapts to your needs.

### Key Features:
* **Dual Display Support:** Seamlessly switch between VGA and DVI/HDMI.
* **Multi-Protocol Terminal:** Support for VT102 (ANSI), VT52, and PETSCII.
* **Versatile Input:** Supports physical PS/2 keyboards, USB Host keyboards, and USB CDC (Serial-over-USB).
* **Customizable Experience:** Deep configuration for colors, fonts, keyboard layouts, and macros.
* **Configuration Profiles:** Save multiple hardware/software setups to onboard flash memory.

---

## 2. Hardware Setup & Connection

### Powering On
Connect your power source to the RP2040. The device will initialize its hardware and enter its default startup configuration.

### Connecting a Host
VersaTerm can communicate with a host device in several ways:

1.  **Serial (UART):** Connect the host's TX/RX/GND to the designated UART pins on the VersaTerm hardware. Ensure the baud rate matches your host's settings.
2.  **USB CDC (Serial-over-USB):** Connect the VersaTerm to your computer via its USB port. If configured in **USB CDC mode**, the device will appear as a standard Serial/COM port on your PC.
3.  **USB Host Mode:** Connect a standard USB keyboard to the USB host port to use it as your primary input device.

### Display Connection
* **VGA:** Connect a standard VGA cable to the VGA output port.
* **DVI/HDMI:** Connect an HDMI cable to the DVI output port.
* *Note: The display type can be set to "Auto-detect" in the Screen settings.*

---

## 3. The Configuration Menu

The Configuration Menu is the central hub for all VersaTerm settings.

**How to Access:** Press the **F12** key on your keyboard at any time.

### Navigation
* **Arrow Keys / Navigation Keys:** Move between menu items.
* **Enter:** Select an item or enter a sub-menu.
* **F12 (again):** Exit the menu and return to the terminal.
* **Backspace / Delete:** Use these keys within menus to modify values or clear text.

### Menu Breakdown

#### 1. Serial Settings
Configure how VersaTerm communicates with your host.
* **Baud Rate:** Match this to your host (e.g., 9600, 115200).
* **Bits, Parity, Stop Bits:** Standard serial framing parameters.
* **Flow Control (RTS/CTS):** Enable hardware flow control to prevent data loss.
* **XOn/XOff:** Enable software flow control.
* **LED Blink Time:** Controls the frequency of the UART activity LED.

#### 2. Terminal Settings
Customize the terminal's behavior and appearance.
* **Type:** Switch between **VT102/ANSI**, **VT52**, or **PETSCII**.
* **Line Handling (CR, LF, BS, DEL):** Define how the terminal interprets Carriage Return, Line Feed, Backspace, and Delete characters.
* **Local Echo:** If enabled, characters you type will be echoed back to you by the terminal itself.
* **Cursor Shape:** Choose between a static box, blinking box, or underline.
* **Colors:** Set the default foreground and background colors.
* **Answerback:** Configure a string that the terminal will automatically send when it receives an ENQ (0x05) character.

#### 3. Keyboard Settings
Tailor the keyboard experience to your layout and preference.
* **Layout:** Select from various international layouts (US, UK, French, German, etc.).
* **Key Behavior:** Configure how the **Enter**, **Backspace**, and **Delete** keys are transmitted to the host.
* **Repeat Rate/Delay:** Adjust how fast and how quickly keys repeat when held down.
* **Key Mapping:** Remap specific keys to different ASCII/HID values.
* **Macros:** Record and manage custom key sequences.

#### 4. Screen Settings
Control the visual output of the terminal.
* **Display Type:** Force VGA, DVI/HDMI, or use Auto-detect.
* **Resolution:** Set the number of rows and columns.
* **Fonts:** Select from built-in fonts (CGA, EGA, VGA, Terminus, PETSCII) or your own uploaded fonts.
* **Monochrome Mode:** Switch to a high-contrast monochrome display.
* **Colors:** Configure ANSI or PETSCII color palettes.

#### 5. Font Settings
Manage the typography of your terminal.
* **View/Edit Fonts:** Preview your current fonts.
* **Upload Font:** Upload a custom monochrome bitmap via XModem.
* **Graphics Mapping:** Map VT102 graphics symbols to specific characters in your custom font.

#### 6. Bell Settings
Configure the audible and visual feedback for the "Bell" character.
* **Audible Bell:** Set the frequency, volume, and duration of the beep.
* **Visual Bell:** Configure the color and duration of a screen flash to signal a bell event.

#### 7. USB Settings
Manage the USB controller functionality.
* **USB Port Mode:** Enable/Disable USB, or set to Device, Host, or Auto-detect.
* **CDC Mode:** Define how the USB Device mode behaves (Serial, Pass-through, etc.).

#### 8. Manage Configurations
VersaTerm supports multiple configuration "slots" (1-9 and A) stored in flash memory. This allows you to switch between different setups (e.g., one for a modern Linux server and one for a vintage Commodore machine) instantly.

**How to manage your profiles:**

1.  **To Save a Configuration:**
    *   Navigate to the desired slot in the menu.
    *   Press **`S`**.
    *   Confirm with **`y`** if prompted to overwrite.

2.  **To Load a Configuration:**
    *   Navigate to the desired slot in the menu.
    *   Press **`ENTER`**.
    *   *Note: If you have unsaved changes in your current session, the terminal will ask if you want to save them before loading the new profile.*

3.  **To Set the Default (Startup) Configuration:**
    *   Navigate to the slot you want to use as your default.
    *   Press **`*`** (asterisk).
    *   The slot will now be marked with a `*` in the menu, and these settings will be automatically applied every time the device powers on.

4.  **To Rename a Slot:**
    *   Navigate to the slot and press **`N`**.

5.  **To Delete a Slot:**
    *   Navigate to the slot and press **`DELETE`**.

6.  **To Transfer via XModem:**
    *   **Export:** Select a slot and press **`E`** to send the configuration data to your host computer.
    *   **Import:** Select an empty or existing slot and press **`I`** to receive configuration data from your host.

---

## 4. Terminal Modes & Charsets

VersaTerm supports three distinct character processing modes:

| Mode | Description | Best For... |
| :--- | :--- | :--- |
| **VT102 / ANSI** | The modern standard for most Unix/Linux systems and modern serial consoles. | Standard terminal usage, modern software. |
| **VT52** | A legacy mode for older hardware and much older software systems. | Vintage computing emulation. |
| **PETSCII** | The Commodore-style character set, including unique graphics and case handling. | Commodore 64/VIC-20 era enthusiasts. |

---

## 5. Advanced Features

### Keyboard Macros
Record complex sequences of keypresses and assign them to a single key.

1.  Press **F11** to start recording (a single beep will sound).
2.  Press the **Key Combination** you want to use to trigger the macro.
3.  Type the **Sequence of Keys** you want the macro to perform.
4.  Press **F11** again to stop (a double beep indicates success).

*Manage and delete your macros in the **Keyboard Settings** menu.*

### Custom Font Uploading
You can upload your own character bitmaps via the **Font Settings** menu.

1.  Prepare a monochrome BMP file (8 pixels wide; height must be a multiple of the character height).
2.  In the Font menu, select **Upload font bitmap**.
3.  Initiate an **XModem** transfer from your host computer.

### Configuration Portability
Configurations can be moved between VersaTerm devices using **XModem**. In the **Manage Configurations** menu, you can "Send" a configuration to your host or "Receive" one from your host.

---

## 6. Troubleshooting & Reference

### Common Issues

* **"Garbage" Characters:** Most often caused by a baud rate mismatch. Ensure your host and VersaTerm are set to the same baud rate (e.g., 115200).
* **No Display:** 
    * Check your connection (VGA vs. HDMI).
    * Ensure the "Display Type" in Screen Settings matches your hardware.
    * Check if the device is in the correct USB mode if using a USB-based display.
* **Keyboard Not Responding:**
    * Ensure the USB/PS2 connection is secure.
    * Check if the correct "Layout" is selected in Keyboard Settings.
    * Verify if the device is in "USB Host" mode if using a USB keyboard.
* **Slow Typing/Lag:**
    * Check the "Key Repeat Rate" in Keyboard Settings.
    * If using Serial-over-USB, ensure the host's serial driver is performing well.

### Quick Reference: Key Command Table

| Key/Sequence | Action |
| :--- | :--- |
| **F12** | Open/Close Configuration Menu |
| **F11** | Start/Stop Macro Recording |
| **CTRL + F12** | Load specific configuration profile |
| **ESC + [ ... ]** | Standard ANSI Escape Sequences |
| **XModem** | Protocol used for Font and Config transfers |
