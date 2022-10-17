Welcome to the u1816pythonexample wiki!



![image](https://user-images.githubusercontent.com/11721205/196254163-4c0de8c4-82a9-4ad1-8f46-7e553c77cbc2.png)


'''you can peek at the object to see commands but here is a list
Use the Windows dll documentation for more info but some basic uses are below

AutoCycling = {MethodBinding} <bound method 'AutoCycling'>
ClearRelayCount = {MethodBinding} <bound method 'ClearRelayCount'>
Close = {MethodBinding} <bound method 'Close'>
CyclingControlState = {MethodBinding} <bound method 'CyclingControlState'>
Equals = {MethodBinding} <bound method 'Equals'>
Finalize = {MethodBinding} <bound method 'Finalize'>
GetCyclingControlState = {MethodBinding} <bound method 'GetCyclingControlState'>
GetHashCode = {MethodBinding} <bound method 'GetHashCode'>
GetRFPath = {MethodBinding} <bound method 'GetRFPath'>
GetRFPath2 = {MethodBinding} <bound method 'GetRFPath2'>
GetRelayCount = {MethodBinding} <bound method 'GetRelayCount'>
GetType = {MethodBinding} <bound method 'GetType'>
Initialize = {MethodBinding} <bound method 'Initialize'>
InstrumentFirmwareRevision = {MethodBinding} <bound method 'InstrumentFirmwareRevision'>
InstrumentList = {MethodBinding} <bound method 'InstrumentList'>
InstrumentModel = {MethodBinding} <bound method 'InstrumentModel'>
MemberwiseClone = {MethodBinding} <bound method 'MemberwiseClone'>
Overloads = {ConstructorBinding} Agilent.U1816x.AgU1816x()
RFPATH = {MethodBinding} <bound method 'RFPATH'>
RFPATH2 = {MethodBinding} <bound method 'RFPATH2'>
ReferenceEquals = {MethodBinding} <bound method 'ReferenceEquals'>
SerialNumber = {MethodBinding} <bound method 'SerialNumber'>
StatusEnum = {CLR Metatype} <class 'Agilent.U1816x.StatusEnum'>
ToString = {MethodBinding} <bound method 'ToString'>

'''

example Run:


C:\Users\fairfiel.KEYSIGHT\PycharmProjects\m8070bestpractice\pygametests\Scripts\python.exe "C:\Users\fairfiel.KEYSIGHT\AppData\Local\JetBrains\PyCharm Community Edition 2021.3.2\plugins\python-ce\helpers\pydev\pydevconsole.py" --mode=client --port=51808
import sys; print('Python %s on %s' % (sys.version, sys.platform))
sys.path.extend(['D:\\documents m2\\code\\python projects\\u1816eswitchexample', 'D:/documents m2/code/python projects/u1816eswitchexample'])
PyDev console: starting.
Python 3.8.3 (tags/v3.8.3:6f8c832, May 13 2020, 22:20:19) [MSC v.1925 32 bit (Intel)] on win32
runfile('D:/documents m2/code/python projects/u1816eswitchexample/main.py', wdir='D:/documents m2/code/python projects/u1816eswitchexample')
3.8.3
('32bit', 'WindowsPE')
instruments found [model,serial]: ['U1816E,MY641410001']
Running auto cycle test...
switch settings sw1:1  sw2:1
switch settings sw1:6  sw2:4