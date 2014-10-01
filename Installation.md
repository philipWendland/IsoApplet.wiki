This page describes how to install the applet onto a JCOP card using [GPShell](http://sourceforge.net/projects/globalplatform/). You can also use other tools, e.g. [GPJ](http://sourceforge.net/projects/gpj/).

GPShell uses script files to specify which operations to perform. The following script file will (most likely) install IsoApplet on your JCOP smartcard. Note that you have to place the pki.cap file in the exact same directory.

**Attention!** Most smartcards will be locked (i.e. destroyed) after a certain amount of failed attempts to open a secure channel! 

```
mode_211
enable_trace
enable_timer
establish_context
card_connect
select -AID a000000003000000
open_sc -security 1 -keyind 0 -keyver 0 -mac_key 404142434445464748494a4b4c4d4e4f -enc_key 404142434445464748494a4b4c4d4e4f
install -file pki.cap -instParam 00 -priv 0
card_disconnect
release_context
```

If you have other cards or if this does not work, the first place to visit would be the [GPShell wiki](http://sourceforge.net/p/globalplatform/wiki/Home/).

If the installation was successful, you can start [initializing the applet](https://github.com/philipWendland/IsoApplet/wiki/Initialisation).