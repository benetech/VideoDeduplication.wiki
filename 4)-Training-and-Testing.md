# Training Data

Our pipeline relies on two neural network models:

* VGG16
* Siamese Neural Network (trained with triplet loss)

Model 1 is called a "pre-trained" model as it is the industry standard when training a large-scale model on a large dataset and then publishing for widespread use. In this case, Model 1 was pre-trained on the Imagenet Dataset, one of the most popular computer vision datasets.

Model 2 is trained using the CC_WEB_VIDEO dataset which contains sets of near-duplicate videos. The dataset provides our model sets of similar videos and labeled diversions that allow the model to create fine-grained fingerprints.

Although intended for media from conflict or repressive environments, such as Syria, neither model solely relies on specific data related to conflict zones or other sensitive material. 

For more information, please refer to the reference implementation/paper used by our project "[Near-Duplicate Video Retrieval with Deep Metric Learning](https://openaccess.thecvf.com/content_ICCV_2017_workshops/papers/w5/Kordopatis-Zilos_Near-Duplicate_Video_Retrieval_ICCV_2017_paper.pdf)".

# Performance and Reliability

# Partner Testing and Feedback 
