# Introduction

this page serves as a general spot to get recomendations on what dummy plugs are used for, why you would use them over virtual solutions and also how to modify the EDID and hardware to allow HDR to be enabled in Windows.

For the most part, most HDMI 2.0 and Display Port dummy plugs will work, but it is up to the vendor or not if they want to disable the capability of being able to modify the EDID on the hardware. If you happen to purchase a dummy plug that is EDID-write locked, there is not much you can do except buy another dummy plug or if you happen to be an electrical engineer, you might be able to solder off the protection but there will be no assistance from this page on how to do that, since I am not an electrical engineer.

### My Reccomended Dummy Plugs
I have personally tested the following dummy plugs and confirmed they are not EDID write locked, meaning they will allow you to modify it and enable HDR even if it is not advertised.

1. **HDMI Dummy Plug**:
   - You can easily find this product on Amazon through the following link: [HDMI Dummy Plug](https://www.amazon.com/dp/B0C175VX1B).

2. **DisplayPort Dummy Plug**:
   - You can also locate this item on Amazon: [DisplayPort Dummy Plug](https://www.amazon.com/dp/B082J671N2).

I live in the United States, so my suggestions will be from that. If you happen to follow this guide and you found another dummy plug that is cheaper in your country, please let me know about that and I can update this guide to also suggest it for that region.

### Top Level Perks of Dummy Plugs (Virtual or Hardware)

1. **Privacy**: Since games will be streamed from the dummy display itself, it will not be visible on the host computer. All of those anime visual novel games you have can be safely streamed to your bedroom without freaking out your family.
2. **Virtual Audio**: You can also forward audio to the dummy plug. This is important because some audio outputs (such as steel series headsets) are very low volume when captured, and using a dummy plug allows you to bypass that issue. It can also be used to prevent sound from playing at your host computer while streaming.
3. **Highly Recommended on Multi Monitor Setups**: If you have a dual monitor setup, sometimes games will open on the wrong screen, or windows will open on the other screen that is not being streamed. By using a dummy plug, you can force all games to open on just the screen you are streaming, and with scripts, it will revert back to the same settings it was before the stream, remembering the previous window locations and all so you dont have to constantly move programs across your monitors everytime you come back from streaming.
4. **Stability**: Depending on your monitor, it is not unconnomon to find out that the display will go into a deep sleep, causing odd behaviors like low resolution or complete inability to stream until you wake up your monitor again, by using a dummy plug, you wont have to worry about that issue anymore.


### Main Cons of Dummy Plugs

1. **Quality**: There isn't any dummy plug or virtual solution today that is able to do 4k 120hz and 10-bit HDR without configuration and workarounds.
2. **It doesn't work out of the box**: Dummy plugs don't really work "out of the box" so to speak, and to use them effectively will require custom configuration and scripts, which this wiki will help you with doing.
3. **Monitor Restoration Limitations**: Due to limitations of the Windows API, it is not straightforward to restore monitor profiles. In certain situations, such as hard crashes or reboots before the script finishes restoring the monitor configuration, you may need to manually swap back to your main monitor using the Windows+P shortcut. Unfortunately, profile restoration only functions when you are logged in, making it prone to failure following reboots. This caveat can be avoided with automatic login, but this greatly reduces the overall security of your computer in doing so.



### What about virtual solutions?
I don't personally recommend doing that, because of many issues that I've encountered over the months of testing them.



#### Perks of Using IDD Sample Driver

1. **Full Support for Most Resolutions and Bit Depth**: IDD Sample Driver can support high resolutions and high frame rates at maximum bit depth without much limitations.
    NOTE: While dummy plugs have native limitations, such as not supporting 4K at 120fps or 10-bit HDR at 4K 60Hz, this guide provides effective workarounds. By following the steps in this section, you can still achieve a **4K 120Hz 10-bit HDR experience**, despite the inherent constraints for the vast majority of games.
2. **Its Cheap**: The only real requirement to IDD Sample Driver is Windows 11, which is ultimately the same requirement for the best dummy plug experience as well.
3. **Its Acceptable**: If you don't care about having a 100% perfectly "buttery smooth" experience while streaming, you may not mind having a flew blips here and there. Although from my experience it does have major performance issues on modern games such as Dragons Dogma 2 if ran at 4k resolution.
4. **Easily Trialed**: You can easily remove it after testing it yourself 


#### Problems with IDD Sample Driver

1. HDR is often glitchy and causes colors to be overblown until you turn it off and on again.
2. Judder: Games will often, randomly, decide to not be smooth for no apparent reason. You will pan the camera and notice frames will be dropped, and it will claim it is network related when it is not.  There are just odd behaviors with the capturing API in Windows with virtual screens, it doesn't work perfectly. This behavior is much less on 1080p/1440p streaming, but is very apparent at 4k.
3. Major problems with hybrid GPU setups or dual GPU setups: The display works fine for the first few streaming attempts, but eventually, it will attach to the iGPU or your other GPU, making streaming impossible until you reach your computer again. There is no solution to this other than disabling your iGPU via BIOS or Device Manager, which is not an option for most gaming laptops if you don't have a MUX switch.
4. Poor Performance in higher resolution setups, this is the same issue mentioned in 2, but some games may have it much worse than others.


If you do decide to go the route of using IDD Sample Driver, make sure to add 3840x2160 to the EDID using Custom resolution utility, because the default EDID only has 3840x1080 on it, which causes some games to function improperly and only give you that as a resolution option, despite you having more resolutions available in windows.


### Why do you reccomend dummy plugs over virtual ones?
Because they just work, once you have it setup there is no odd behavior like mentioned above. The streaming experience will be near perfect as if you where playing locally, if you are hypersensitive to judder, then a dummy plug is your best option.

#### Perks of Dummy Plugs vs Virtual Screens
1. **stability**: after you've done the setup, it just works for the most part. youll have far less intermittent issues comapred to virtual screens.
2. **fluidity**: streaming fluidity will be much better on a hardware solution, it is functionally equiavelnt to a real monitor, except it has no official display attached to it


#### Cons of Dummy Plugs vs Virtual Screens

1. **limited range of resolutions?**: most dummy plugs cap out at hdmi 2.0 specs, making true 4k 120hz at 10-bit imposible in the desktop environment. by desktop env, I mean like running notepad on your PC. the only way around this limitation is to essentially disable vsync, which allows games to exceed the refresh rate of the dummy plug. As such, to support 4k HDR at 10-bit you will need to configure the dummy plug to be at 4k@30hz at 10 bit, with vsync disabled. unfortunately, windows forces a vsync at the desktop and you would be hard locked to 30fps at the desktop environment, but to clarify, your games will still stream at 120fps or more without issues provided you have Windows 11 installed.

note: as I mentioned earlier, virtual screens struggle with high resolution, high framerate and bit depth as well, but they do provide an acceptable experience. If youre wanting the best experience, I personally recommend not using a virtual screen and accepting the caveats of a dummy plug since most games work just fine.
2. **Lots of workarounds required**: most dummy plgus do not support hdr out of the box, and windows does not allow you to turn on HDR with a display that does not have HDR enabled on its **hardware** edid information. We work around this issue by flashing the edid directly to the dummy plug.




### Windows Configuration
In order to benefit the most from using a dummy plug, you must have Windows 11 installed. The reasoning is because Microsoft does not offer the most important feature to Windows 10 users, which is the capability to essentially force any game to run in the new swap chain model. 

Why is it important?
Games that run in this "swap chain" will have the capability of being able to alt tab to desktop instantly,
