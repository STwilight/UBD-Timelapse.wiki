**System requirements**  
For use this solution you will need:
* Linux OS with bash shell:
  * [Wget software package](https://www.gnu.org/software/wget/) for file downloading;
  * [FFmpeg solution](https://www.ffmpeg.org/) ([static builds](https://www.johnvansickle.com/ffmpeg/) can be also used) or Avconv utility from [Libav tools](https://libav.org/) for video processing;
  * Cron software utility for scheduling time-based jobs (*optionally*);
* Windows OS with enabled console:
  * [CRC32 sum calculation tool](http://esrg.sourceforge.net/utils_win_up/md5sum/) for generating CRC32 hash sums;
  * [FFmpeg solution](https://www.ffmpeg.org/) ([static builds](https://ffmpeg.zeranoe.com/builds/) can be also used) for thumbnails processing.

**Installing on Linux OS**  
Linux part of the solution is responsible for downloading and converting video file to thumbnails.  

**Updating packages**  
For fetching info about last packages versions use command ```sudo apt-get update```.  
After that you'll need to run ```sudo apt-get upgrade -y command``` for updating already installed packages.  

**Installing wget**  
For video files downloading we need *wget* software package.  
To install it we must execute next command: ```sudo apt-get install wget -y```.  

**Installing video processing software**  
You can choose which software do you want to use (at this time *FFmpeg* and *Libav* are supported).  

For installing *FFmpeg* (if package is available for your system), you must run ```sudo apt-get install ffmpeg -y```.  
If *FFmpeg* package is not available, you must build it from *sources* by yourself or use *static builds* (see instructions below).  

If it's suitable for you, then you can use static build of *FFmpeg* for your hardware architecture instead of installing package from repository.  
For this you will need after project sources fetching replace ```ffmpeg``` binary file (*release 3.3.3* for *armel 32 bit architecture* provided by default) in ```linux/tools``` folder with appropriate file and mark it as executable, using ```sudo chmod +x /home/ubdm/linux/tools/ffmpeg``` command.  

For installing *Libav* (if package is available for your system), you must run ```sudo apt-get install libav-tools -y```.  
If *Libav* package is not available, you must build it from *sources* by yourself.  

**Installing git**  
For fetching project sources we need *git* to be installed.  
It can be done by using command ```sudo apt-get install git -y```.  

**Fetching sources**  
Now project files can be downloaded via *git* using command:  
```sudo git clone https://github.com/STwilight/UBD-Timelapse /home/ubdm```.  