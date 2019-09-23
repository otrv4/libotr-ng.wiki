There are several problems that one can encounter when trying to install the library on Mac OSX 10.13.x or higher.

### Autoconf

It is not enough to do `brew install autoconf`. You will also need to install `automake` and `libtool`. See more about it [here](https://github.com/meritlabs/merit/issues/344). 


### Libotr

The usual prefix for installation defined on the INSTALL document of libotr will not work for MacOS, as it is explained [here](https://github.com/tstack/lnav/issues/295). You will need to use this command: `./configure --with-pic --prefix=/usr/local --mandir=/usr/local/share/man`