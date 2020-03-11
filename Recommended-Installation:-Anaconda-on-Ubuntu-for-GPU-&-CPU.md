The following installation is our recommended and most tested method. It has been tested on Ubuntu v16 and v18 with both GPU and CPU-only configurations.



# Installing Anaconda

In order to install both the Python programming environment and necessary package management software - install the **Anaconda Python 3.7** software following the instructions here: https://www.anaconda.com/distribution/

Find additional Anaconda documentation here: https://docs.anaconda.com/anaconda/install/linux/




# Downloading latest source code

Ensure the git library is installed on your machine:
`sudo apt install git`

Once installed, navigate to the directory you wish to work within and run the following to get the latest source code:
`git clone https://github.com/benetech/VideoDeduplication.git`




# GPU Only - Use proprietary NVIDIA driver

By default, most linux distros use an open source version of GPU drivers. The optimizations required for machine learning require use of the proprietary NVIDIA drivers (please note, the core TensorFlow library we use only supports NVIDIA GPUs).

You can change the driver used on Ubuntu using the 'Additional Drivers' tab in the 'Software & Updates' utility. Detailed instructions here: https://www.cyberciti.biz/faq/ubuntu-linux-install-nvidia-driver-latest-proprietary-driver/




# Downloading required packages

Now that our environment is set up, we will install the required packages for our tool. From within the 'VideoDeduplication' directory containing the source code - run one of the following commands:

## GPU Version

`conda env create -f environment-lean-gpu.yaml`

## CPU-only Version

`conda env create -f environment-lean.yaml`



# Organizing your Videos

All of the below can be customized within the script, but these are the defaults that will help make the process as easy as possible.

1. On your root directory create a folder called ‘datadrive’
2. Within datadrive create a subfolder called ‘test_dataset’
3. Populate the videos you wish to analyze into ‘test_dataset’

The minimum number of videos for a single run is 20. For your first test I recommend around 50 videos. If you wish to override these defaults, they can be changed in the 'config.yaml' file in the 'VideoDeduplication' directory.

If you wish to use a different location for storage, defaults can be overwritten in the config.yaml file in the VideoDeduplication directory.

# Running the Scripts

Before beginning we must first activate the correct python environment, this is accomplished by running:

`conda activate winnow`

or for GPU:
`conda activate winnow-gpu`

The (base) in front of your prompt should change to (winnow) if everything is done correctly. Once that is activated, from within the 'VideoDeduplication' directory you should run:

`python extract_features.py`

At this point there will be some initialization output, followed by a progress bar. Since this is only using the CPU, you can expect the processing to take 30-60s per video. Output is as follows:
![terminal output](https://raw.githubusercontent.com/johnhbenetech/img/master/tf2.png)

Once that process is completed, you will be returned to the prompt. You can then run:

`python generate_matches.py`

This will generate a CSV report in the 'datadrive' directory listing pairs of video filenames that match, as well as a calculated 'distance' between those videos.

* Any two videos with distance below 0.3 are likely duplicates
* Above 0.3, there's a good chance of finding related videos up to 0.54.
* From 0.55 to 0.65, there is a lower chance of finding related videos
* Above 0.65 related videos are sporadic







 







