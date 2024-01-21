The *Amstrad PC* software has been demonstrated to work on *single-board computer* (SBC) in particular the [Odroid](https://www.hardkernel.com/), a device series very similar to the *Raspberry Pi*

The ambition was to run the emulator in fullscreen on a FullHD monitor (1080p) with image smoothing (bilinear effect), full-gate array and monitor effect enabled. This was impossible using the original *JavaCPC* emulator as its rendering performance proved too poor (4fps) and choking the emulated *Processor*



## Odroid

I successfully tested *Amstrad PC* on the Odroid C4 and on the more powerful Odroid N2+

`Odroid C4`

- Quad-core Cortex-A55 CPU (2.0Ghz without thermal throttling)
- Mali-G31 GPU
- 4GB of DDR4 RAM

![Odroid C4](https://github.com/jandebr/amstradPc/blob/main/docs/sbc/odroidc4.jpg)


`Odroid N2+`

- Quad-core ARM Cortex-A73 CPU (2.4Ghz without thermal throttling)
- Dual-core Cortex-A53 (2.0Ghz without thermal throttling)
- Mali-G52 GPU
- 4GB of DDR4 RAM

![Odroid N2+](https://github.com/jandebr/amstradPc/blob/main/docs/sbc/odroidn2plus.jpg)


I ran the *Amstrad PC* with OpenJDK on a few Linux distros including those offered by [Hardkernel](https://www.hardkernel.com/) and this worked out quite well. However I found that when connected over HDMI with a 4K capable monitor (TV), the desktop resolution would be fixed to 4K as well, resulting in the rendering and input responsiveness being too slow

A better support for HDMI comes with the Arch Linux ARM distros from [Archdroid](https://archdroid.org/). I could set and fix the desktop resolution to 1080p (upscaling if any by the external monitor device). I chose the *Xfce* desktop environment because it is very lightweight. To achieve the good fullscreen performance, the setting `display.render.delegate` must be set to `canvas` (see [settings](Config-javacpc.ini#performance-settings))

> It seems there is not much GPU hardware optimization from Java on the Odroid, making the *classic* rendering strategy not a good option. The *canvas* rendering strategy on the other hand is more heavy on CPU but Odroid's multi-core CPU is well equiped to handle that

One problem with the Arch Linux ARM distros is that by default multiple audio sources in Java is broken and so *Amstrad PC* wouldn't make any sound. A solution is provided thanks to Keith Packard in his blog post [Java Sound on Linux](https://keithp.com/blogs/Java-Sound-on-Linux/). In short, one has to enable user-space mixing on ALSA with the 'dmix' plugin. With the sound card having number 0 in the Odroid, the needed configuration in `/etc/asound.conf` is as follows

```
pcm.!default {
    type plug
    slave.pcm "dmixer"
}

pcm.dmixer  {
    type dmix
    ipc_key 1024
    slave {
        pcm "hw:0,0"
        period_time 0
        period_size 1024
        buffer_size 4096
        rate 44100
    }
    bindings {
        0 0
        1 1
    }
}

ctl.dmixer {
    type hw
    card 0
}

ctl.!default {
    type hw
    card 0
}
```

Wireless joystick connectivity is possible using a Bluetooth USB adapter (neither Odroid model has an on-board Bluetooth receiver)

> The Linux distro comes with the *Blueman* Bluetooth manager, which can be invoked from the *Amstrad PC* Joystick settings

To further enhance the experience of a standalone emulator, I set the [entertainment](Run-modes#entertainment-mode) run mode, made *Amstrad PC* to run at startup, shutdown the machine on termination with a shell script (see [power off](Config-javacpc.ini#power-off) settings) and customized the Odroid casing :-)

![Odroid N2+ custom casing](https://github.com/jandebr/amstradPc/blob/main/docs/sbc/odroidn2plus-cpc464.jpg)
