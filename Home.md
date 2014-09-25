# The Synchronization Daemon.

This is a cross platform event based synchronization tool based on plugins. Each plugin provides the ability to read write, and discover changes to files. When a change is discovered, the files are synchronized anywhere specified in the configuration. This allows for flexible backup and synchronization of files to and from anywhere on the system and any supported storage back-end. Work is currently being done to support Dropbox and Google Drive, with plans to also support Copy.com and others.

# Cross Platform

This tool is designed to be cross platform. Currently all the plugins are written in **C** using **librest**, which is based on **libcurl** and **json-c** for ease of portability. Linux is the primary operating system, but Windows and Mac OS X will also be supported.

