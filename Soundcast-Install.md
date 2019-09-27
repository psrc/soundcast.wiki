The following steps must be performed before Soundcast can be run. This procedure should only be necessary to follow once for a new modeling machine. 

## Recommended hardware specifications

* Windows-based operating system
* 12 or more logical processors
* 32 or more GB RAM
* 130 GB hard disk space

PSRC runs models on in-house and cloud servers. Local servers are configured with Windows Server 2012, 32 GB RAM, and have two sockets, each with 12 cores, for a total of 24 logical processors. The two processors are Intel Xeon E5-2643 V3 @3.40 GHZ. 

Cloud servers are provided by AWS, which allow scalable machine power. An ideal AWS machine is "z1d-6xlarge," which provides 32 virtual CPUs and allows up to 244 GB of memory, at a cost of $3.60/hour (as of fall 2018). Lower-powered machines (such as c5.4xlarge [16 CPUs, 32 GB of memory, at $1.42/hour] have also been used, with a somewhat slower run time.


## Clone Soundcast Repository
Download the code base as a [ZIP file](https://github.com/psrc/soundcast/releases/tag/v2.1.1), or use a [Git GUI or command line utility](https://git-for-windows.github.io/). For those unfamiliar with Git, we recommend downloading the code as a ZIP file for simplicity. 

**NOTE:** before unzipping any inputs or code, **be sure the folder is "unblocked"** by right-clicking the downloaded, zipped folder to access "Properties" -> "General"; check the boxed labeled "Unblock" in the Security section at the bottom of the window. 

## Virtual Environment Setup
Soundcast is designed to run in a virtual environment, which maintains a consistent set of Python library versions separate from other Python installations. To setup a new virtual environment for Soundcast on a new machine:

* Download and install the Anaconda python library set. Here is a download [link to install Python 2.7 Anaconda version 2-4.3.1](https://repo.continuum.io/archive/Anaconda2-4.3.1-Windows-x86_64.exe) for SoundCast. We have found that May-June 2018 versions of Anaconda are not working well, so we've linked you to an anaconda version from 2017. _Here is a link to the page that contains [all the Anaconda versions](https://repo.continuum.io/archive/) in case you need them. 


    * When prompted: 
         * Install for "Just Me" to avoid admin issues 
         * The default install path is long. You may prefer to change it to a simpler path like `C:/Anaconda`
         * Add Anaconda to the PATH and register Anaconda as default Python 2.7
    
* After installed, open an Anaconda prompt and navigate to the downloaded/cloned [Soundcast repository](https://github.com/psrc/soundcast). (e.g., `cd C:\users\jane\soundcast_test\soundcast-2.1`)
* **NOTE 9.27.19**: the virtual environment install file included in Soundcast 2.1.1 (inputs\model-spec.yml) is out of date and may not install properly. [Please update the file from this link] (https://github.com/psrc/soundcast/blob/dev/inputs/model-spec.yml) before running the following step. The text can be copied or the entire YML file can be downloaded to replace the version from 2.1.1. 
* Run the following command to build a virtual environment called "model" for running Soundcast:
    `conda env create -f inputs\model-spec.yml`
* This could take several minutes. If you need to uninstall the "model" environment at any point, you can use the command: `conda env remove -n model`
* This newly-created virtual environment *must be activated* to run Soundcast. To activate it run:
    **`activate model`**
* After activating the "model" environment, type **conda install xlrd** to install one more library.
* **Every time a new prompt is opened, the virtual environment must be activated as above.** This ensures that Python is using the correct set of libraries to run Soundcast. 

## Emme Setup
After installing Anaconda, change Emme's settings to use the Anaconda installation by default. Otherwise, scripts that interact with Emme will use another Python install without the necessary libraries. To change the Python version used by Emme, select Tools (from the main taskbar) and click 'Application Options'. 

Under the Modeller tab, replace the "Python path" field with the path to your Anaconda virutal environment. The virtual environment is always stored in the `env\model` directory of the Anaconda install. For instance, if Anaconda is installed at `C:\Anaconda`, the virtual environment path is `C:\Anaconda\env\model`. 

Click "Apply" and "Install Modeller Package". If installed properly, the button should change to "Update Modeller Package." This process is copying a path file to redirect your Anaconda library to search for libraries in the Emme install when not found in Anaconda. 

Additionally, it's recommended to change the following paths for Toolboxes in the Application Options windows from above:

    - %<$ProjectPath>%\standard.mtbx
    - %<$EmmePath>%\toolboxes\manual.mtbx

To check that Emme is working properly for the "model" environment, open an Anaconda prompt and try the following commands:

     > activate model
     > python
     >>> import inro
     >>> import inro.emme.desktop.app

These commands import Inro's Python libraries into the "model" enviornment; if all is well, there should be no error messages. 

## .NET Framework

[The Daysim demand model](https://github.com/RSGInc/DaySim/wiki) is built within the .NET framework. The correct version of .NET is required for all Daysim libraries to function properly.  Currently, Visual Studio 2015 contains the correct framework. If an error occurs regarding a dll file (such as HDFDotNet), check that your Visual Studio version is correct.

-----
### ----> Next Install Step: [Setup](https://github.com/psrc/soundcast/wiki/Setup)