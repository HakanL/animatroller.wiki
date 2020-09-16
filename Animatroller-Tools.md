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

## DMX Player
This tools takes a capture file as a command line input and plays it back over the network as sACN data. It can read sACN and ArtNet capture files (but it will always send data as sACN over the network). It can do looped playback and supports multiple universes.
Sample command line parameters:

    DMXPlayer -i "show001.cap" -f PCapArtNet -bo -l -1
What this does is using _show001.cap_ as an input file, it specifies that it uses PCapArtNet as file format (PCap is the file format DMXking recordings and Wireshark is using, and ArtNet says that it contains ArtNet packets). Currently it doesn't auto-detect the protocol in the capture file. _-bo_ means Black Out at end, which will set all channels to 0 at the end of the file (or when aborted with Ctrl-C). _l -1_ means loop the content forever (any positive number will loop that many times instead).
If you just execute _DMXPlayer.exe_ without any parameters then you'll see all the available command options.
Example execution:

```
Network interfaces
vEthernet (Default Switch) - 172.21.64.1
Ethernet Dock - 192.168.240.150
vEthernet (WSL) - 172.27.80.1
ACN binding to 192.168.240.150
Playing back...
00:00:02.970 Played back 100 frames
00:00:05.972 Played back 200 frames
00:00:08.971 Played back 300 frames
Playback complete 10.8 s, 362 frames, iteration 1
00:00:02.970 Played back 100 frames
00:00:05.972 Played back 200 frames
```

There are also more advanced features like mapping input/output universes. More documentation coming soon.

## DMX Recorder
This utility can be used to record sACN/E1.31 or ArtNet from multiple universes into a capture file.
Example command line:

   DMXRecorder -t sACN -o show001.cap -f PCapAcn -u 1,2
The above command will record sACN for universes 1 and 2 and store it into a capture file in the sACN format called show001.cap.
More documentation to come later.

## Post Processor

This utility is used to analyze and manipulate existing capture files for later playback on or off DMXking devices.
