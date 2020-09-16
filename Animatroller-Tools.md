# Animatroller Tools

This documentation is for the tools that can be used to manipulate recordings (capture-files) for the DMXking products.

## Background
Some of the DMXking products (like LeDMX4, eDMX2, eDMX4, etc) allow users to record and playback DMX content from an optional SD card located on the product. This allows for standalone playback among other things. The files on the SD card are basically [Wireshark](https://www.wireshark.org/) capture with captures data using either the ArtNet or sACN protocols. Wireshark can be used to view the capture files.
One of the tricky parts with these capture files (recordings) is when it comes to creating seamless looping content. There is an advanced feature in the DMXking products that can use a separate channel to control recording, but it can be hard to use this easily in various lighting/video software. Because of that we have developed some simple command line tools that can manipulate the capture files on a computer. Once that's done then the files can be transferred back to the SD card (either by physically putting it in a computer, or using TFTP directly to the DMXking product).

# Tools
The tools in the suite consist of:
* **DMX Player** - Playback of capture files over sACN (it can read ArtNet files as well though)
* **DMX Recorder** - Multi-universe recorder for recording content sent over the network
* **PostProcessor** - Tool to manipulate existing capture files

