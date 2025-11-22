# STM32 Music Player

Mini project for an embedded systems course that plays music using buzzers connected to an STM32F103C6 microcontroller.

![Block Diagram](assets/diagram.jpg)

## Features

- Uses PWM timers to control buzzer frequency
- Song data stored as note/duration arrays in header files

## Hardware

- STM32F103C6TX microcontroller
- Buzzer connected to PWM-enabled GPIO pins
- Configured using STM32CubeMX

## Credits

Songs and implementation reference: [BuzzerMusicPlayer](https://github.com/jmelabs/BuzzerMusicPlayer)

## License

MIT
