
#Install Git

1. Go [here](https://desktop.github.com/) and download the github desktop installer <br>
![Git and Github](http://ajmers.github.io/gdi-git-intro/images/git-vs-github.png) <br>
*Github is not the same thing as git. Github is a website that provides a place for people to put their Git projects. Git is a process for merging and forking code in a decentralized way* <br><br>
2. Install the installer as you would any other program on your computer. You will not be using Github desktop itself, instead you will be using the [command line interface](https://www.google.com/search?hl=en&source=imghp&q=command+line+interface&btnG=Search+Images&gbv=2&oq=&tbm=isch) version on git because it is actually less finnicky and easier to use if you follow this guide. <br>
![CLI](https://help.it.ox.ac.uk/sites/ithelp/files/images/hfs_help_dsmc-windows.png)<br>
*Command Line Interfaces are often shortened to CLI in technology documentation.*<br><br>

#Install Cygwin

Cygwin is a CLI (Command Line Interface) that allows you to use a unix-style development environment in Windows. Linux and Mac are Unix operating systems while Microsoft uses DOS. Because git is open source (and invented by [Linus Torvalds](https://en.wikipedia.org/wiki/Linus_Torvalds) who also made Linux) it works best in a Unix styled environment, as do many other open source projects. You will need to install Cygwin if you are using Windows, and if you are using Mac you can just use Terminal instead. 

1. Download setup.exe from [HERE](https://www.cygwin.com/)
![cygwin](http://1.bp.blogspot.com/-z8-y4NQ1bfQ/VTdr0BxJMfI/AAAAAAAADDI/Mg7QPqZDt48/s1600/Download-CYGWIN-Offline-Installer-For-PC-Laptop-Windows-XP-7-8-OS.png) <br>
2. Click on the downloaded exe and start the installation process
3. Select "Install from Internet" and click next. <br>
![First screen of cygwin install](http://www.mcclean-cooper.com/valentino/cygwin_install/install_from_internet.gif) <br>
4. Enter preferred installation (Root) directory and click next.The root folder is the highest level folder on your hard drive, so if you're using Windows that is probably Local Disk (C:)
![install to root](http://www.mcclean-cooper.com/valentino/cygwin_install/Root_Directory.gif)<br>
5. Next page you will select what folder to use to temporarily download the necessary files from the internet to install the program. These are just temporary files and not very important after the installation so you can just put them pretty much anywhere though putting it in your standard "Downloads" folder is probably best. <br>
![download temp files](http://www.mcclean-cooper.com/valentino/cygwin_install/Temp_dir.gif)<br>
6. Select "Direct Connection" and click next. <br>
![select Direction](http://www.mcclean-cooper.com/valentino/cygwin_install/Direct.gif)
7. Select a download site and click next. 
(Any site that you can connect to is fine. Some sites are more stable and/or faster than others. Try to pick one that works for you.) <br>
![download site](http://www.mcclean-cooper.com/valentino/cygwin_install/Downloadsite.gif)
8. On the next page it will ask you what packages you want to install. Packages are plugins that you can download through the CLI to extend it's abilities. For now, don't worry about those and just click NEXT. 
9. Once the installation is complete, click Finish and continue with the Setup section. 
DO NOT RESTART AT THIS TIME!