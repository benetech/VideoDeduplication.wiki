# What it is

JusticeAI is an open source platform and suite of tools that strategically apply machine learning, computer vision, and metadata analysis to sort, identify, and analyze digital media. The software processes digital media libraries, creating an index of unique “fingerprints” (a signature of 300-500 characters) that represent the content of each piece of media but that cannot be reverse engineered to reproduce the original file. For video, the software captures the fingerprint of a sampling of frames in the video, detects the number of scenes in a video and fingerprints each, and finally, condenses the frame fingerprints into a single video-level fingerprint. These fingerprints can then be used to perform a number of functions, including video deduplication, scene matching, and basic object recognition. The platform provides user-friendly visualizations so users can interact with and understand the results of the media processing. 

# Background

The idea for JusticeAI was borne out of conversations Benetech had with Syrian civil society organizations and the UN’s “International, Impartial, and Independent Mechanism (IIIM) to assist in the investigation and prosecution of persons responsible for the most serious crimes under International Law committed in the Syrian Arab Republic since March 2011.” 

Since 2011, Syrian journalists, media activists, civilian bystanders, and armed groups have been collecting footage of the conflict and posting the footage to YouTube and other social media platforms. Human rights organizations began scraping, archiving, and analyzing the online videos to advocate for an end to the conflict and to promote truth and justice for their country. Due to these digital innovations as well as the protracted and widespread nature of the violence, Syria quickly became the most documented conflict in history. When the UN General Assembly established the IIIM in December 2016, the amount of information that the newly formed entity was being mandated to collect, store, and analyze was staggering. 

In an effort to support the efforts of human rights and war crimes investigators, Benetech set out to address challenges related to video and to create a platform where 1) civil society groups could gain insights into their data collections and securely coordinate by better understanding which parts of their collections overlap and 2) the IIIM could work more efficiently by gaining a birds-eye-view into the data landscape, enabling more targeted and informed ingestion of structured data.

# Potential Benefits 

The benefits of the JusticeAI platform and tools are numerous. They include: 

* Automatic clustering of media according to duplicate, near duplicate, and related content with 99% recall and precision rates and processing times as fast as 2-3 seconds per video.
* Ability to utilize processing results to sort, identify, and triage media for review.
* Ability to compare fingerprints across data siloes (within an organization or network of organizations) to determine which media is in common, thereby facilitating coordination and avoiding duplicative efforts. 
* Ability to access the web application through a secure account in the cloud or by installing on your local server. 
* Object recognition & reverse frame search "on the fly" without needing to train a new algorithm or reprocess videos, to catalogue media based on basic objects like helicopter, smoke plume, and tank. 
* Detection of scenes in a video and creation of a fingerprint for each to increase clustering accuracy through scene-by-scene matching. 
* Automatic extraction of media metadata, such as video length, EXIF data if available, a standard sha-256 hash, quality, and the existence of audio. 
* Ability to minimize your staff’s exposure to graphic content by limiting the amount of media they need to review. 

# Functions Not Included in JusticeAI

Although the JusticeAI platform provides a wide range of functionalities, it does not address all aspects of video as evidence. Among the functionalities we are frequently asked about, JusticeAI does not offer: 

* Automated authentication. These tools cannot authenticate media automatically or verify whether a video is a deepfake. By clustering data, an investigator is empowered to more easily triangulate data, assisting with establishing provenance, geolocation, etc., but this tool does not automate these complex methods. 
* Establishment of chain of custody. Chain of custody of digital media is multifaceted and is as much about human processes as it is about digital security and hashing. While there is a functionality in the tool to generate a cryptographic hash for each media file, this is not sufficient for chain of custody purposes. 
* Facial Recognition. JusticeAI does not offer facial recognition in its suite of machine learning tools. A combination of ethical and practical considerations factored into our decision not to offer facial recognition. The “template creation/object recognition” feature enables users to identify whether a video frame contains a human, but cannot detect anything more specific than that.   
* OCR and Transcription: JusticeAI currently does not have the ability to automatically transcribe text or speech contained in a video, but this may be an area Benetech explores in future iterations of the tools.  

# Target Users

The platform was built to support entities that hold media of human rights abuses and potential war crimes, but is useful for anyone working with a large digital media collection, particularly open source video with missing and/or inaccurate metadata. It is also useful for organizations and networks of organizations that are seeking to make secure connections between and among data silos. Although the JusticeAI open source software is available to anyone, Benetech focuses its support on partnerships with human rights defenders, international war crimes prosecutors, truth commissions and memorialization projects, reparations programs, investigative journalists, and other civil society actors working to shed light on state repression and promote justice and redress for victims of atrocities. 

# Licensing

JusticeAI has been developed and is being distributed under a free/open source license.

# Acknowledgement 

Benetech would like to acknowledge that JusticeAI would not be possible without the videos filmed by people in Syria who risked and sometimes gave their lives to document what was happening around them as well as the tireless work of civil society organizations like the Syrian Archive and the Syria Justice and Accountability Centre. With the videos and feedback from our Syrian partners, we were able to train the algorithms that underpin the JusticeAI platform and improve the platform’s functionalities. Our hope is that these tools will in turn play a role in supporting meaningful advocacy and justice efforts for Syria and other parts of the world where repression and conflict undermine human dignity, truth, and a just peace.  
