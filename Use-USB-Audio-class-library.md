Define USE_USB_FS as C/C++ Build>Settings>Symbols (Defined Symbols (-D)) ou C:C++ General>Paths and Symbols>tab Symbols

Add Include path to STM32_USB_Device_Library/Core/Inc and STM32_USB_Device_Library/Class/AUDIO/Inc in C++ General>Paths and Symbols>tab Includes

Add USB source files in Resources>Linked Resources for usbd_audio_if.c, usbd_conf.c, usbd_desc.c, and all USB middleware sources from USBD_core and USBD>Class>Audio 

Add stm32f4xx_hal_pcd_ex.c in Resources>Linked Resources