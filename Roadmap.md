With the release of a stable 1.0 release of Terminix I expect I'll be slowing down the release cycle and concentrating on some of the bigger items that I've been wanting to tackle. In order of priority, here is what I plan to be working on next:

* A couple of minor improvements/fixes that didn't make it into 1.0
* Submit a patch to the VTE project to support a [custom escape OSC sequences](https://bugzilla.gnome.org/show_bug.cgi?id=734823). This is required to support various iterm2 style features such as switching profiles automatically, GUI history support, badges, etc. Assuming I can get the patch accepted, work on those features either in VTE or in Terminix.
* Add support for Badges ala iterm2, may require another patch to VTE
* Incorporate framework style support into Terminix for receiving and sending DBus messages.