Disclaimer: I have no relation with ST, so don't hesitate to challenge my statements: it may avoid spending precious time.

I feel that stm32 Nucleo platform (http://www.st.com/content/st_com/en/...oductId=LN1847) is good for DIYaudio applications because it provides an interesting and maybe unique combination of:
*Nucleo development boards, that are cheap (20 to 30$) and expose all the pins of the processor. The user can use all the features of the processor without having to develop custom boards or being limited by the designers of existing boards,
*Chip with multiple digital audio interfaces (I2S, Spdif, TDM, almost all other serial audio interfaces). On a chip, you can have up to 8 of them (16 channels), and with generic interfaces like USB (including audio USB) , Ethernet
*DSP functions,
*I2C control of other digital devices,
*Hardware Abstraction layer to help portability of the code and libraries from one processor or board to another,
*A fast evolving processors familly, widespread in industry
*Usage of common ARM Cortex cores ease the portability of the code to MCU of other manufacturers (common development tool chain, common libraries,
*Free development toolchain (not perfect, but free)


Digital audio friendly, versatile, open, cheap, obsolescence resistant, no specific board to develop and manufacture: appealing, no ?

What is not so good:
*(very) Little community,
*To be programmed in C (some will like that),
*Not as much power as a real DSP (maybe yet, but more and more powerfull devices proposed and is alrready sufficient for lot of applications)

With the suitable simple Open Source Libraries or code templates, it seems to me that it could be the Swiss Army Knife of audio applications:
*Fit the specific interface needs of one's application,
* Glue together the needed audio components (ADC, DAC, FDA, MICs…),
*Mix/Filter/crossover qall data as needed,
*Stay with development board or implement in a dedicated board...

SBC are OK as long as you can cope with one digital audio interface (except BBB with specific driver).

USB to I2S interfaces are OK as long as you just want to use them as an interface and have no DSP management to achieve.

DSP boxes are often focused on one interfacing schema: only analog , or only Spdif, or only I2S… Most of the products are not open. Some may be expensive.

Xmos products looks great, but how much is the entry ticket price ?

Analog device SigmaStudio looks great, but can we have USB or ethernet input ? freeDSP is great and proposes at the moment 2 analog in => 4 analog out. What about other needs?

Please challenge:
*Other development boards/platform to consider (please give the entry price ticket)?
*Show stoppers for high level audio?
*Not interesting for the DIYAudio community because…

I'm presently working on a proof of concept Asynch USB => DSP => multiple Spdif for a multi amp project. I will share the sources.