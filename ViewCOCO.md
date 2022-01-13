# ViewCOCO GUI

The ViewCOCO GUI is another GUI application stored under the `./debug` directory that allows users to view COCO datasets as they are stored. This is useful for determining whether a specific dataset contains valid data among many other things.

Below I will be explaining how the ViewCOCO GUI works and how to get the most out of it while viewing your COCO datasets.

## Anatomy of the ViewCOCO GUI

![image](https://user-images.githubusercontent.com/33696395/149375591-5d257b8c-5cc9-42d3-8a0b-8ac46ffe42a2.png)

The ViewCOCO GUI has many buttons, most of which are not self-explanatory, therefore below I will address each button and their function in the GUI accordingly. 

### Left Button Panel

![navbut](https://user-images.githubusercontent.com/33696395/149375501-fee15325-b2ee-46b2-bbb0-baa101ffad97.png)

The left side button panel include buttons used for navigating through images in the current dataset, and an open dataset button that allows users to select a new dataset they may like to open. This side panel also includes labels for the bar chart.

### Right Button Panel

![rightbut](https://user-images.githubusercontent.com/33696395/149375509-1a9d7225-63f9-4219-8f58-19b599d740b4.png)

The right side button panel includes buttons used for correcting segmentation errors, these are useful for identifying and changing segments that were given the wrong category ID at the creation of the dataset. The navigation buttons on the right side are used to navigate through the segments in the current image, highlighting the currently selected segment green in the process. Once a segment is green, its category ID can be changed through the use of the small numpad, each number on the numpad corresponds with a category ID and its respective color.

### Bottom Button Panel

![bottom](https://user-images.githubusercontent.com/33696395/149375462-d633c1d3-d04a-4226-a9a9-91c7baf97d3a.png)

The bottom panel includes a few labels that help identify important pieces of data from the current dataset. It also includes a delete button, the delete button is used to delete an images segments from the dataset, it has a confirm pop up that will ask the user to confirm their choice to delete the data beforehand.