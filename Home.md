Welcome to the UWP_GPIO wiki!

In this repository I created a simple example on how to enhance hardware capabilities with C# Code; 

On the Hardware side, to provide you with some context, I was using two experimental LED (diodes), one yellow, and one RGB which actually can output red, green or blue, or any combination of those colors. so the RBG, is used as three distinct Leds for the purpose of this example; lets call them R (red), G (green) and B (blue). The hardware is linked to the Raspberry Pi via a GPIO extended cable and a solder-less breadboard. Each of the leds (yellow, R, G and B) are connected to different pins of the Raspberry Pi GPIO controller. We also added a push button (very limited "electronic" capabilities, push or release).

Let's move to the environment, and a few of the challenges I faced with the early versions of Windows 10 IOT Core:

- Install Windows 10 IOT Core on your SD card, if you google for it, you'll get some decent results from Microsoft and that way you'll always get the most latest and stable version from MS. I've had a few issues with the early versions of the OS, some easy to fix during installation or with hardware  and peripherals compatibility (Wifi); here is a link to a page with the compatible hardware/peripherals so that you don't make the mistake i made with a non-compatible Wifi dongle: https://ms-iot.github.io/content/en-US/win10/SupportedInterfaces.htm
- You need a PC running the latest of Windows 10
- Visual Studio 2015 Update 1 if you want to be able to remote debug the app available on this repository 
- The Raspberry Pi and the PC needs to be on the same network, wired or through wireless connectivity
- If you are unable to deploy to the Raspberry Pi because of an error saying it can't find the remote debugger, you are likely to be missing a folder (may have been deliberate by MS on the latest Win10 build); Someone posted about a "non-Official" way to fix this here: http://goo.gl/hvVSQH


The code:

I have created a blank UWP app (did it with UI, but was not required as I only used it for other tests initially); it has only one page, and for the purpose of the app i put all the code logic in the MainPage.xaml.cs.

you can see a 'using Windows.Devices.Gpio;' statement which is the API for interacting with the Rapsberry PI GPIO controller; 

I named the hardware components explicitly along with the GPIO pin they're associated with:
'yellowLedPin_5'
'rgbLedPin_6'
'rgbLedPinp_13'
'rgbLedPin_17'
'buttonPin_27'

You can look for code that interacts with each of them but I'll focus on the main goal here which is to enhance the push button and use it as a switch to put and keep specific components or a process in a certain state (like a normal wall switch).

The way I manage to make this happen is by taking advantage of the Multithreading references that you can find on the .Net core framework and more specifically the Task Parallelism features. if you are not familiar with Multithreading and Parallel Tasks, you should look for references online to get a brief understanding.

I registered an event handler for the push button actions:

'buttonPin_27.ValueChanged += ButtonPin_27_ValueChanged;'

I implemented the event handler ButtonPin_27_ValueChanged which passes the action sent by the button as a parameter to the event handler.

In this method, I use a Task (running in the background) to continuously switch on and off in a random order the different diodes, the "led ballet"; as this method is triggered on both push and release actions (falling and rising states) I only query for push, as i want to use the button as a switch; so I am only interested by push actions as the release of the button should change the state of the LEDs.  Within the task, I create an infinite loop orchestrating the "led ballet"; the way i went to be able to stop this is by checking 

