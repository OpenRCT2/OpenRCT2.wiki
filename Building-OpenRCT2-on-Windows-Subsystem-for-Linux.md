# Building
See [[building OpenRCT2 on Linux]].

# Execute
Download and install: https://vcxsrv.com/ (follow the step-by-step installation guide). This will allow WSL to launch graphical applications. If the X server is running and OpenRCT2's window still won't show up, try the command `export DISPLAY=:0` before attempting to launch the game.

If you want audio, download and extract: https://www.freedesktop.org/wiki/Software/PulseAudio/Ports/Windows/Support/

Add the following to `etc/pulse/default.pa` where you extracted PulseAudio:
```bash
load-module module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1
```
If you want to prevent the audio server from exiting some time after disconnecting, add the following to `etc/pulse/deamon.conf`:
```
exit-idle-time = -1
```
Install PulseAudio on WSL by:
```bash
$ sudo add-apt-repository ppa:therealkenc/wsl-pulseaudio
$ sudo apt-get update
$ sudo apt-get install pulseaudio libpulse0
```
Save the following at `/usr/local/bin/openrct2-wsl` and make it executable with `chmod +x /usr/local/bin/openrct2-wsl`:
```bash
#!/bin/bash -e
/mnt/c/Program\ Files/VcXsrv/vcxsrv.exe :99 -swrastwgl &
/mnt/c/Program\ Files\ \(x86\)/Pulseaudio/bin/pulseaudio.exe &
```
Save the following at `/usr/local/bin/openrct2` and make it executable with `chmod +x /usr/local/bin/openrct2`:
```bash
#!/bin/bash -e
DISPLAY=:99 PULSE_SERVER=tcp:localhost ./openrct2
```
Launch OpenRCT2 by:
```bash
$ openrct2-wsl
$ openrct2
```

# References
* https://blog.jessfraz.com/post/windows-for-linux-nerds/
* https://brianketelsen.com/blog/i3-windows/
* https://gist.github.com/ctaggart/68ead4d0d942b240061086f4ba587f5f
* https://github.com/Microsoft/WSL/issues/486
