Steps I took to build this, for my own reference in the future.  
Not really a developer, had to figure this out as I went, so might be a little wrong (but it worked for me so...)vv

Shared after some discussion over on https://sourceforge.net/p/chicken/discussion/1269539/thread/8746ea955e/  



Install XCode and Command Line Tools  
XCode is available on the App Store  
https://www.makeuseof.com/install-xcode-command-line-tools/  
  
There may be some additional XCode configuration steps that I've long forgotten.  You may need to sign up for an Apple Developer Account with your iCloud ID (This should be free, unless/until you want to start publishing to the App Store).  Add your Apple ID to XCode under Settings-> Accounts.   

Via MacPorts, Homebrew, etc. install "nasm" and "zlib".  
I used MacPorts: https://www.macports.org  
Package install example: `sudo port install nasm zlib`  
  
Open Terminal (Applications -> Utilities -> Terminal)  
Identify a location to store source code repositories, and create if necessary  
`mkdir -p /path/to/some/repo/parent/dir`  
Change into that directory  
`cd /path/to/some/repo/parent/dir`  
  
Clone the repository. You shouldn't need a github account unless/until you intend to upload changes  
`git clone https://github.com/ays7/chicken.git`  
additional steps (add files from embedded libjpeg-turbo repo):  
`cd chicken`  
`git submoodule init`  
`git submodule update`  
  
Launch XCode  
XCode:  File -> Open -> /path/to/some/repo/parent/dir/chicken/cotvnc/Chicken.xcodeproj  
  
Command-Shift-K to clear previous build files  
Command-B to build  
Command-R to (build and) run  

Built application is in:  
<user home>/Library/Developer/Xcode/DerivedData/Chicken-<possibly-random-string>/Build/Intermediates.noindex/UninstalledProducts/macosx/Chicken.app

  
Simple improvement changes (optional):  
View -> Navigators -> Project, pick the very top folder ("Chicken")  
Build Settings, scroll down to Deployment, change "macOS Deployment Target" to something newer ("Recommended", or latest available)  
  
Command-B to build, at the top of the list of warnings, double-click "Update to recommended settings", and select "Perform Changes"  
  
If you intend to share with other users/computers, you may need to update the signing settings:  
Targets -> Chicken -> Signing & Capabilities  
Change "Team" to "YourNameHere (Personal Team)"   
Change "Singing Certificate" to "Development"  
  

Clean and build again after making any changes  
