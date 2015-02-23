#Tutorial and Help on How to install DD-WRT
This page assumes you have decided to be bold, and not buy a Buffalo Tech router that comes pre-installed with DD-WRT. 



###1. Choose a router. You have 3 basic options:

  i. Use a router you already own

  ii. Buy a router online

  iii. Buy a router in a store.

####i. Look to see if the router (that you already own) model and version number is on the supported list:

Make sure you look to see that the VERSION of your router is supported. The version number is usually printed on the bottom or back of the router, next to the model number.

You want to make sure your router in on this list:

http://www.dd-wrt.com/wiki/index.php/Hardware-specific

There is a search tool that can sometimes help you find your router on that Hardware-specific list:

http://www.dd-wrt.com/site/support/router-database

If not listed on the Hardware-specific list, it might be possible to use the router, but it is outside the scope of this tutorial. Either buy a new router or read the dd-wrt wiki and improvise.


####ii. Buy a new router online. Use one of the routers listed:

http://www.dd-wrt.com/wiki/index.php/Firmware_FAQ#Which_router_should_I_buy.3F

####iii. Buy a router in a store.

Use http://www.dd-wrt.com/site/support/router-database to find a router in the store that is supported. Note that new routers are usually NOT supported. Try find an older model.


###2. Find your router specific installation instructions using the hardware specific wiki.

http://www.dd-wrt.com/wiki/index.php/Hardware-specific

For example, if you own a Linksys WRT54G version 3.0, you would end up on this page:
/wiki/index.php/Linksys_WRT54G_v3.0

Note that sometimes the router database information does not match the hardware specific wiki on instructions or which downloads to use. If that happens, use the wiki.

One key term you should know: the definition of a "Hard reset", or 30-30-30 reset.

    "To do a 30-30-30 reset you must push the reset button with your router powered on. Hold it for 30 seconds with the router powered on. STILL holding it, pull the power cord for 30 seconds. Still holding it, plug the power back into your router and continue to hold the reset button for 30 more seconds. You will have held the button for a full 90 seconds without releasing it."

###3. (Recommended but harder) Read background information on how to install DD-WRT safely.

There is a ton of data collected onto a single page called the "peacock thread", but the page can be a bit overwhelming for a new person.

https://secure.dd-wrt.com/phpBB2/viewtopic.php?t=51486

You are strongly encouraged to read this entire thread by the DD-WRT community, but if you find it confusing, stick to the hardware specific wiki.

The key data on the peacock thread is:

    a. Router specific data. Do a search in this peacock thread for your router. 

Rarely, there are instructions or warnings in this thread that are not on the hardware specific wiki. In general, the hardware specific wiki is updated to reflect any data in the peacock thread, but sometimes something is missed regarding how to do a reset or what files to download.

    b. The definition of a "Hard reset", or 30-30-30 reset.
"To do a 30-30-30 reset you must push the reset button with your router powered on. Hold it for 30 seconds with the router powered on. STILL holding it, pull the power cord for 30 seconds. Still holding it, plug the power back into your router and continue to hold the reset button for 30 more seconds. You will have held the button for a full 90 seconds without releasing it."

This "hard reset" can be different depending on your router, so do a quick search.

    c. What to do if things go wrong. 

If you have trouble, read the peacock page in detail and your problem could be on it.

    d. How to use tftp.exe if needed

If your Hardware specific instructions include "tftp.exe", read up on how to use tftp.exe, and also at (http://www.dd-wrt.com/wiki/index.php/Tftp_flash)

    e) The general instructions that most Hardware specific instructions are based on:
*
i.Set your computer to a static IP of 192.168.1.8. (or to whatever subnet the router is on) Disable all firewalls and security. Disable wireless on your computer and only have the router connected to the flashing computer by the ethernet cable between the two. 

ii. Hard reset prior to flashing. Wait. Check for password page on re-login and change password. 

iii. Flash firmware. You should use the dd-wrt webgui upgrade page except if you have a belkin router. (For belkin use tftp.exe to flash) 

iv. Wait...at least three minutes. Lights should return to normal. See important2, below. Failing to wait is how most people brick their routers. 

v. Do a power cycle of the router. (Unplug the cord, count to 30 and plug it back in.) 

vi. Wait for the lights to return to normal usually about 2 minutes. 

vii. HARD reset again. Wait. Check for the password page and re-login to change the password. Then you can reconfigure your settings manually. 

vii. Once configured set your computer back to autoIP and autoDNS. *

    f) Instructions on how to post a question on the DD-WRT forums.



####4) Download the files AND the instructions to your computer.

Once you have read the hardware specific page for your router, download the recommended files and make sure you understand each of the steps.

There are a lot of terms, so re-read the hardware specific page until you are sure you understand each step.

Note that there are often times a lot of optional instructions for how to upgrade, or what to do to revert to original settings.

Make sure you understand the basic steps for JUST flashing the initial build. 

Now, copy just the steps you need to a text file on your computer. (You can also save the entire instructions page to your computer for reference)

Once you start to flash your router you will lose access to the internet, so make sure you have your notes somewhere local so you won't lose your notes as soon as you start!

When ready, follow the instructions and you'll have a router with DD-WRT installed!