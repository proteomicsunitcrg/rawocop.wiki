Welcome to the rawocop wiki!

## Requirements

rawocop works in a PC with Windows. Full stop. But if you unlikely have any issue with the installation you should check that: 

* You have installed a Windows with [.Net Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472 ) or above. 

And that's all. 

## Installation 

* Just download the last .zip release at this link https://github.com/proteomicsunitcrg/rawocop/releases and uncompress it in a folder.
* Place the uncompressed folder at some easily accessible location, e.g. the Desktop.
* Double click rawocop.exe file. 

Notes:
* If your Windows version complains (especially Windows 10) that is an unrecognized
program and potentially harmful, run it anyway.
* If there's another rawocop.exe from a previous version, just delete it.

## Configuration 

* Fill in the "Root folders location":
   * Click to "Input folder" and select the folder where the raw files are. Could be the "C:\XCalibur\data" folder, for instance.   
   * Click to "Backup folder" and select the folder where you want to move your files. Could be the "C:\backup" folder, for instance.   
   ![root](https://user-images.githubusercontent.com/1679820/180418119-bc155ea4-3957-4f34-9ea8-6c8dca9f629c.jpg)
* Check/Uncheck "Enable backup folders" and/or Check/Uncheck "Discard QCloud files":
   * ![enable](https://user-images.githubusercontent.com/1679820/180419047-bfd34896-74ff-466a-b1ab-496a577d690a.jpg)
   * Click to "Enable backup folders" if you want to backup your files to a set of subfolders that is automatically created by reading the RAW files. For instance, you can configure rawocop to backup the files to "C:\backup\Instrument name\YYMM", where "Instrument name" could be "orbitrap_exploris" and "YYMM" the current year and month "2207". So the final folder where the RAW files will be moved is "C:\backup\orbitrap_exploris\2207".  
   ![subfolders](https://user-images.githubusercontent.com/1679820/180420734-2d75c1ec-5d6b-400a-8a2e-339e69d7e0a7.png)
   * Click to "Discard QCloud files" to DO NOT backup QCloud files, that is, files with "QC01" or "QC02" in its filename. 
* Review "Summary". Check in this panel the original folder (where are the original RAW files) and where are they goling to be copied. 
![summary](https://user-images.githubusercontent.com/1679820/180421718-9d103b80-76dd-4190-8a8f-229f8af4b730.png)

* Finaly click at “START backuping!”. This means that the program will monitor new raw files at your local data folder and will move them automatically. 

Important note: this program needs to be always running. If you reboot your computer please reload it.
