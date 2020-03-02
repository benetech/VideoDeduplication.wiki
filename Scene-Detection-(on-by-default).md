The Scene Detection feature tells the processing script to identify videos that may contain multiple scenes, split those videos into individual scenes, and then fingerprint each scene individually.

Subsequently, the matching analysis scripts will evaluate these scenes as independent entities.

With the latest code, this detection happens automatically. If you wish to turn it off, it is controlled by the 'detect_scenes' setting in the config.yaml file.

For more advanced interaction, you may explore the jupyter notebook called 'Scene Detection Demo.ipynb' located in the 'VideoDeduplication/notebooks' directory. You can launch a Jupyter environment by running:

`jupyter notebook` 

