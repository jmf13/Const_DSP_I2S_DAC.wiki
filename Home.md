Welcome to the Const_DSP_I2S_DAC wiki!

# Stm32 audio libraries:
* [CMSIS DSP Lib](http://www.keil.com/pack/doc/CMSIS/DSP/html/index.html)
* [stm32-audio100a](http://www.st.com/en/embedded-software/stm32-audio100a.html)
* X-CUBE-AUDIO-F7 ??

# Reference documents

# Reference projects 
* [Realtime-Audio-DSP Tutorial with the ARM STM32F4-Discovery Board](http://www.christoph-lauer.de/archives/11669)
* [http://www.henryaudio.com/open-source.php](Henry Audio)
* [Pavouk's audio widget USB to I2S](http://www.pavouk.org/hw/audiosystem20/en_at32uc3a3256usbi2s.html)
* [Roman Async USB on stm32](http://we.easyelectronics.ru/electro-and-pc/asinhronnoe-usb-audio-na-stm32.html)

# Pitfalls

* the priority of the Tick_INT in stm32f4xx_hal_conf.h must be 0, and not 0x0F
* Variables that are modified in interrupt routines must be volatile, or it seems that the compiler performs optimizations that prevent the correct evaluation of conditions.

# Modified files for Async USB:
usbd_audio.c this is the core file for the job
usbd_conf.c for activating the SOF event

# Miscellaneous
* [Ring buffer example 1](http://www.embedded.com/electronics-blogs/embedded-round-table/4419407/3/The-ring-buffer)
* [Ring buffer example 2](http://c.learncodethehardway.org/book/ex44.html)
