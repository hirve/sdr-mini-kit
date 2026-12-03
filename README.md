# Sdr Mini Kit
 Building SDR apps by mapping IQ streams with pipes in CLI or bash scripts. 
 
## Features
* Taking IQ stream from SoapySDR, Airspy HF+ and Sound card input
* Generating IQ stream with noise or empty signal
* Transmitting internet audio streams into IQ stream
* Lowpass filtering and decimating IQ stream
* Piping streams to TCP, GQRX, Icecast, playing it as an audio
* Generating waterfall image from IQ stream
* Playing and streaming waterfall as video
* SSB demodulation
* Vintage AM radio sound effect, like https://github.com/hirve/old-radio-sound but made with a radio band simulation, that should sound better and closer to real AM radio.

## Installation
### Install dependencies
```
sudo apt install ffmpeg icecast2 sox
```
When Icecast asks to configure it say no, because we will use the config we have in the project.

### Install IQ sources
#### SoapySDR
Install it from https://github.com/pothosware/SoapySDR/

#### Airspy
If you want to get IQ stream from Airspy install their software from https://github.com/airspy

#### Sound card
You can take IQ stream from sound card stereo input, just make sure ```arecord``` command is working in your command line.

### Build C modules
Open the project root folder and run ```./build```

If you don't want to work directly with receivers, don't install their software, just run the **build** script, there will be the error like:
```
./src/sdr.c:1:10: fatal error: SoapySDR/Device.h: No such file or directory
    1 | #include <SoapySDR/Device.h>
      |          ^~~~~~~~~~~~~~~~~~~
```
It's ok, the rest of modules will compile and work.

### Starting Icecast
If you want to use Icecast, go to the **icecast** folder and run ```./start-icecast```, the port is 4625.
If you want to share the Icecast stream via Internet - don't forget to replace the **hackme** password with some stronger.

## Usage
Look into bash scripts in the ```apps/<app-name>/``` folder, copy some of them into the ```apps/<your-app-name>/``` folder and edit, or connect modules from ```bin/``` folder with pipes another way you want.
In the ```config/``` folder you can find samples of configuration files for different receivers, samplerates, and other parameters of the receiver and application.

## System requirements
Some apps can run on Raspberry Pi Zero. Other will require more calculation performance. Notice that Raspberry Pi Zero CPU bcm2835 can easily work at 1GHz so don't hesitate to overclock it.

## Thanks
* KissFFT - https://github.com/mborgerding/kissfft
* TFilter - http://t-filter.engineerjs.com/
