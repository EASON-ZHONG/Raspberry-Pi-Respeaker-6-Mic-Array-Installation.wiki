# Introduction
The ODAS(Open embeddeD Audition System) is a library dedicated to perform sound source localization, tracking, separation and post-filtering. The detail introduction of [ODAS project](https://github.com/introlab/odas) can be found in github. Based on this project and some hardware, we can conduct some interesting functions on Embedded Device. And in this article, we performed those functions(sound source localization, tracking, separation and post-filtering) on RaspberryPi-4B.
## Requirement and Reference
List of hardware requirement:
1. RaspberryPi 4B

2. Respeaker-6-Mic-Array
![](https://files.seeedstudio.com/products/107990055/01.png)
Reference:

[ReSpeaker 6-Mic Circular Array Pi HAT](https://wiki.seeedstudio.com/cn/ReSpeaker_6-Mic_Circular_Array_kit_for_Raspberry_Pi/)
## Get Start
The assembly process of 6-Mic-Array and initial setting of RaspberryPi can be found in official web [ReSpeaker 6-Mic Circular Array Pi HAT](https://wiki.seeedstudio.com/cn/ReSpeaker_6-Mic_Circular_Array_kit_for_Raspberry_Pi/). You just need to follow the step and it is easy to complete for those steps.

![](https://files.seeedstudio.com/wiki/Bazaar_file/107990055/img/6-mic_array_assemble.gif)

However, if you want to implement those functions on RaspberryPi, there are lots of traps in the following steps.
### **Step 1. Install seeed-voicecard driver**
`> sudo apt-get update>sudo apt-get upgrade > > > `

**Note: **If you are the user from China, please notice that do not use the mirror source of TsingHua University, since the package update is not immediately  enough, and some error may happened in following steps. installation



### **Step 2.Check the Sound Card**


***
## Realtime Sound Source Localization and Tracking