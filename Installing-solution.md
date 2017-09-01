**This solution consists of two parts:** for [Linux OS](#installing-on-linux-os) and for [Windows OS](#installing-on-windows-os).

### Installing on Linux OS
Linux part of the solution is responsible for downloading and converting video file to thumbnails.  
* [Updating packages](#updating-packages)
* [Installing wget](#installing-wget)
* [Installing video processing software](#installing-video-processing-software)
* [Installing cron](#installing-cron)
* [Installing git](#installing-git)
* [Fetching sources](#fetching-sources)
* [Manual script executing](#manual-script-executing)
* [Setting up cron scheduler](#setting-up-cron-scheduler)

#### Updating packages
For fetching info about last packages versions use command ```sudo apt-get update```.  
After that you'll need to run ```sudo apt-get upgrade -y``` command for updating already installed packages.  

#### Installing wget
For video files downloading we need *wget* software package.  
To install it we must execute next command: ```sudo apt-get install wget -y```.  

#### Installing video processing software
You can choose which software do you want to use (at this time *FFmpeg* and *Libav* are supported).  

For installing *FFmpeg* (if package is available for your system), you must run ```sudo apt-get install ffmpeg -y```.  
If *FFmpeg* package is not available, you must build it from *sources* by yourself or use *static builds* (see instructions below).  

If it's suitable for you, then you can use static build of *FFmpeg* for your hardware architecture instead of installing package from repository.  
For this you will need after project sources fetching replace `ffmpeg` binary file (*release 3.3.3* for *armel 32 bit architecture* provided by default) in `linux/tools` folder with appropriate file and mark it as executable, using ```sudo chmod +x /home/ubdm/linux/tools/ffmpeg``` command.  

For installing *Libav* (if package is available for your system), you must run ```sudo apt-get install libav-tools -y```.  
If *Libav* package is not available, you must build it from *sources* by yourself.  

#### Installing cron
For scheduling tasks we can need in cron tool.  
To install it simply run command ```sudo apt-get install cron -y```.  

#### Installing git
For fetching project sources we need *git* to be installed.  
It can be done by using command ```sudo apt-get install git -y```.  

#### Fetching sources
Now project files can be downloaded via *git* using command:  
```sudo git clone https://github.com/STwilight/UBD-Timelapse /home/ubdm```.  

#### Manual script executing
To run the script we need to pass several options for it.  
Script accepts two options:  
1. **URL address of videostream/file** (which must begins with `http://` or `https://` and end with `.mp4` file extension);
1. **Video encoder name** (`ffmpeg` or `avconv`). Note, that **this option** is **optional**.  
If it's not specified, *FFmpeg* encoder will be used by default.  

So **full launch string** can be look like this (fetching file using *http* link, *avconv* encoder will be used):  
```sudo /home/ubdm/linux/process_video.sh http://<path to video file>/<file name>.mp4 avconv```.  

**Short version of this string** can be like (fetching file using *https* link, *ffmpeg* encoder using by default):  
```sudo /home/ubdm/linux/process_video.sh https://<path to video file>/<file name>.mp4```.  

Script will create several directories near itself:
* `log` – directory containing log files named like `YYYY-MM-DD_proc-video.log`, where:
  * **YYYY** – year, when script was launched, *4 digits*;
  * **MM** – month (*01 .. 12*), when script was launched, *2 digits*;
  * **DD** – day (*01 .. 31*), when script was launched, *2 digits*.
* `scr` – directory with subdirectories, named like `YYYY-MM-DD`, which contains thumbnail files with naming pattern `YYYY-MM-DD_HH.NN_SS.jpg`, where:
  * **HH** – hour (*00 .. 23*), when video file was fetched, *2 digits*;
  * **NN** – minute (*00 .. 59*), when video file was fetched, *2 digits*;
  * **SS** – seconds (*05, 15 .. 55* by default) of video file content, *2 digits*.
* `tmp` – directory for temporary files, which will be deleted after processing (here is stored received video file) with naming pattern `YYYY-MM-DD_HH.NN.mp4`.

#### Setting up cron scheduler
Cron tasks can be set as for *current user*, as for *root user* or *any other*, which you will choose.  
Please note, that there listed only common commands for basic understanding.  
For more information please refer to crontab manual (by using ```man crontab``` command).  

### Installing on Windows OS