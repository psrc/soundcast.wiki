## Running Soundcast
To start a Soundcast run, [clone this repository](https://github.com/psrc/soundcast/wiki/Soundcast-Install#clone-soundcast-repository) or download as a ZIP file, [download inputs](https://github.com/psrc/soundcast/wiki/Setup#input-files), and set [configuration parameters](https://github.com/psrc/soundcast/wiki/Setup), then open the Emme Shell. Use the shell to navigate to the Soundcast directory (e.g., 'cd D:/user/models/soundcast'). Note that the Emme Shell is more dependable than the standard Windows command prompt or the Anaconda prompt, so we recommend using it to run Soundcast.

### Running with UV (Recommended)
If using [uv](https://github.com/psrc/soundcast/wiki/Soundcast-Install#option-1-uv-preferred), open a command prompy, navigate to the location of the uv project directory, and activate the environment.

<img width="705" height="236" alt="image" src="https://github.com/user-attachments/assets/90b57356-cbb5-4405-bfdd-1a4c82b60249" />

If properly activated, you should see (soundcast-env) at the beginning of the command prompt. 

### Running with Anaconda
From the Emme Shell, start the virtual environment:
`activate model_py3`

Next to the cursor, you should see "(model_py3)" indicating your virtual environment is active. To start a new run:
`python run_soundcast.py`

Sit back and relax. Run times are about 18 hours on PSRC servers. 

[Running in the Amazon Cloud](https://github.com/psrc/soundcast/wiki/Running-in-the-Amazon-Cloud)

----
### Next Step: [Interpret Results](https://github.com/psrc/soundcast/wiki/Model-Results)