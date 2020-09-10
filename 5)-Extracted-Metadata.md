In addition to the machine learning components, the software extracts other video metadata. The full list of all metadata that is generated through processing is provided here: 

### Video information:
* Filename
* File type
* Length of Video
* Frame count
* Codec
* Average gray level (this is used to filter out completely black videos)
* Standard SHA-256 hash of file
* EXIF data (if available)
* Fingerprint of video
* Fingerprint of frames
* Has audio (yes/no)

### Scene detection:
* Number of scenes detected
* Duration of each scene
* Average Scene duration
* Fingerprint of each scene

### Template Matching
* Template name
* Closest distance to template in video