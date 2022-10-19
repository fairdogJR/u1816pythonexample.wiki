Welcome to the u1816pythonexample.
#Tim Fairfield Keysight  Oct 17 2022
#tested with python 3.8.3
#('32bit', 'WindowsPE')
<p># make sure you are using 32-bit Python and that pythonnet is installed i.e pip install pythonnet</p>
#if either of these are not met you will get a missing clr reference
****# ## ### ****
#dependencies 32-bit python, pythonnet
#this was tested with a single U1816E switch box you can run more than 1 just use the instrument list and tease out the model and serial number pairs for each

Make sure you install the complete U1816E Soft front panel. All code examples are there except python
look here on the product page:

https://www.keysight.com/ca/en/support/U1816E/usb-coaxial-switch-dc-to-50-ghz-dual-sp6t.html#drivers
(or go to the product page and visit technical support and select the firmware/drivers software tab
https://www.keysight.com/ca/en/product/U1816E/usb-coaxial-switch-dc-to-50-ghz-dual-sp6t.html )


One of my customers also tested with 64 bit dll with success. 

If you want to use the 64 bit dll you will find it in "C:\Program Files (x86)\Keysight\U1816x\Dll", after you have installed the soft front panel:

HOWEVER: One VERY important thing is the default directory "C:\Program Files (x86)\Keysight\U1816x\Dll" for the software will not work with python (DLL wont be found). because windows security restricts access , the Newer win 10 release does not allow user apps to access this space for some reason. When you move the dll to a user-created directory then the problem goes away

Manual for this is here and there is a software section near the end of the manual https://www.keysight.com/ca/en/assets/9018-03932/user-manuals/9018-03932.pdf



![image](https://user-images.githubusercontent.com/11721205/196254163-4c0de8c4-82a9-4ad1-8f46-7e553c77cbc2.png)



<img width="507" alt="Snag_19f631f6" src="https://user-images.githubusercontent.com/11721205/196714633-830b35e1-370f-4507-99b5-13b596235c6f.png">




example Run:


![image](https://user-images.githubusercontent.com/11721205/196255174-316e3631-a389-4d49-82e4-74251d7d8ca5.png)

![2022-10-17_14-42-46](https://user-images.githubusercontent.com/11721205/196257278-6e68c350-3b9d-48e9-956e-445848f904e7.gif)
