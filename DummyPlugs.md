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

1. **Privacy**: When streaming games from a dummy display, the content remains invisible on the host computer. This allows for private streaming of content like anime visual novels directly to your bedroom without concern for others' reactions.
2. **Virtual Audio**: Dummy plugs facilitate audio forwarding, which is crucial when dealing with low-volume audio outputs like certain gaming headsets. This setup prevents sound from playing on the host computer while streaming, thus enhancing privacy and control.
3. **Highly Recommended for Multi-Monitor Setups**: In dual monitor setups, applications may not open on the intended screen. A dummy plug ensures that all content opens on the designated streaming screen and retains window locations post-stream, reducing the hassle of repositioning programs.
4. **Stability**: Monitors can enter deep sleep modes, causing issues like reduced resolution or streaming interruptions. A dummy plug eliminates these concerns, maintaining stable display settings.

### Main Cons of Dummy Plugs

1. **Quality**: Current dummy plugs and virtual solutions require additional configuration to support features like 4K at 120Hz and 10-bit HDR.
2. **Setup Complexity**: Dummy plugs are not plug-and-play devices. Effective usage often necessitates custom configurations and scripting, which this guide aims to simplify.
3. **Monitor Restoration Limitations**: The Windows API presents challenges in restoring monitor profiles, especially after unexpected reboots or crashes. Manual adjustments may be necessary using the Windows+P shortcut. Automatic login can mitigate these issues but at the cost of reduced security.



### What about virtual solutions?

I generally do not recommend virtual solutions due to numerous issues encountered during extensive testing.

#### Perks of Using IDD Sample Driver

1. **Full Support for Most Resolutions and Bit Depth**: The IDD Sample Driver supports high resolutions and high frame rates at maximum bit depth with minimal limitations.
    - **Note**: While dummy plugs have inherent limitations (e.g., not supporting 4K at 120fps or 10-bit HDR at 4K 60Hz), this guide offers effective workarounds. By following the outlined steps, you can still achieve a **4K 120Hz 10-bit HDR experience** for most games despite these constraints.

2. **Cost-Effective**: The IDD Sample Driver is free to try, involving no initial expenses. It requires the same setup as a dummy plug, specifically Windows 11, to function optimally. Without Windows 11, your experience will be limited to 1080p at 60Hz due to performance limitations.

3. **Acceptable Performance**: If you are not overly concerned with achieving a completely "buttery smooth" streaming experience, you might tolerate occasional minor blips. However, based on my experience, the IDD Sample Driver exhibits significant performance issues in modern games like Dragon’s Dogma 2 at 4K resolution.

4. **Easy to Trial**: The IDD Sample Driver can be easily removed after testing, allowing you to try it without long-term commitment. 

#### Problems with IDD Sample Driver

1. **Glitchy HDR**: HDR functionality can be unstable, often causing colors to appear overblown. This issue usually requires turning HDR off and on again to resolve.
2. **Judder**: Games may experience unexpected smoothness issues, such as noticeable frame drops when panning the camera. These issues are often incorrectly reported as network-related. This behavior is more pronounced at 4K, though it occurs less frequently at 1080p or 1440p due to limitations with the virtual screen's capturing API in Windows.
3. **Issues with Hybrid or Dual GPU Setups**: In systems with multiple GPUs, the IDD Sample Driver may initially function well but can later default to using the integrated GPU (iGPU) or the secondary GPU, disrupting streaming. This issue often requires physical access to the computer to resolve, such as disabling the iGPU through the BIOS or Device Manager—an impractical solution for many gaming laptops without a MUX switch.
4. **Poor Performance at Higher Resolutions**: Similar to the judder described, performance issues are more severe at higher resolutions, with some games suffering more than others.

**Note**: If you choose to use the IDD Sample Driver, it's crucial to manually add a 3840x2160 resolution to the EDID using a Custom Resolution Utility. The default EDID typically only includes 3840x1080, which can restrict some games to this lower resolution despite higher options being available in Windows settings.


### Why do you recommend dummy plugs over virtual ones?

Dummy plugs offer a seamless streaming experience once properly set up, significantly reducing odd behaviors and performance issues that are often seen with virtual solutions. For users who are particularly sensitive to inconsistencies in display smoothness, such as judder, dummy plugs provide a superior experience that closely mimics local gameplay, ensuring an almost perfect replication of the intended visual performance.

#### Perks of Dummy Plugs vs Virtual Screens

1. **Stability**: Once set up, dummy plugs generally operate without intermittent issues, unlike virtual screens.
2. **Fluidity**: The streaming experience with dummy plugs is smoother and more consistent, akin to using a real monitor, though without an actual display attached.

#### Cons of Dummy Plugs vs Virtual Screens

1. **Limited range of resolutions**: Most dummy plugs are limited to HDMI 2.0 specifications, which restricts them to less than true 4K 120Hz at 10-bit color in a desktop environment (e.g., running applications like a code editor or browsing the internet). To overcome this limitation, you can disable VSync, allowing games to exceed the dummy plug’s refresh rate limitations. For 4K HDR at 10-bit, set the dummy plug to 4K@30Hz with VSync off. Note that Windows forces VSync in the desktop environment, capping it to 30 FPS, but the vast majority of games will still stream at 120 FPS or more without issues on Windows 11.

2. **Workarounds required**: Most dummy plugs do not support HDR by default. Windows does not permit enabling HDR unless the display's hardware EDID information supports HDR. This issue can be circumvented by flashing the EDID directly to the dummy plug.

Note: Virtual screens also struggle with high resolutions, frame rates, and bit depth but can still provide an acceptable experience. However, for optimal performance, using a dummy plug is recommended despite its limitations, as most games function adequately.


### Windows Configuration

To maximize the benefits of using a dummy plug, it is recommended to use Windows 11. This recommendation is due to the enhanced support for gaming features in Windows 11, which are not available in Windows 10.

#### Why is it important?

##### Requirement for Dummy Plugs

Many older games lack a true fullscreen mode, which is crucial for disabling VSync. Disabling VSync allows you to circumvent the refresh rate limitations imposed by dummy plugs. While modern games generally support the new swap chain model (a modern equivalent of fullscreen), older games do not. Without this feature, older games inherit the desktop's refresh rate and enforce a mandatory VSync, limiting the game's framerate. In such cases, it's advisable to opt for a lower resolution to maintain a higher refresh rate instead.

The "Optimize windowed games" feature in Windows 11 allows older games that use borderless windowed mode to operate as if they are in true fullscreen mode. While there are third-party tools like SpecialK that attempt to replicate this functionality, they are not as effective and can be risky to use in multiplayer games due to potential flagging as a hack since they inject into DirectX.

##### Requirement for IDD Sample Driver

The IDD Sample Driver has several performance issues that are resolved in the HDR version available exclusively on Windows 11. Although it is possible to install the IDD Sample Driver on Windows 10, it generally performs poorly at 4K, restricting you to 1080p at 60Hz in most cases.

For those unable to upgrade to Windows 11 or use alternatives like SpecialK, relying on modern games that support the new swap chain model is necessary. However, an upgrade will become increasingly essential as Microsoft phases out Windows 10 over the next few years.


### Configuring Sunshine for Dummy Plugs
While Sunshine supports the capability of selecting a display for streaming setup, it is generally not recommended to use this feature due to known issues with how Windows manages display names. Specifically, Sunshine attempts to match the display by name, but these names frequently change due to Windows glitches, causing instability. This results in Sunshine attempting to set up streaming on a display that has been renamed, ultimately leading to streaming failures.

Instead, I recommend using scripts to switch to your dummy plug, as they offer greater stability by restoring monitor settings, which helps maintain consistent display names, thereby avoiding intermittent changes.

I have developed a script that automatically switches to your dummy plug (whether virtual or hardware). You can download it here: [Monitor Swap Automation Script](https://github.com/Nonary/MonitorSwapAutomation/releases/latest).

I also offer other useful scripts, particularly for devices that do not share the same aspect ratio as the host.

#### Auto Resolution Matching
This script automates the process of matching the host's resolution to the client's, and configures overrides crucial for hardware dummy plugs. This allows the client to stream at a higher frame rate than the host's capabilities.

For example, I configured an override to set my host to 3840x2400 at 30Hz when I stream on my Steam Deck, which operates at 2560x1600 90Hz. Although my dummy plug cannot support the high refresh rate, all my games perform well with this setup (as outlined in the section "Requirement for Dummy Plugs").

Download here: [Resolution Automation Script](https://github.com/Nonary/ResolutionAutomation/releases/latest).

#### 10-bit Color and HDR Toggler
In scenarios where not all devices support HDR, streaming with HDR disabled on the client but enabled on the host can lead to washed-out colors due to the SDR brightness setting in Windows. A potential fix is setting the SDR brightness to zero, which although resolving the issue, makes SDR content too dim to be practical.

Installing this script configures your host to disable HDR if the client lacks support, effectively addressing the issue of washed-out colors.

It is still beneficial to activate HDR on clients that lack HDR support to enable 10-bit color and reduce color banding, though. 






### Enabling HDR Support on DisplayPort/HDMI Dummy Plugs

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


By following these steps, you should be able to enable HDR on a dummy plug, allowing Windows to recognize and use HDR capabilities through the modified EDID.