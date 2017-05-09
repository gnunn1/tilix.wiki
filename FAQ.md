Here are the frequently asked questions users typically ask about Tilix.

### General

##### Is there a 32 bit version available?

At this time there is no 32 bit version of Tilix available. Building and testing on 32 bit is a significant effort that we'd rather devote to development. The number of people using 32 bit Linux on the desktop is rather small and shrinking all the time so we feel it's the right choice at this time. Having said that, if people want to build and test Tilix on a 32 bit platform we'd be happy to accept any PRs to fix 32 bit issues.

At this point as of 17 July 2016, one PR that hopefully allows Tilix to compile and run as a 32 bit application has been accepted, however as per above no official project testing/support is being done to support this.

##### Why use D instead of &lt;insert language&gt; here

My background is in Java and J2EE and while I do some Python programming (via Jython), I have a preference for statically typed languages in the C family. I've played around with D in the past and have been impressed with it's language design and efficiency in comparison and coming from Java it was relatively easy to learn. Finally, D has a very complete GTK binding in the form of [GtkD](http://www.gtkd.org) whereas other languages I considered (Go and Rust) do not.

### User Interface

##### Why are the terminal title bars so large?

Tilix complies with the Gnome HIG and the UI of Tilix is inspired by [Gnome Builder](https://wiki.gnome.org/Apps/Builder). There is an option in Preferences to either shrink the terminal title bars or hide them completely.

##### Why aren't sessions displayed as tabs?

While we don't have anything against a tabbed user interface, we really wanted to try something different with Tilix. Most text editors use tabbed interfaces for navigating between open files, Gnome Builder is trying something different in this regard and we were curious to see how well this would work for a terminal emulator.

This was discussed as part of [Issue #12](https://github.com/gnunn1/tilix/issues/12) which has been closed, there are no plans to support tabs in the future.

##### When I split a terminal it starts in the home directory instead of inheriting the directory

In Tilix the intention is that a split terminal should open in the same directory as the terminal that was split. The issue is caused by an issue in VTE configuration. This [page](https://github.com/gnunn1/tilix/wiki/VTE-Configuration-Issue) has more information on the issue and how to correct it.

##### Is it possible to use the new overlay scrollbars introduced in Adwaita?

No, unfortunately using those require the use of a GTKScrolledWindow which is not supported by the VTE widget as per [upstream](https://bugzilla.gnome.org/show_bug.cgi?id=760718).

##### How come my scrollbars are not transparent like in Adwaita?

Making scrollbars transparent requires CSS specific to that theme. At this time only Adawita, Ambiance, Radiance and the author's personal theme, Lavender, are supported.

##### Where is the option to get the cool colored prompts like in the screenshots?

That comes from [powerline](https://github.com/powerline/powerline) and is not something Tilix provides.

##### What variables are supported in custom terminal titles?

The following variables are supported:

Variable | Description
-------|------------
${title} | The title of the terminal
${iconTitle} | The icon title of the terminal
${id} | The numeric terminal ID (i.e. 1,2,3,4)
${directory} | The current working directory in the terminal
${columns} | The number of columns in the terminal
${rows} | the number of rows in the terminal
${hostname} | the hostname of the current session, availability dependent on the VTE script being configured on remote systems or triggers
${username} | the current username, requires trigger support and an appropriate trigger be configured

##### What variables are supported in custom application titles?

The following variables are supported:

Variable | Description
-------|------------
${appName} | The name of the application, i.e. Tilix
${sessionName} | The name of the session
${sessionNumber} | The number of the session, i.e. session 2 out of 4 active

##### I set a background image in preferences but it is not visible, how do I fix this?

Background images requires transparency to work, in order to view the background image you need to adjust the transparency slider in the appropriate profile.

### Notifications

##### What are notifications?

Tilix has a feature whereby it can send a notification to the desktop when a long running processes ends and Tilix is not visible. Additionally, if Tilix is the top level window but the process ended in a session which is not visible Tilix will display the notification in the header bar.

##### Why aren't notifications working for me?

Currently notifications in Tilix required a version of the VTE widget that was patched by Fedora. This patch has not yet been accepted by upstream but is available in some other distributions such as Arch. In Arch it is available via the ```vte-notification-common``` and ```vte3-notification``` packages.

##### I have the notification packages but it's still not working

One reason this feature doesn't work on Arch is because of the VTE configuration issue. Please see this [page](https://github.com/gnunn1/tilix/wiki/VTE-Configuration-Issue) for more information on it and how to correct it.

### Other issues

##### Tilix on Ubuntu 17.10
Currently building and running Tilix on Ubuntu 17.10 will lead to:
```
glib.GException.GException@../../.dub/packages/gtk-d-3.5.1/gtk-d/src/glib/GException.d(40): PCRE2 not supported
```

That happens because Ubuntu 17.10 hasn't updated [VTE to PCRE2](https://bugs.launchpad.net/ubuntu/+source/gnome-terminal/+bug/1666264).
Please see issue [#916](https://github.com/gnunn1/tilix/issues/916) 