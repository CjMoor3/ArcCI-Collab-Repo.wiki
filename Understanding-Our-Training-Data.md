# Arc-CI Training Data

Our dataset will be stored in the COCO (Common Objects in Context) format. On this page, we will explain the organizational structure of COCO and describe how it is relevant to using this module.

COCO file objects are .json files divided into two dictionaries- images and annotations. The "images" dictionary holds data pertaining to the images used in manual classification, and "annotations" contains the segmentation masks created from those images in the classification process. Both dictionaries have unique data keys which will be discussed below.


## "images"

The "images" dictionary holds the file name, size, and identification number of images used in the classification process so that we can link our classification masks.

### "file_name"

"file_name" is the first key in the images dictionary. When data is saved, all images used to create annotations will be appended to the images dictionary starting with that image's file name. Each image is given a standardized file name that starts with "img-" and is followed by the images corresponding Universally Unique ID (UUID), and the images file extension. The UUID present in the image file name should be identical to the "id" data key in the images dictionary as they are the same.

### "height", "width"

"height" and "width" describe the height and width of each image in terms of pixels. In our Instructions section, we describe why these data keys are important; we should only use data where the images are resized to 256x256 pixels to optimize the accuracy of our data.

### "id"

The "id" key is the last key in the image dictionaries and it stores the UUID of the image. This value is present in its corresponding image's file name and is used to link images to the annotations created from them. The "id" key in the "annotations" dictionary should also be identical to this value.

## "annotations"

Annotations are created when a user chooses to press a classification button while a segment is selected-

### id

`id` is the first key in the annotation dictionaries and stores number for the current segment. 

### image_id

`image_id` is the second key in the annotation dictionaries and is used to store the UUID for the image this segment belongs to.

### category_id

`category_id` is the third key in the annotation dictionaries and is used to store the classification value for this segment, this value is used by the algorithm to determine what kind of segment this is.

### segmentation

`segmentation` is the fourth key in the annotation dictionaries and actually contains a small dictionary with two values. The two values are `size`, and `counts`. 

`size` is the first key and contains the width and height of the image in tuple format such as `(width, height)` 

`counts` is the second key and contains the data determining the size and position of the segments. The data to do this is stored in an RLE (Run Length Encoding), the way 