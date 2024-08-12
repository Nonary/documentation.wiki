# Introduction

This page serves as a central hub for recommendations on dummy plugs—covering their uses, advantages over virtual solutions, and guidelines for modifying EDID and hardware settings to enable HDR in Windows.

Typically, most HDMI 2.0 and DisplayPort dummy plugs are compatible, but the ability to modify the EDID directly on the hardware depends on the vendor's preferences. If you end up with a dummy plug that is EDID-write locked, your options are limited to purchasing a different model or, if you have the expertise, potentially modifying the hardware yourself. However, this page does not provide support for hardware modifications, as I am not an electrical engineer.

### Recommended Dummy Plugs

Based on my personal testing, I have verified that the following dummy plugs are not EDID write-locked, thereby allowing modifications to enable HDR, even if not explicitly advertised:

1. **HDMI Dummy Plug**:
   - This product is available on Amazon. You can view it using this link: [HDMI Dummy Plug](https://www.amazon.com/dp/B0C175VX1B).

2. **DisplayPort Dummy Plug**:
   - This item can also be found on Amazon at the following link: [DisplayPort Dummy Plug](https://www.amazon.com/dp/B082J671N2).

These recommendations are based on availability in the United States. If you discover another dummy plug that is more cost-effective in your region and also are not EDID write-locked, please inform me so I can update this guide to include those options as well.

### Top-Level Perks of Dummy Plugs (Virtual or Hardware)

1. **Privacy**: 
   - When streaming games using a dummy display, the content remains invisible on the host computer. This enables private streaming of content such as anime visual novels directly to your bedroom, avoiding concerns about others' reactions.

2. **Built-in Virtual Audio**: 
   - Both HDMI and DP Dummy plugs can be configured with speakers, allowing you to set up Sunshine to output audio to them. This ensures that your PC doesn't play sound while streaming, further enhancing privacy. Additionally, it can resolve issues with low volume output for users with SteelSeries headsets.

3. **Highly Recommended for Multi-Monitor Setups**: 
   - In dual monitor setups, applications might not open on the intended screen. A dummy plug ensures that all content opens on the designated streaming screen and retains window locations post-stream, reducing the hassle of repositioning programs.

4. **Stability**: 
   - Monitors can enter deep sleep modes, causing issues like reduced resolution and potentially breaking Sunshine until the monitor is awake again. A dummy plug eliminates these concerns by maintaining stable display settings, as it is always awake and available.

### Main Cons of Dummy Plugs

1. **Quality**: Current dummy plugs and virtual solutions require additional configuration to support features like 4K at 120Hz and 10-bit HDR.
2. **Setup Complexity**: Dummy plugs are not plug-and-play devices. Effective usage often necessitates custom configurations and scripting, which this guide aims to simplify.
3. **Monitor Restoration Limitations**: The Windows API presents challenges in restoring monitor profiles, especially after unexpected reboots or crashes. Manual adjustments may be necessary using the Windows+P shortcut. Automatic login can mitigate these issues but at the cost of reduced security.



### What about virtual solutions?

I do not recommend virtual display solutions for Windows 10 users, but for Windows 11 it is recommended you read the pros and cons and try it first. You have nothing to lose by trying, if it doesn’t work out, proceed to buy a hardware dummy plug instead.

Thanks to the July 2024 Windows updates, the vast majority of performance problems with IDDSampleDriver have been fixed. If you have Windows 11 and have the capability to disable your iGPU via Device Manager or BIOS, then it is recommended to use virtual displays instead of a physical dummy plug. You can install it via https://github.com/itsmikethetech/Virtual-Display-Driver

If you can’t disable your iGPU, a fix will be merged into Sunshine within the coming weeks to allow those machines to work with the driver as well!

#### Perks of Using IDD Sample Driver

1. **Full Support for Most Resolutions and Bit Depth**: The IDD Sample Driver supports high resolutions and high frame rates at maximum bit depth with minimal limitations.
    - **Note**: While dummy plugs have inherent limitations (e.g., not supporting 4K at 120fps or 10-bit HDR at 4K 60Hz), this guide offers effective workarounds. By following the outlined steps, you can still achieve a **4K 120Hz 10-bit HDR experience** for most games despite these constraints.

2. **Cost-Effective**: The IDD Sample Driver is free to try, involving no initial expenses. It requires the same setup as a dummy plug, specifically Windows 11, to function optimally. Without Windows 11, your experience will be limited to 1080p at 60Hz due to performance limitations.

3. **Near Identical Performance**: With exception to exclusive fullscreen games, IDD Sample Driver is identical to a hardware solution. The only thing holding it back now are issues that can be worked around and that exclusive fullscreen may cause problems on higher resolutions. Hardware will always be the best experience, but a virtual one will get you 99% there for the vast majority of games.

4. **Easy to Trial**: The IDD Sample Driver can be easily removed after testing, allowing you to try it without long-term commitment. 

#### Problems with IDD Sample Driver

1. **Glitchy HDR**: HDR functionality can be unstable, often causing colors to appear overblown. This issue usually requires turning HDR off and on again to resolve. Easily worked around by installing the [AutoHDR script](#hdr-toggler). In the settings.json file, turn on the IddSampleDriver fix setting by setting it to ‘true’. 
2. ~~**Judder**: Games may experience unexpected smoothness issues, such as noticeable frame drops when panning the camera. These issues are often incorrectly reported as network-related. This behavior is more pronounced at 4K, though it occurs less frequently at 1080p or 1440p due to limitations with the virtual screen's capturing API in Windows.~~
 This issue has been fixed as of July 2024 Windows 11 updates.
3. ~~**Issues with Hybrid or Dual GPU Setups**: In systems with multiple GPUs, the IDD Sample Driver may initially function well but can later default to using the integrated GPU (iGPU) or the secondary GPU, disrupting streaming. This issue often requires physical access to the computer to resolve, such as disabling the iGPU through the BIOS or Device Manager—an impractical solution for many gaming laptops without a MUX switch.~~ Will be fixed once https://github.com/LizardByte/Sunshine/pull/3002 is added to the next release of Sunshine.
4. ~~**Poor Performance at Higher Resolutions**: Similar to the judder described, performance issues are more severe at higher resolutions, with some games suffering more than others.~~ This also was fixed in July 2024 Windows 11 updates.
5. **Poor Performance in Exclusive Fullscreen**: It will often lock at 45fps or lower when trying to stream a game that is using exclusive fullscreen. However, the impact of this issue is minor if on Windows 11 thanks to this feature: [Optimize Windowed Mode](https://www.elevenforum.com/t/turn-on-or-off-optimizations-for-windowed-games-in-windows-11.4943/#One)

**Note**: If you choose to use the IDD Sample Driver, it's crucial to manually add a 3840x2160 resolution to the EDID using a Custom Resolution Utility. The default EDID typically only includes 3840x1080, which can restrict some games to this lower resolution despite higher options being available in Windows settings.


### Why do you recommend dummy plugs over virtual ones?

I currently recommend virtual displays for users that have Windows 10, otherwise I recommend you to try it first before proceeding to buy a hardware dummy plug if it didn’t work out for you.

Dummy plugs offer a seamless streaming experience once properly set up, significantly reducing odd behaviors and performance issues that are often seen with virtual solutions. For users who are particularly sensitive to inconsistencies in display smoothness, such as judder, dummy plugs provide a superior experience that closely mimics local gameplay, ensuring an almost perfect replication of the intended visual performance.

#### Perks of Dummy Plugs vs Virtual Screens

1. **Stability**: Once set up, dummy plugs generally operate without intermittent issues, unlike virtual screens.
2. **Fluidity**: The streaming experience with dummy plugs is smoother and more consistent, akin to using a real monitor, though without an actual display attached.

#### Cons of Dummy Plugs vs Virtual Screens

1. **Limited range of resolutions**: Most dummy plugs are limited to HDMI 2.0 specifications, which restricts them to less than true 4K 120Hz at 10-bit color in a desktop environment (e.g., running applications like a code editor or browsing the internet). To overcome this limitation, you can disable VSync, allowing games to exceed the dummy plug’s refresh rate limitations. For 4K HDR at 10-bit, set the dummy plug to 4K@30Hz with VSync off. Note that Windows forces VSync in the desktop environment, capping it to 30 FPS, but the vast majority of games will still stream at 120 FPS or more without issues on Windows 11.

2. **Workarounds required**: Most dummy plugs do not support HDR by default. Windows does not permit enabling HDR unless the display's hardware EDID information supports HDR. This issue can be circumvented by flashing the EDID directly to the dummy plug.

Note: Virtual screens on Windows 11 computers offer a near perfect experience, provided that the game is running in borderless windowed mode. Using a dummy plug however, while has some limitations, will function without any flaws with HDR or exclusive fullscreen.

### Configuration

#### Enabling HDR Support on DisplayPort/HDMI Dummy Plugs

As previously mentioned in the guide, most dummy plugs are not sold with HDR enabled, and Windows will not allow HDR activation unless the hardware's EDID supports it. However, you can enable HDR by flashing a modified EDID onto the dummy plug. Below is a detailed process for enabling HDR on dummy plugs:

1. **Flash an EDID File with HDR Capability**:
   - To activate HDR, you need to overwrite the default EDID of the dummy plug with an HDR-capable EDID file. Note that if the dummy plug's EDID is write-locked by the manufacturer, this method may not be viable, and you might need to consider using a different dummy plug.

2. **Select the Appropriate EDID File**:
   - For HDMI dummy plugs, [download the dummy.bin file here](https://github.com/Nonary/documentation/blob/main/dummy.bin?raw=true). This file should be compatible as long as your HDMI dummy plug supports 4k 60Hz.
   - For DisplayPort plugs, [download the dp_dummy.bin file here](https://github.com/Nonary/documentation/blob/main/dp_dummy.bin?raw=true). If the dummy plug you have does not meet the specifications mentioned, use the Custom Resolution Utility (CRU) to remove the 4k 60Hz resolutions before proceeding with the EDID flash.

3. **Proceed with Caution**:
   - Flashing the EDID carries a small risk of bricking the dummy plug, rendering it non-functional. This is a rare occurrence, and the plug often can be restored to its original state.

4. **Flashing Process**:
   Download the EDID Writer tool from [Blur Busters Forum](https://forums.blurbusters.com/viewtopic.php?t=9889).

   - **Backup Current EDID**: Always back up the current EDID before flashing.
   - **Load the EDID File**: Launch the flashing tool and load the bin file appropriate for your plug (as detailed in step 2).
   - **Flash the EDID**: 
     - Connect your dummy plug to your computer.
     - Ensure the dummy plug is detected by the flashing tool.
     - Follow the on-screen instructions to flash the new EDID to the dummy plug.
   - **Reboot**: Restart your computer to ensure the new settings take effect.

#### Enabling 10-bit Color on Dummy Plugs at High Resolutions
You can stream at 10-bit color depth on Moonlight, as long as you've turned on the HDR setting in Moonlight.

If you're wondering about devices that do not support HDR, you can still benefit from 10-bit color depth as long as you enable HDR in Moonlight, even if your client does not support it. However, in this scenario, you'll want to make sure the HDR setting is turned off on Windows or configure Windows for SDR Brightness of 0. This way, the colors won't wash out.

Keep in mind that not all clients support enabling HDR on devices that do not have HDR capability (such as Moonlight-Qt on Linux). In these cases, you won't be able to stream at 10-bit color, unfortunately.


**TIP**: The first 3 steps can be skipped if you've already downloaded my recommended EDID files from the [Enabling HDR](#enabling-hdr-support-on-displayporthdmi-dummy-plugs) section, because these EDIDs have already added the necessary settings for 10/12 bit HDR. 
1. **Create a New Resolution in CRU:**
   - Open CRU (Custom Resolution Utility).
   - Create a new resolution either through detailed resolutions (for non-standard resolutions such as non-16:9) or via the TV Resolutions data block.
   - For example, add 4K30Hz to the TV Resolutions block.
   - Save and apply the settings using `reset-64.exe`.

2. **Update Colimetry Block:**
   - Ensure all of the BT.2020 options are checked.

3. **Update HDMI Blocks:**
   - For each HDMI block, open it and enable all the color options under color formats.
   - For the HDMI 2.1 block, enable all options under YCbCr deep color and Display Stream Compression.

4. **Configuring the Dummy Plug:**
   - Set the dummy plug as an extended screen.
   - Open the NVIDIA Control Panel and adjust the resolution to 1080p, making sure you have the dummy plug monitor selected.
   - **IMPORTANT**: Set the color settings to 12-bit color if you have an HDMI dummy plug; otherwise, set it to 10-bit color.
   - Apply the changes, then close and reopen the NVIDIA Control Panel.
   - Change the resolution to 3840x2160 @ 30Hz.
   - The color depth should now be set to 12-bit or 10-bit (depending on whether you have an HDMI or DP plug).

**Note**: There is no difference in quality when it comes to streaming and having 10 or 12-bit color since Sunshine encodes at a maximum of 10 bits. The only reason you have to pick 12-bit or 10-bit is that HDMI dummy plugs do not appear to work well with 10-bit at 4K 30Hz.

5. **Download and Configure Resolution Matcher:**
   - Download the v3.0 version of Resolution Matcher from [this link](https://github.com/Nonary/ResolutionAutomation/releases/v3.0).
   - Under the `force10BitDepthOnUnsupportedDevices` section, change the `enabled` property from `false` to `true`.

   The script above automates matching the client resolution. The feature you just enabled will swap the refresh rate to 30Hz if you have HDR  enabled, which is required to stream at 10-bit color as mentioned earlier.


   **NOTE**: Don't be discouraged by the low refresh rate, you'll still be able to stream at 120fps or higher. Refer to the [Bypassing the 30hz limit](#bypassing-the-30hz-refresh-rate-limit) section coming up soon in this guide for more information on how to do that.

#### Borderless Windowed Mode
To get the most out of games, run them in borderless windowed mode. This mode inherits the resolution from the desktop, and I offer scripts to automate this for a seamless experience. 

However, a downside of borderless windowed mode is that it forces VSync. If you have a low refresh rate dummy plug, this can be an issue unless you use Windows 11 or tools like SpecialK. The alternative is full-screen mode, but it doesn’t match the desktop resolution. Also, some games falsely claim to be full-screen when they are actually in borderless windowed mode. If you're using Windows 10, this can be a problem because borderless windowed mode will force VSync.

#### Bypassing the 30Hz Refresh Rate Limit
A common concern is that if your dummy plug is limited to 4K 30Hz (e.g., for 10-bit HDR), you might think games will be locked to 30FPS. This is not the case; you can still stream above 30FPS if the game allows you to turn off VSync, which most modern games do. The caveat is that desktop usage, like browsing the internet, will be locked to the refresh rate because the OS forces VSync. 

**If you have Windows 11:**
Windows 11 includes a feature that allows most games to run in borderless windowed mode without forcing VSync, enabling high-framerate streaming even if your dummy plug doesn’t support a high refresh rate. [Enable Optimizations for Windowed Games in Windows 11](https://www.elevenforum.com/t/turn-on-or-off-optimizations-for-windowed-games-in-windows-11.4943/#One)

**If you do not have Windows 11:**
- Ensure every game is in full-screen mode with VSync disabled. Be aware that many games incorrectly claim to be in full-screen mode while actually running in borderless windowed mode, and older games likely will force VSync.
- Using tools like SpecialK can help force games into borderless windowed mode, but it may be flagged as a hack tool in multiplayer games and is less effective than Windows 11's built-in feature.
- As a last resort, use the IDDSample Driver for high-resolution streaming, but it is known for performance issues and is not recommended.

### Configuring Sunshine for Dummy Plugs

It is recommended to use the scripts below because Sunshine often encounters issues when streaming on a specific display. The most common problem is no video received from the host due to various glitches in Windows that cause display names to change. Downloading the [recommended script](#monitor-swap) mentioned below will resolve this issue. Ensure you've deleted any configuration instructing Sunshine to stream on a specific monitor to prevent this issue from occurring.

This setting is configured in the Sunshine Web UI on the Configuration -> Audio/Video tab. Ensure the Output Name field is left blank.

#### Recommended Scripts

##### Monitor Swap

The script functions by disabling all monitors except for the dummy plug. As mentioned previously, it is more stable in changing the display configuration because it utilizes monitor profiles instead of display names, which can change frequently. This forces the operating system to move all programs to the dummy plug's screen. After you end the stream and the monitors are restored, they will snap back to their original positions, eliminating the need to rearrange your windows.

You can download it here: [Monitor Swap Automation Script](https://github.com/Nonary/MonitorSwapAutomation/releases/latest).

##### Auto Resolution Matching

If you need to stream across multiple aspect ratios, such as a Steam Deck at 16:10, and require the host to match that aspect ratio, using this script is recommended. It also has additional capabilities, such as setting the host to different resolutions than the client. This is particularly useful for devices like the Steam Deck, where you might want to stream at 2560x1600 but set the host resolution to 3840x2400 instead. If your hardware can handle the higher resolution, use it. The Steam Deck benefits significantly from supersampling due to its high PPI display, making increased resolution essential for smoothing out edges and enhancing quality. Similarly, the reverse can apply; for instance, you might have a mobile device and want to stream at 480p while keeping the host resolution at 4K. You can add an override for that scenario as well.

In the scenario mentioned above, I configured an override to set my host to 3840x2400 at 30Hz when streaming on my Steam Deck, which operates at 2560x1600 at 90Hz. Although my dummy plug cannot support the high refresh rate, all my games perform well with this setup, as detailed in the [Bypassing the 30Hz Refresh Rate Limit](#bypassing-the-30hz-refresh-rate-limit) section.

Download the script here: [Resolution Automation Script](https://github.com/Nonary/ResolutionAutomation/releases/latest).

##### HDR Toggler

In scenarios where not all devices support HDR, streaming with HDR disabled on the client but enabled on the host can lead to washed-out colors due to the SDR brightness setting in Windows. A potential fix is setting the SDR brightness to zero, which, although resolving the issue, makes SDR content too dim to be practical.

Download here: [AutoHDR script](https://github.com/Nonary/AutoHDRSwitch/releases/latest)

##### RTSS Limiter

As mentioned in the [Bypassing the 30hz limit](#bypassing-the-30hz-refresh-rate-limit) section, we have to disable VSYNC in order to benefit the most from dummy plugs. We also need to apply a frame rate limit on games to keep the frametimes at an even pace and eliminate microstuttering. I recommend using RTSS to do this, and I also made a script that will automatically apply a global frame rate limit in RTSS to match the stream's requested framerate. This is especially important if you have devices with odd refresh rates (like the Steam Deck's 90Hz refresh rate).

Download here: [RTSS Limiter](https://github.com/Nonary/RTSSLimiter/releases/latest)




#### Troubleshooting
If you encounter any issues with enabling HDR after successfully flashing, follow the recommended steps below:

**Steps:**
1. Reboot the computer.
   - (Optional): Backup your non-dummy plug EDID in CRU so it can be restored later.
2. Run `reset-all.exe` from CRU.
3. Run `restart64.exe` from CRU.
   - (Optional): Restore the backed up EDID you saved earlier. Do not restore the dummy plug EDID; it should read directly from the hardware EDID instead.
