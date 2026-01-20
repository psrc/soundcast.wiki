The following steps must be performed before Soundcast can be run. This procedure should only be necessary to follow once for a new modeling machine. 

## Recommended hardware specifications

* Windows-based operating system
* 12 or more logical processors
* 128 or more GB RAM
* 150 GB hard disk space

PSRC runs models on in-house and cloud servers. Local servers are configured with Windows and have 182 GB RAM, with Intel Xeon(R) W-2265 processors @3.50 GHZ. 

Cloud servers are provided by AWS, which allow scalable machine power. An ideal AWS machine is "z1d-6xlarge," which provides 32 virtual CPUs and allows up to 244 GB of memory, at a cost of $3.60/hour (as of fall 2018). Lower-powered machines (such as c5.4xlarge [16 CPUs, 32 GB of memory, at $1.42/hour] have also been used, with a somewhat slower run time.


## Clone Soundcast Repository
Download the code base as a [ZIP file](https://github.com/psrc/soundcast/releases/tag/v3.0.1_RTP), or use a [Git GUI or command line utility](https://git-for-windows.github.io/). For those unfamiliar with Git, we recommend downloading the code as a ZIP file for simplicity. 

**NOTE:** before unzipping any inputs or code, **be sure the folder is "unblocked"** by right-clicking the downloaded, zipped folder to access "Properties" -> "General"; check the boxed labeled "Unblock" in the Security section at the bottom of the window. 

## Virtual Environment Setup
Soundcast is designed to run in a virtual environment, which maintains a consistent set of Python library versions separate from other Python installations. Due to library dependency issues, two virtual environments are used for different purposes.

* Download and install the Anaconda python library set. Here is a download [link to install the latest Python 3 Anaconda version](https://repo.anaconda.com/archive/Anaconda3-2021.11-Windows-x86_64.exe) for SoundCast. 

    * When prompted: 
         * Install for single user only to avoid admin issues 
         * The default install path is long. You may prefer to change it to a simpler path like `C:/Anaconda`
         * Add Anaconda to the PATH and register Anaconda as default Python 3.8
    
* After installed, open an Anaconda prompt and navigate to the downloaded/cloned [Soundcast repository](https://github.com/psrc/soundcast). (e.g., `cd C:\users\jane\soundcast_test\soundcast`)
* Run the following command to build a virtual environment called "model_py3" for running Soundcast:
    `conda env create -f inputs\environment.yml`
* This could take several minutes. If you need to uninstall the "model_py3" environment at any point, you can use the command: `conda env remove -n model_py3`
* This newly-created virtual environment *must be activated* to run Soundcast. To activate it run:
    **`activate model_py3`**
* **Every time a new prompt is opened, the virtual environment must be activated as above.** This ensures that Python is using the correct set of libraries to run Soundcast. 
* Run the following command to build a virtual environment called "summary" for running Soundcast summaries:
    `conda env create -f inputs\summary.yml`
* Soundcast will automatically switch between these two environments as necessary. 

<details>

<summary><h2>Virtual Environment Setup: uv version (1/14/2026- in the process of transitioning from Anaconda to uv)</h2></summary>


Install uv with standalone installers or other package manager of choice from [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)
Run the following command in PowerShell to install uv:

    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

    # Add uv to PATH
    $env:PATH = "$env:USERPROFILE\.local\bin;$env:Path"
    
To verify that uv is installed correctly, open a new Command Prompt and run:

    uv --version

    
In this step, you will build your uv environment. 

- Option 1: To build your uv environment at your preferred directory, run the following commands in Command Prompt.  
  
	    # Create a new uv project directory
	    mkdir <C:\uv_envs\soundcast_env>
	    cd <C:\uv_envs\soundcast_env>
			
	    # Copy .python-version, pyproject.toml, uv.lock files to uv project directory
	    copy <your_soundcast_project_directory>\.python-version 
	    copy <your_soundcast_project_directory>\pyproject.toml
	    copy <your_soundcast_project_directory>\uv.lock
			
	    # Recreate environment
	    uv sync --locked

    
- Option 2: If building environment directly in your soundcast project directory, run the following commands in Command Prompt.
    
	    # Navigate to the downloaded/cloned soundcast project directory
	    cd <your_soundcast_project_directory>
			
	    # Recreate environment
	    uv sync --locked

    
Activate the virtual environment:
    
    .venv\Scripts\activate
    
**Every time a new prompt is opened, the virtual environment must be activated.** This ensures that Python is using the correct set of libraries to run Soundcast.

    <project or uv environment directory>\.venv\Scripts\activate

## Emme Setup
The current version of Soundcast (v3.0 and later) relies on Python 3, and thus requires a Python 3 based version of Emme. PSRC uses Emme version 4.5.1.1. All future releases of Emme will use Python 3 so more recent releases should work as well.

After installing uv, change Emme's settings to use the uv installation by default. Otherwise, scripts that interact with Emme will use another Python install without the necessary libraries. To change the Python version used by Emme, select Tools (from the main taskbar) and click 'Application Options'. 

Under the Modeller tab, replace the "Python path" field with the path to your uv virtual environment (e.g., C:\uv_envs\soundcast_env\.venv). 

Click "Apply" and "Install Modeller Package". If installed properly, the button should change to "Update Modeller Package." This process is copying a path file to redirect your uv package library to search for libraries in the Emme install when not found in your uv environment. 

Additionally, it's recommended to change the following paths for Toolboxes in the Application Options windows from above:

    %<$ProjectPath>%\standard.mtbx
    %<$EmmePath>%\toolboxes\manual.mtbx

To check that Emme is working properly for the "model" environment, open an Command Prompt and try the following commands:

     C:\uv_envs\soundcast_env\.venv\Scripts\activate
     python
     >>> import inro
     >>> import inro.emme.desktop.app

These commands import Inro's Python libraries into the "model" environment; if all is well, there should be no error messages. 

</details>

## Emme Setup
The current version of Soundcast (v3.0 and later) relies on Python 3, and thus requires a Python 3 based version of Emme. PSRC uses Emme version 4.5.1.1. All future releases of Emme will use Python 3 so more recent releases should work as well.

After installing Anaconda, change Emme's settings to use the Anaconda installation by default. Otherwise, scripts that interact with Emme will use another Python install without the necessary libraries. To change the Python version used by Emme, select Tools (from the main taskbar) and click 'Application Options'. 

Under the Modeller tab, replace the "Python path" field with the path to your Anaconda virtual environment. The virtual environment is always stored in the `env\model_py3` directory of the Anaconda install. For instance, if Anaconda is installed at `C:\Anaconda`, the virtual environment path is `C:\Anaconda\env\model_py3`. 

Click "Apply" and "Install Modeller Package". If installed properly, the button should change to "Update Modeller Package." This process is copying a path file to redirect your Anaconda library to search for libraries in the Emme install when not found in Anaconda. 

Additionally, it's recommended to change the following paths for Toolboxes in the Application Options windows from above:

    - %<$ProjectPath>%\standard.mtbx
    - %<$EmmePath>%\toolboxes\manual.mtbx

To check that Emme is working properly for the "model" environment, open an Anaconda prompt and try the following commands:

     > activate model_py3
     > python
     >>> import inro
     >>> import inro.emme.desktop.app

These commands import Inro's Python libraries into the "model" environment; if all is well, there should be no error messages. 

## Set up Environment Variables
Since we are using an Anaconda install with out own libraries for Soundcast, some additional steps may be required to avoid conflicts with Emme's Python libraries. If you are having issues opening the Modeller GUI or experiencing any issues related to Modeller (but can import INRO libraries), the issue is likely with the environment variable definitions. 

Best practice is to do the following after the above steps are complete. 
- add the sub-folder `Library\bin` of the model_py3 environment's folder to the system PATH environment variables (under System Properties -> Environment Variables)
- for example, if the Anaconda environment is installed in this folder `C:\Anaconda\env\model_py3`, add the following to the PATH variable: `C:\Anaconda\env\model_py3\Library\bin`
- Make sure this is at the top of the list of system environment variables.

## .NET Framework

[The Daysim demand model](https://github.com/RSGInc/DaySim/wiki) is built within the .NET framework. The correct version of .NET is required for all Daysim libraries to function properly. The recommend way to optain .NET is by downloading and installing Visual Studio Community (the free version of Microsoft's IDE). When installing, make sure to select .NET libraries as part of the install. After install, open the Visual Studio Installer and modify the install to only use the following versions of .NET:
 - .NET 8.0
 - .NET Framework 4.7.2 targeting pack
 - .NET Framework 4.8 SDK
 - .NET Framework 4.8 targeting pack
 - .NET SDK

## Install Quarto (Required for Validation and Summary Notebooks)

To generate validation and summary reports, you will need to install [Quarto](https://quarto.org/), which enables rendering of the notebooks. Visit [https://quarto.org/docs/get-started/](https://quarto.org/docs/get-started/) and follow the installation instructions


-----
### ----> Next Install Step: [Setup](https://github.com/psrc/soundcast/wiki/Setup)