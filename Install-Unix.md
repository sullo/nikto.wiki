**Perl**

Generic unix/linux installations (including Mac OS X) require a [Perl 5](https://www.perl.org/) installation. Modules needed by Nikto are either included (e.g., LibWhisker) or found in most standard installations. 

**Install Source**

It is _highly_ recommended that your installation be run from the [git repository](https://github.com/sullo/nikto) or using the latest [auto-generated zip file](https://github.com/sullo/nikto/archive/master.zip), if necessary. Nikto is not currently packaged on any release schedule (the git version identifies as v2.1.6). 

[https://github.com/sullo/nikto](https://github.com/sullo/nikto)

**Layout**

Nikto is designed to be self-contained. Unpack the archive (using your favorite combination of unzip, tar and gzip) into a directory and Nikto can be run entirely from that directory without placing files throughout the system.

**Requirements**

For HTTPS support:
* Net::SSLeay, or
* Net::SSL

Other required/helpful modules (most/all included in Perl installations):
* Getopt::Long
* JSON::PP
* MIME::Base64
* MD5
* Time::Local 
* Time::HiRes
* POSIX
* Socket
* IO::Socket

