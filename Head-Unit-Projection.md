# Head Unit Projection

>How to project the custom Arch Linux interface from the Jetson Orin Nano onto the car’s head unit. Since the vehicle expects an Android Auto (or CarPlay) device, we use a USB gadget bridge (Raspberry Pi Zero 2 W or similar) to emulate one. The Jetson streams the interface to the Pi, which forwards it to the head unit.

---

## 1. Hardware Path
1. **Jetson Orin Nano** → runs Arch Linux and custom interface (KDE/Wayland).  
2. **Raspberry Pi Zero 2 W (USB Gadget Mode)** → emulates an Android Auto device.  
3. **Head Unit USB Port** → receives the projection as if it were Android Auto.  
4. **Optional:** USB Ethernet or RNDIS connection between Jetson and Pi for high-speed video/data transport.  

---

## 2. Raspberry Pi Setup (Gadget Bridge)

### Step 2.1: Enable OTG
Edit `/boot/config.txt` on the Pi:
```bash
dtoverlay=dwc2
```

Enable modules in `/etc/modules`:
```
dwc2
g_ether
```

### Step 2.2: Configure Gadget
Use `libcomposite` or `g_multi` to emulate a USB device that the car recognizes as Android Auto:
```bash
modprobe libcomposite
```

Create gadget config in `/sys/kernel/config/usb_gadget/roadarch/`:
- **VID/PID**: match Android Auto dongle profiles.
- **Functions**: RNDIS for Ethernet, HID if needed.

---

## 3. Jetson Configuration

### Step 3.1: Desktop Output
Install a lightweight compositor (e.g., Weston or stripped KDE Plasma).
```bash
pacman -S plasma-meta weston
```

### Step 3.2: Virtual Display to Gadget
Use `weston` or `xrandr` to direct display output to the RNDIS virtual Ethernet:
- Encode the stream with H.264 using Jetson NVENC.
- Transport over TCP/UDP to the Pi.

Example (using `gstreamer`):
```bash
gst-launch-1.0 ximagesrc use-damage=0 ! video/x-raw,framerate=30/1 ! nvh264enc bitrate=4000 ! rtph264pay ! udpsink host=192.168.2.2 port=5000
```

On the Pi:
```bash
gst-launch-1.0 udpsrc port=5000 ! application/x-rtp ! rtph264depay ! avdec_h264 ! autovideosink
```

---

## 4. Input Forwarding (Steering Wheel Controls)

The car sends HID events (next/prev/OK) to the gadget:
- Map HID events on the Pi → forward via TCP socket → Jetson.  
- Jetson listens and binds them to functions (volume, menu navigation, etc.).

---

## 5. Networking
- Jetson ↔ Pi: point-to-point Ethernet via RNDIS (192.168.2.1 ↔ 192.168.2.2).  
- Pi ↔ Head Unit: USB gadget device mode.  
- Jetson ↔ Internet: Wi-Fi connection to iPhone hotspot.  

This allows:
- Video streaming Jetson → head unit.
- Control events head unit → Jetson.
- Internet/data Jetson ↔ iPhone hotspot.

---

## 6. Verification
1. Plug Pi Zero into the head unit USB.  
2. Verify the car recognizes a new “Android Auto device.”  
3. Start video stream from Jetson.  
4. Confirm head unit displays Linux interface.  
5. Test steering wheel/console button mapping.  

---

## 7. Future Extensions
- **Direct USB gadget on Jetson**: if UDC support is exposed in future L4T kernels, the Pi Zero may be removed.  
- **Wireless Projection**: emulate Wireless Android Auto over Wi-Fi Direct instead of USB.  
- **Secure Input**: TLS-encrypted control channel for button forwarding.  

---

## 8. System Diagram (Mermaid)

```mermaid
graph TD
    A[Jetson Orin Nano<br/>Arch Linux + KDE/Wayland] -->|H.264 Stream via UDP/TCP| B[Raspberry Pi Zero 2 W<br/>USB Gadget Mode]
    B -->|USB Gadget / Android Auto Emulation| C[Car Head Unit Display]
    A -->|Wi-Fi| D[iPhone Hotspot<br/>GPS + Internet]
    B -->|HID Events Forwarded| A
```
---

Next: [Radar Detection](./Radar-Detection)