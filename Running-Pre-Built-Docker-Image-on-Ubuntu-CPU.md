# **Video Guide:** https://youtu.be/kX9SzWTA6JE

# Install and Configure Docker 

The easiest, most consistent method for installing Docker on Ubuntu can be found at: https://get.docker.com/

run:

`curl -fsSL https://get.docker.com -o get-docker.sh`

followed by:

`sh get-docker.sh`


Once the above has been completed. Open a command prompt window and type the ‘docker’ command to confirm that the Docker service is available and returning the help guide.


# Preparing and Running Deduplication Program

## Setting up your videos to be processed
All of the below can be customized within the script, but these are the defaults that will help make the process as easy as possible.

1. On your root directory create a folder called ‘datadrive’
2. Within datadrive create a subfolder called ‘test_dataset’
3. Populate the videos you wish to analyze into ‘test_dataset’

The minimum number of videos for a single run is 20. For your first test I recommend around 50 videos. 

## Launching the prebuilt container
Once your files are set up, open the command prompt and run the following command:

`docker run -it -v /datadrive:/datadrive johnhbenetech/videodeduplication`

Explanation:

| Command | Description |
| --- | --- |
| `docker run` | create a new virtual machine from an existing image |
| `-it` | Interactive mode, after launch you will be able to give commands to the container |
| `-v /datadrive:/datadrive` | Allow my /datadrive folder to be seen by the container as /datadrive |
| `johnhbenetech/videodeduplication` | The name of the prebuilt image to use |

After running this command, Docker will display several progress bars as it starts to download the image from the cloud. After completing the download, the container will boot and you should see something similar to the following:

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

