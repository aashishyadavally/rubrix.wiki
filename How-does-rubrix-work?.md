``rubrix`` makes use of multiple deep learning models to do several complicated image/text related tasks.

**1. Image Search**
  * _Architecture_

   <img align="center" width="690" height="400" src="https://github.com/aashishyadavally/rubrix/blob/main/notebooks/images/architecture_imsearch.png">

  * _Video Summary_

   Click on the GIF below to learn how image search in ``rubrix`` works:

   [![Watch the video](https://github.com/aashishyadavally/rubrix/blob/main/notebooks/images/rubrix.gif)](https://www.youtube.com/watch?v=H2BvG0tvyiI)

**2. Reverse Image Search**
  * _Architecture_

   <img align="center" width="690" height="400" src="https://github.com/aashishyadavally/rubrix/blob/main/notebooks/images/architecture_rimsearch.jpeg">

  * _Summary_

    The reverse image search algorithm in ``rubrix`` can be broken down into three main steps:
    - Using an image recognition model, extract feature vectors for all the images in the database.
    - When the user uploads an image:
        1. Extract all the objects in the image using YOLOv4 algorithm.
        2. From the inverse image index mapping different objects to the images containing them, prune to extract relevant images, i.e. those containing the objects as in the user-uploaded image.
    - Calculate the similarity scores of the feature vector corresponding to the user-uploaded image with those corresponding to all pruned images, and return the top-5 results.
