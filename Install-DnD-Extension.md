1. Locate the executable of Easy Unarchiver

With Easy Unarchiver running, open Task Manager, and on Easy Unarchiver, right click and select open file location.

![Step 1](https://github.com/levinli303/easyrar-public/raw/main/p1.png)

2. Copy the DnD extension elsewhere

Copy the file in the folder named `EasyRARDDExt.dll` to a place that you **won't delete**.

![Step 2](https://github.com/levinli303/easyrar-public/raw/main/p2.png)

3. In the folder where the dll is copied to, run Windows Terminal/CMD or other command line tools.

![Step 3](https://github.com/levinli303/easyrar-public/raw/main/p3.png)

4. Register the DnD extension

Type in `regsvr32 EasyRARDDExt.dll` and enter. If it succeeded, the following prompt should show up.

![Step 4](https://github.com/levinli303/easyrar-public/raw/main/p4.png)

5. Now dragging to File Explorer should start to work, if it doe not, try restarting Easy Unarchiver/Windows.