Debug
=====

Everything you can use to debug ActionScript 3 programs.

Runtime
-------

### Introduction

Your AS3 source code is first compiled to bytecode (ActionScript Byte Code or ABC).

When you run a SWF file, the runtime read the file and goes trough a serie of tags, when it encounter a tag of type `doABC` the runtime then execute that bytecode.

A SWF file can contains one or many `doABC` tags.

A runtime is based on the ActionScript Virtual Machine 2 (AVM2).

> The Adobe® ActionScript™ Virtual Machine 2, or AVM2 for short,  
> was designed to execute programs written in the ActionScript 3.0 language.  
> ActionScript 3.0 is based on ECMAScript, the international standardized  
> programming language for scripting. ActionScript 3.0 is compliant with  
> the ECMAScript Language Specification, Third Edition ([ECMA-262](http://www.ecma-international.org/publications/standards/Ecma-262.htm)).  
> It also contains functionality based on ongoing work on ECMAScript Edition 4,  
> occurring within the Ecma International standards body

You can encounter different types of runtimes based on AVM2

  - Adobe Flash Player
  - Adobe AIR
  - Redtamarin

### An hybrid system

In the ActionScript 3 Specification, the chapter [2.4 Choosing between reliability and flexibility](https://github.com/as3lang/ActionScript3/wiki/Specification#24-choosing-between-reliability-and-flexibility) we can see that AS3 has been based on ECMAScript (3rd edition) and adopted a dual philosophy

  - flexible  
    the standard language
  - reliable  
    the strict language
  
The strict language is a subset of the standard language and has three kinds of constraints:

  - Expressions have static types and type errors are verification errors
  - Common programming errors are caught by additional verification rules
  - Verification errors are reported ahead-of-time

Which give us [Run-Time Errors](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/runtimeErrors.html) by default.

Even if you compile in non-strict mode, disable all the warnings, etc. as soon as your AS3 program run you can encounter those runtime errors telling you something is not right.


Trace
-----

The classic trace function allow to do dumb and blunt debugging.

```actionscript
trace( "hello world" );
```

TODO


mm.cfg
------

### The Basic

You will need to have Flash Player Debug installed, go to [Adobe Flash Player - Debug Downloads](https://www.adobe.com/support/flashplayer/debug_downloads.html).

Once you have that debug player you can then [editing the mm.cfg file](http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7fc9.html).

You can create a `mm.cfg` file in the following locations

  - Windows  
    `C:\Documents and Settings\USERNAME\mm.cfg`
    - Windows 2000/XP  
      `c:\Documents and settings\USERNAME\mm.cfg` (default value)  
      `%HOMEDRIVE%\%HOMEPATH%\mm.cfg`
    - Windows Vista / Windows 7  
      `c:\Users\USERNAME\mm.cfg` (default value)  
      `%HOMEDRIVE%\%HOMEPATH%\mm.cfg`
  - Mac OS X  
    `~/mm.cfg`  
    `/Library/Application Support/Macromedia/mm.cfg`
  - Linux  
    `~/mm.cfg`  
    `/home/USERNAME/mm.cfg`

mm.cfg
```
ErrorReportingEnable=1
TraceOutputFileEnable=1
```

From that point, when the debug runtime encounter a `trace()` command, it will write the output to the `flashlog.txt` file.

You can find the `flashlog.txt` file at the following locations

  - Windows  
    `C:\Documents and Settings\USERNAME\Application Data\Macromedia\Flash Player\Logs\flashlog.txt`  
    `%USERPROFILE%\Application Data\Macromedia\Flash Player\Logs\flashlog.txt`
    - Windows 95 / 98 / ME / 2000 / XP  
      `C:\Documents and Settings\USERNAME\Application Data\Macromedia\Flash Player\Logs\flashlog.txt`
    - Windows Vista / Windows 7  
      `C:\Users\USERNAME\AppData\Roaming\Macromedia\Flash Player\Logs\flashlog.txt`
  - Mac OS X  
    `/Users/USERNAME/Library/Preferences/Macromedia/Flash Player/Logs/flashlog.txt`  
    `~/Library/Preferences/Macromedia/Flash Player/Logs/flashlog.txt`
  - Linux  
    `home/USERNAME/Macromedia/Flash_Player/Logs/flashlog.txt`  
    `/home/USERNAME/.macromedia/Flash_Player/Logs/flashlog.txt`  
    `~/.macromedia/Flash_Player/Logs/flashlog.txt`


If you need to see logs related to `crossdomain.xml` and other secure access, you can alos enable policy logging

mm.cfg
```
PolicyFileLog=1   # Enables policy file logging 
PolicyFileLogAppend=1  # Optional; do not clear log at startup
```

At the same location of `flashlog.txt` you will find `policyfiles.txt`.


### With AIR apps

This `mm.cfg` is not only reserved for the Debug Flash Player, it also works with AIR debug apps.

Follow those steps

  1. Produce a debug SWF for AIR  
     eg. `$ mxmlc -debug=true`
  2. At the root of your AIR app  
     add a `mm.cfg` file with  
     `TraceOutputFileEnable=1`
  3. Compile a debug target with ADT  
     eg. `$ adt -target air myApp.air myApp.xml myApp.swf`  
     other targets can be  
     `apk-debug`, `ipa-debug`, `ipa-debug-interpreter`, `ipa-debug-interpreter-simulator`
  4. or run the AIR app with ADL  
     eg. `$ adl myApp.xml` (debug is activated by default)





Reference
---------

Some useful links.

See
  - [Understanding ActionScript 3 debugging in Flash](http://www.adobe.com/devnet/flash/articles/flash_as3_debugging.html)
  - [Flash Builder 4.7 - Debug your application](http://help.adobe.com/en_US/flashbuilder/using/WS6f97d7caa66ef6eb1e63e3d11b6c4d0d21-7f07.html)
  - [ActionScript Virtual Machine 2 (AVM2) Overview](https://www.adobe.com/content/dam/Adobe/en/devnet/actionscript/articles/avm2overview.pdf) (PDF)
  - [ECMA-262](http://www.ecma-international.org/publications/standards/Ecma-262.htm)
  - [Run-Time Errors](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/runtimeErrors.html)
  - [Adobe Flash Player - Debug Downloads](https://www.adobe.com/support/flashplayer/debug_downloads.html)
  - [Configure the debugger version of Flash Player](https://helpx.adobe.com/flash-player/kb/configure-debugger-version-flash-player.html)
  - [Adobe Flex 4.6 - Editing the mm.cfg file](http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7fc9.html)
  - [Adobe Flex 4.6 - Log file location](http://help.adobe.com/en_US/flex/using/WSda78ed3a750d6b8f-4867184d1239f9d0558-8000.html)
  - [Adobe Flex 4.6 - Policy file logging](http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7ec4.html)
  - [Debugging Flex applications with mm.cfg and flashlog.txt](http://blog.flexexamples.com/2007/08/26/debugging-flex-applications-with-mmcfg-and-flashlogtxt/)
  - [AS3 hidden treasure in the mm.cfg file. Revealing and documenting many Flash secrets!](http://jpauclair.net/2010/02/10/mmcfg-treasure/)
  - [ADT package command](http://help.adobe.com/en_US/air/build/WS901d38e593cd1bac1e63e3d128cdca935b-8000.html)

