## Warning this is currently experimental.    
#### If you're going to be reporting bugs, please tag them as Wine, and also add it to this page to centralize them, if possible.

With 3.1+ versions of OCTGN, it's possible to run it on non-Windows systems using Wine, Winetricks, and native dotnet.  
The install only takes a few minutes if you are a bit familiar with the command line.  
This page will try to help you through it step by step but some parts might be different for your distro.  

## Prerequisites.  
Linux:<br>
wine 1.5.29+ (download [here](http://www.winehq.org/))  
winetricks svn826+ (comes bundled with wine)  

Mac OSX 10.5.3+:<br>
wine 1.5.29+ (1.5.5+ if you install X11/XQuartz)<br>
winetricks svn826+ <br>
(both are available via MacPorts, Fink, or Brew. Preferably not Brew.)<br>
XCode is likely a requirement, as well, since most packages will have to be built.

Mac OSX 10.7+: <br>
Some form of samba, for its winbind implementation, as Apple dropped it starting on 10.7. There's some packaged options, or use MacPorts/fink/brew<br>

## Install wine.  
Linux:<br>
Follow the guide on the wine website on how to download the wine 1.5 beta.  

MacPorts:
```bash
sudo port install wine-devel winetricks
```
If you need samba:
```bash
sudo port install samba3
```

After install:<br>
Do not install mono.
Make sure you set it up as a 32 bit prefix:
```bash
WINEARCH=win32 winecfg
```
Optionally (preferrably), put it in its own prefix:
```bash
WINEARCH=win32 WINEPREFIX=~/.wine-octgn winecfg
```

Set up dependencies:  
```bash
WINEPREFIX=~/.wine-octgn winetricks -q vcrun2010 dotnet40
```

## Install octgn.  
Go to http://www.octgn.net and download the latest version. 
Run the install with wine from the terminal:
```bash
WINEPREFIX=~/.wine-octgn wine OCTGN-SETUP-VERSION-STRING.exe
```
When that completes you should be able to start octgn:
```bash
WINEPREFIX=~/.wine-octgn wine ~/OCTGN/OCTGN/OCTGN.exe
```
If it starts go to options and disable hardware acceleration for a much smoother operation of the program.  

## Troubleshooting
* Wine's implementation of WPF doesn't play well with multiple monitors. Use virtual desktop instead.
```bash
WINEPREFIX=~/.wine-octgn wine explorer /desktop=octgn,1440x900 ~/OCTGN/OCTGN/OCTGN.exe
```
Or make it permanent by setting it in winecfg.<br>
* Unusable/blank interfaces on first-run can also be mitigated by using virtual desktop so you can disable acceleration once you're in.
Worst case scenario: Create (not edit; existing file has different changes) a bare config file with acceleration disabled. <br>
~/OCTGN/Config/settings.xml
```xml
<Dictionary name="Root" type="System.Collections.Hashtable, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">
  <Items>
    <Item>
      <Simple type="System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" value="UseHardwareRendering" />
      <Simple type="System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" value="False" />
    </Item>
  </Items>
</Dictionary>
```
* Having mono installed in the same prefix will break things. If you did install it, uninstall with
```bash
WINEPREFIX=~/.wine-octgn wine uninstaller --remove '{E45D8920-A758-4088-B6C6-31DBB276992E}'
```
before installing dotnet40. If you've already installed dotnet40, you can add --force to reinstall it:
```bash
WINEPREFIX=~/.wine-octgn winetricks --force dotnet40
```
Or just wipe the prefix and start over:
```bash
rm -rf ~/.wine-octgn
```

#Related Issues
* [#794](https://github.com/kellyelton/OCTGN/issues/794) (Closed)
* [Cannot join a game using custom fonts](https://github.com/kellyelton/OCTGN/issues/945)

## Old notes
At the moment only games hosted from the server work. (Needs testing; unsure if still true)

~~You might have to install a file called gacutil.exe and its config file to the winetricks cache to get .net to work property. I will include this link at a later point.(But google is your friend here).~~
Deprecated. Wine 1.5.5+ and Winetricks svn826+ fixes this.