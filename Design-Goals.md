# Implementation

The primary language of the project will be Python 3. The primary platform for deployment will be Linux, but other platforms will be possible (but not all features may be available, especially since there is hard requirement on virtualization for door games).

# Client support

The goal is to support a broad range of clients - starting with PuTTY, QODEM, and GuruModem capable systems and moving out from there. This has a lot of broad implications: restrictions on character sets (uppercase only, keyboard ASCII, PETSCII, etc.), many screen sizes (25, 40, and 80 column and even more options for rows), various terminal emulation capabilities, and different file transfer protocols (X-modem, Z-modem, Kermit, etc.) at a minimum.

# External system support

Ideally we'd like to have the BBS act as a bridge to some modern Internet services. As a start, we'd like to implement:

* HTTP(S) access to browse and download from the file store
* HTTP(S) access to browse from the public discussion groups
* Allowing a private file storage that is git backed and securely Internet accessible for development
* Support for doors from multiple platforms via emulation (like qemu)
* Mastodon server for interacting with the Internet via public and private messages
* FidoNET support for public message boards