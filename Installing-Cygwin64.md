# Installing Cygwin64 and Tools

[Cygwin Install HOWTO](http://www.mcclean-cooper.com/valentino/cygwin_install/)

1. make sure you have the latest installer - setup-x86_64.exe, 
if not, dowload the latest [here](https://cygwin.com/install.html)



 run the exe file you downloaded
    Installation process definitions (walk-through):
        install from internet
        Root Directory (if you had previous installation, keep the same path)
        All Users (Recommended)
        Local Package Directory (if you had previous installation, keep the same path)
        choose connection type - usually 'direct'
        choose download site
        at this stage it will download a setup package
        choose additional packages by clicking 'View' drop-down as 'Not installed'
        'Search' text-box type 'wget'
        change 'skip' by clicking the icon next to it and it will display the version umber to be installed and the 'Bin' check box will be checked
        check the 'Src?' check box if you wish to get the source code as well
        click next after choosing all the new packages to be installed
    be patient as it might take some time....

good luck

### Install "apt_cyg"
1 - Make sure lynx is installed

2 - Run lynx -source rawgit.com/transcode-open/apt-cyg/master/apt-cyg > apt-cyg

3 - Run install apt-cyg /bin

### Install AsciidocFX

[AsciidocFX](https://github.com/asciidocfx/AsciidocFX/releases/download/v1.5.6/AsciidocFX_Windows.exe)
