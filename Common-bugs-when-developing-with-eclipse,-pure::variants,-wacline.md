# Eclipse pure variants workspace is in used, cannot be opened
Occurs when eclipse pure variants is closed unexpectedly.
![image](https://user-images.githubusercontent.com/6429012/89406023-c5742200-d71c-11ea-8067-e3ff5f25d104.png)

How to solve:
1. Close all instances of eclipse on task manager.
2. Go to .metadata folder and remove .lock file

More info: http://are-you-ready.de/blog/2016/09/21/eclipse-workspace-in-use/#:~:text=Most%20of%20the%20time%20the,lock%20file%20in%20the%20hidden%20.

# When opening project in eclipse over MacOSX, the interface stops responding
It occurs when you open any pure::variants based file, because variantsd (the process that checks the pure::variants license and some others) is running using 100% of CPU and it is not responding.
![image](https://user-images.githubusercontent.com/6429012/92691086-52288600-f342-11ea-8575-888a764a1107.png)

How to solve: 
1. Force close process variantsd in activity monitor and close eclipse
2. Check if ncurses is installed, run the following commands
`/Applications/Eclipse.app/Contents/Eclipse/plugins/com.ps.consul.eclipse.core.macos_5.0.2.369/server/bin/swipl -x`

There should appear the following error:
![image](https://user-images.githubusercontent.com/6429012/92692215-1f7f8d00-f344-11ea-9821-3f5aef30f98e.png)

3. Install ncurses and reference it:

`brew install ncurses`

`sudo mkdir -p /opt/local/lib`

`sudo ln -s /usr/local/opt/ncurses/lib/libncurses.6.dylib /opt/local/lib/libncurses.6.dylib`