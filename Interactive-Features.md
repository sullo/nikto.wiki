Nikto contains several options which can be changed during an active scan, provided it is running on a system which provides POSIX support (*nix and some other operating systems). On systems without POSIX support, these features will be silently disabled.

During an active scan, pressing any of the keys below will turn on or off the listed feature or perform the listed action. Note that these _are_ case sensitive. Input is polled every 10 requests so very slow scans may take a moment to respond.

* **SPACE** - Report current scan status
* **v** - Turn verbose mode on/off
* **d** - Turn debug mode on/off
* **e** - Turn error reporting on/off
* **p** - Turn progress reporting on/off
* **r** - Turn 3xx/redirect display on/off
* **c** - Turn cookie display on/off
* **o** - Turn 200/OK display on/off
* **a** - Turn auth display on/off
* **q** - Quit (gracefully)
* **N** - Next host/post
* **P** - Pause

**Examples**
*  Progress Reporting (SPACE)
![SPACE - Progress Report](https://cirt.net/images/blogs/blog-nikto-status.png)

* Verbose Output (v)
![Verbose Output](https://cirt.net/images/blogs/blog-nikto-verbose.png)

* Debug Output (d)
![Debug output](https://cirt.net/images/blogs/blog-nikto-debug.png)

* Pause (P)
![Pause](https://cirt.net/images/blogs/blog-nikto-pause.png)