# Install and Configure Docker for Windows 

## **Video Guide:**  https://youtu.be/L2JRxDHizX4

1. Review the information and download installer: https://docs.docker.com/docker-for-windows/install/

2. During installation all of the default options are fine. 

    DO NOT check the option to ‘use windows containers instead’
3. If you have not previously used virtualization – you may be prompted during installation to ‘enable Hyper-V’. You should let Docker enable this and your machine will be restarted
4. After the restart, Docker Desktop should start within a minute or so. You can see when it is started by the whale-shaped icon in the task bar.
5. For best performance, you should right-click the docker icon in the task bar and click Settings>Advanced.

    Depending on the size of your machine, you should adjust the defaults to allow Docker to use increased CPU cores and Memory. I recommend a minimum of 4 CPU cores and 6,144-8,192 MB of Memory. The higher these are, the faster things will process.

Once the above has been completed. Open a command prompt window and type the ‘docker’ command to confirm that the Docker service is available and returning the help guide.


# Preparing and Running Deduplication Program

## **Video Guide:** https://youtu.be/dUC3BGpGf7c

## Setting up your videos to be processed
All of the below can be customized within the script, but these are the defaults that will help make the process as easy as possible.

1. On your C:/ drive create a folder called ‘datadrive’
2. Within datadrive create a subfolder called ‘test_dataset’
3. Populate the videos you wish to analyze into ‘test_dataset’

The minimum number of videos for a single run is 20. For your first test I recommend around 50 videos. 

## Launching the prebuilt container
Once your files are set up, open the command prompt and run the following command:

`docker run -it -v c:/datadrive:/datadrive johnhbenetech/videodeduplication`

Explanation:

| Command | Description |
| --- | --- |
| `docker run` | create a new virtual machine from an existing image |
| `-it` | Interactive mode, after launch you will be able to give commands to the container |
| `-v c:/datadrive:/datadrive` | Allow my C:/datadrive folder to be seen by the container as /datadrive |
| `johnhbenetech/videodeduplication` | The name of the prebuilt image to use |

After running this command, Docker will display several progress bars as it starts to download the image from the cloud. On the first run, Windows may ask you for permission to allow access to your C:/ drive - you should allow this in order for the videos to be visible to the container. After completing the download, the container will boot and you should see something similar to the following:

![tensorflow terminal](https://github.com/johnhbenetech/img/blob/master/tf.png?raw=true)

## Processing Your Videos

Before beginning we must first activate the correct python environment, this is accomplished by running:

`conda activate winnow`

The (base) in front of your prompt should change to (winnow) if everything is done correctly. Once that is activated, you should run:

`python extract_features.py`

At this point there will be some initialization output, followed by a progress bar. Since this is only using the CPU, you can expect the processing to take 30-60s per video. Output is as follows:

![](https://github.com/johnhbenetech/img/blob/master/tf2.png?raw=true)

Once that process is completed, you will be returned to the prompt. You can then run:

`python generate_matches.py`

This will generate a CSV report in the 'datadrive' directory listing pairs of video filenames that match, as well as a calculated 'distance' between those videos.

* Any two videos with distance below 0.3 are likely duplicates
* Above 0.3, there's a good chance of finding related videos up to 0.54.
* From 0.55 to 0.65, there is a lower chance of finding related videos
* Above 0.65 related videos are sporadic

