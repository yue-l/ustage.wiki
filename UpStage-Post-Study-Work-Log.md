#Post Study Work on UpStage

**July 1 2015**

Tried to work on a minimal installation as I think we may have unnecessary dependencies for v3.4

TTS related dependences: 

- espeak   Multi-lingual software speech synthesizer 
- festival General multi-lingual speech synthesis system
- lame     MP3 encoding library (frontend)
- python-pymad    Python wrapper to the MPEG Audio Decoder library 
- mbrola   Multilingual software speech synthesizer {NON-FREE}
- mbrola-* Mbrola voice files {NON-FREE}
- rsynth  Rsynth is a speech synthesis program that runs on Unix-like systems.

Image related dependences: 

- gif2png  GIF -> PNG conversions 
- libgif4  library for GIF images (library) 
- libjepg62 Independent JPEG Group's JPEG runtime library (version 6.2) 
- netpbm    Graphics conversion tools between image formats
- swftools  Collection of utilities for SWF file manipulation/creation
- mtasc    ActionScript 2 to Flash (SWF) compiler
- swfmill  xml2swf and swf2xml processor
- flashplugin-nonfree  Adobe Flash Player - browser plugin

Network related dependencies:

- python-twisted Event-based framework for internet applications (dependency package in wheezy 12)

General Purpose dependencies:

- python-dev  header files and a static library for Python (default)
- python-simplejson   simple, fast, extensible JSON encoder/decoder for Python
- python-zope.interface Interfaces for Python   (in wheezy 3.6.1-3)
- libgdbmg1  - GNU dbm database routines (runtime version). [libc6 version]

**July 12 2015**

I read about the difference between Python2 and Python3. I tested server deployment work for the current version.
server may not need Flash plugin as dependency. (We have swftools mtasc swfmill to do the compilation bits). Flash plugin is only required for the clients to interact with stages via browsers.

install.py contains the setups for pretty much everything, so I will look into TSS this time.

I also tried to work on the clickable link. My current understanding is the whole chat box is wrapped into a long text stream. Each message is added with <br/>, so my initial guess might be wrong.