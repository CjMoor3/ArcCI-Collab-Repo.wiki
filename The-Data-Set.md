# The Data set

Our data set will be stored in the COCO (Common Objects in Context) data set format, on this page we will document aspects of the data set, and explain how they are used to store our data.

## Dictionaries

The COCO data set format is contained in .json files, and consists of many nested dictionaries. A dictionary is a way to store data using keys to refer to a value as opposed to an index. An example of a dictionary is shown below.

`{"Name": "Brian", "Age": 24}`

The data set starts with a main dictionary, with three keys in it, each containing a list of dictionaries. These lists will be referred to as sub-dictionaries, and will be explained in more detail below. 

## Images

Images is the first sub-dictionary of the data set. The images dictionary contains all the data necessary in identifying which images have been segmented, and helps to link segment data to image data. 

### file_name

`file_name` is the first key in the images dictionaries, the file_name key is passed the file name of the image that is segmented, when the data is first saved. The format for the file name of the image is standardized and is generated when the image is first cropped, each image should start with `img-` followed by a 36 character long UUID (Universally Unique ID), an example would be `img-b3149ee7-7385-49c2-a468-6eae94b812df`

### height, width

`height` and `width` are the next two keys in the dictionaries, each one is passed the images respective height, and width at the time of segmenting and saving data.

### id

The `id` key is the last key in the image dictionaries and it stores the UUID of the image. This value is used to link the images to the segment dictionaries that will be expanded upon below.

## Annotation

Annotation is the second sub-dictionary and contains all of the data for the segments, the segments are stored as dictionaries, with multiple pieces of data required per segment. Due to this each dictionary in this sub-dictionary will contain multiple keys, but each dictionary still remains as only one segment of an image.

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