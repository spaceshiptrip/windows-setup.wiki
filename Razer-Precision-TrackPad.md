Other Links:
https://insider.razer.com/index.php?threads/windows-10-precision-touchpad-drivers.7372/

Look at the steps here:
https://www.reddit.com/r/razer/comments/gfahjs/how_to_get_windows_precision_touchpad_drivers_on/

```
Hello,

So I found a few walkthroughs on how to get the windows precision drivers for the razer blade 2017 14 (7700HQ), but they were all outdated and needed to put two and two together on my own, which took a while. So thought I'd save ppl the hassle of having to do it on their own if they needed to do the same thing.

You will need an external mouse for point 4.

The steps are:

Delete your synaptic drivers from device manager or from the add/remove programs menu in Windows. Restart if it asks you to.

Install this driver

Follow the steps in this link. Download the lenovo and not the softpedia drivers.

Once you have restarted, the trackpad will not work. Just head over to the driver in device manager, open it and select "roll back driver".

Windows will try to update to a new driver the next time it searches for updates. So manually search for updates, let it update, restart then repeat step 4. Windows won't try to update the driver again after that (at least until a new synaptics driver comes out, in which case you can repeat step 4 once more)

Type services.msc in your taskbar search, go to SynTPEnhService and disable it. That'll stop the synaptics driver from conflicting with the windows precision driver.

That's it, you'll be good to go.

Thank you to _DITTO_ and u/vistarshook for their suggestions on this post. It helped a lot.

It's an older laptop so who knows if there's anyone that'll need this walkthrough, but I might need it if I ever have to reinstall Windows, and thought it'd be better to post it here than to save the steps on some file in my laptop that'll benefit no one.

Hope it does good to the people who need it.
```

Link mentioned above: https://mspoweruser.com/enable-precision-touchpad-drivers-non-precision-pc/

```
atops working while you’re working with the drivers.

How to enable Precision Touchpad drivers on your non-precision PC
Open the Windows Device manager and navigate to “Mice and other pointing devices”
 Check what driver you have, it should either be Synaptics or Elan.
 Download Elan or Synaptics precision drivers from either Softpedia or Lenovo according to your configuration.
Unzip the device drivers and make a note of where you stored them
 Re-open device manager and right repeat steps 1 to 2.
 Right click on the appropriate device driver (either Synaptics or Elan) and choose “update driver.” [Note: Do not uninstall this driver, but instead install the new precision drivers over it]
 Rather than searching the web automatically for new drivers as you would normally do, choose to search your computer for driver software.
Subsequently select “Let me pick from a list of installed drivers”. Select either your Synaptics or Elan drivers and then choose “Have Disk” in the next menu.
  Browse the autorun.inf in the folder of the drivers you extracted previously and select that.
Choose either Synpatics or Elan pointing device and the click next to continue to the driver installation.
 Install the driver and reboot.
```