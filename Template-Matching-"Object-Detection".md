Once you have processed a set of videos, you may experiment with our Template Matching feature using the frame-level representations output by the processing script.

This feature works as follows:

1. Create a directory where you will create your 'templates'
2. For each template you wish to create, make a subdirectory named with the object name
3. Add representative images of the object to each template directory.

## Advice for Images 
It's best to use images that you believe will look similar to those found in your videos. For example, if you were looking for the presence of a particular flag - it's likely that flag would appear on a real-world background (buildings, hanging on a pole, hanging on a wall, etc). In this case, using a very clean, vector version of the flag on a white background wouldn't be a 'representative' image and would be a bad image to include.

You may even consider taking frame captures from your video library, since you know they are 'representative'

## Tuning Results
The script can work with any number of representation images. It works by taking all of the provided images, processing them to create a fingerprint for each, 'averaging' all of these fingerprints to create a 'template' fingerprint, and then finding frames in your processed videos with near distance to that template.

Although the script can work with any number of representative iamges, you want to find a balance between too few and too many. If you only provided a single image of a flag on a pole, for instance, the template may have a hard time finding people holding the flag, or the flag hanging on a wall. Providing too many examples might cause too generous matching as less important aspects start to be emphasized through the matching process.

In our experiments ~10 images per template seems to be a good compromise. Another strategy to employ is to split your objects across separate templates that represent different states. So for example you may have three separate folders: 1. people holding flags, 2. flags on poles, 3. flags on walls. This can help the matching algorithm have more accurate matches while still finding as many related videos as possible.

## Running the Interactive notebook

A demo notebook for analysis is available at 'VideoDeduplication/Template Matching Demo.ipynb'

If you have not installed jupyter you can run:
`conda install jupyter`

You can then launch a jupyter instance by running:

`jupyter notebook`


## Running Template Match
Once you open the notebook, you can change the 'TEMPLATES_PATH' variable to where your template directory is stored. You must also check the last few commands to ensure they match with your config:

se = SearchEngine('data/templates/test-group/CCSI Object Recognition External/*','data/test-data/representations/frame_level/*features.npy', model)

The first parameter should be your template directory, the second parameter should be where your processing results are stored. 

Once those are loaded you can change the final command to include the Template name you want to search, and a distance threshold. For example:

se.find('Flag on wall',threshold=0.07)



