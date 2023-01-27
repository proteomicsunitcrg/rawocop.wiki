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
   ![root2](https://user-images.githubusercontent.com/1679820/180422030-a7110306-8096-4a42-bf56-ac313f1ab816.png)

* Check/Uncheck "Enable backup folders" and/or Check/Uncheck "Discard QCloud files":
   * Click to "Enable backup folders" if you want to backup your files to a set of subfolders that is automatically created by reading the RAW files. For instance, you can configure rawocop to backup the files to "C:\backup\Instrument name\YYMM", where "Instrument name" could be "orbitrap_exploris" and "YYMM" the current year and month "2207". So the final folder where the RAW files will be moved is "C:\backup\orbitrap_exploris\2207".  
   * Click to "Discard QCloud files" to DO NOT backup QCloud files, that is, files with "QC01" or "QC02" in its filename. 
   * If you are using rawocop together with QSample, you must enable the "Append database to QSample". Please [check this decicated documentation](https://github.com/proteomicsunitcrg/rawocop/wiki#rawocop--qsample) to install RAWocop alongside QSample. 
![2023-01-26 15_40_23-Window](https://user-images.githubusercontent.com/1679820/214864639-684f2914-f7e9-41b4-a1f9-cc31ce40c99d.png)

* Review "Summary". Check in this panel the original folder (where are the original RAW files) and where are they going to be copied.
   * For instance: 
   ![summary](https://user-images.githubusercontent.com/1679820/180421718-9d103b80-76dd-4190-8a8f-229f8af4b730.png)
* Finaly click at “START backuping!”. This means that the program will monitor new raw files at your local data folder and will move them automatically. 

Important note: this program needs to be always running. If you reboot your computer please reload it.

## Rawocop checks

Rawocop does not perform the backup if the RAW file: 

* Is in use or locked by another program (for instance, you have it opened in the XCalibur viewer or is in acquisition process). 
* Rawocop does not have permissions to create the backup folder. 
* Has no MS data. 
* Already exists in the backup folder. 
* Is very big (> 10 GB). 
* Is very small (< 10 MB). 

## Install rawocop alongside QSample

1) In your queue manager (typically Thermo Scientific XCalibur), add a column that must include the name of the database associated with the sample organism. For this, click on the top menu option Change > Column arragement...

![column_arrangement](https://user-images.githubusercontent.com/1679820/215072016-40463d82-85a7-4375-9952-efdfeecdf4f0.png)

And add a new column labeled as "Database": 

![Screenshot from 2023-01-27 12-12-26](https://user-images.githubusercontent.com/1679820/215072898-693a7bc0-8042-4fef-b02a-64679bd3960c.png)

![warning](https://user-images.githubusercontent.com/1679820/215093357-67e20992-0885-4511-aed9-97153fdd8dd3.png)
 So when you planify the queue, **you must fill in the "Database" column 
![database_column](https://user-images.githubusercontent.com/1679820/215104143-3157b1b4-2924-4b15-901e-edb819d25dc5.png)
 for the files you want to monitor within the QSample**, with the name defined in [the database folder of QSample](https://github.com/proteomicsunitcrg/atlas/blob/354cdb11674dd6f33b3c04c1a0b068be0e8b5855/conf/defaultlab.config#L9). For instance, if the FASTA is in the folder `/home/username/databases/SP_human/current/sp_human_04_2023.fasta`, you'll put in the Thermo Scientific XCalibur software the "SP_Human". 

![xcalibur_hihglight](https://user-images.githubusercontent.com/1679820/215071666-2204560b-8425-4ec8-8f5f-59520edeea82.png)

![warning](https://user-images.githubusercontent.com/1679820/215093219-257a3a49-30ff-4c72-85d6-da2f35167079.png)
 You must also put your sample filename ![filename_short](https://user-images.githubusercontent.com/1679820/215092905-12c598a0-ffea-4616-8fed-1aadd9cb37eb.png)
 according [the request to which it belongs](https://github.com/proteomicsunitcrg/qsample-server/wiki/Create-a-new-request). For instance, `2023MQ001_sample1`. Do not use any character different from underscore "_" in the filename.

3) [Install and configure](https://github.com/proteomicsunitcrg/rawocop/wiki#installation) the rawocop in your preferred Windows computer. Make sure to configure the rawocop "Backup" folder 
![backup_folder](https://user-images.githubusercontent.com/1679820/215075008-bf3a5fc7-a67e-4f5d-aae5-daad1e0dfad4.png)
 in the `incoming_folder` of the [bioinformatics pipeline](https://github.com/proteomicsunitcrg/atlas/blob/main/assets/defaultlab_run_modes.csv). Also remember to check the "Append database to QSample" checkbox 
![append_checked](https://user-images.githubusercontent.com/1679820/215075066-f8a77af8-0941-41e6-b025-915ba75266b5.png)
. 

