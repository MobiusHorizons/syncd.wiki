# The Synchronization Daemon.

This is a cross platform event based synchronization tool based on plugins. Each plugin provides the ability to read write, and discover changes to files. When a change is discovered, the files are synchronized anywhere specified in the configuration. This allows for flexible backup and synchronization of files between anywhere on the system and any supported storage back-end. Work is currently being done to support Dropbox and Google Drive, with plans to also support Copy.com and others.

# Cross Platform

This tool is designed to be cross platform. Currently all the plugins are written in **C** using **librest**, which is based on **libcurl** and **json-c** for ease of portability. Linux is the primary operating system, but Windows and Mac OS X will also be supported.

# Building

In order to build, checkout the automake0 branch.
You will need `libcurl` and `json-c` development libraries installed. 

Then run these commands from the checked out folder.

    ./autogen.sh #build the configure script.
    ./configure
    make
    sudo make install.


# Running

Once you have built and installed **syncd**, you will need to create a rules file.

This file should be located in your home folder, and be named `.syncd-rules.json`.
This is a json formatted file specifying where to copy files to/from.

The format of this file is as follows:

    { 
        "plugin:///src/folder/" : [ "plugin:///dest/1/", "plugin:///dest/2/",
        "dropbox:///Documents/" : [ "fs:///home/user/Documents/"]
    }

The current plugin prifixes are 
- `dropbox://` for dropbox
- `fs://` for the filesystem
- `gdrive://` for Google Drive

once this file is all set, run `syncd` from the terminal, and enjoy!!