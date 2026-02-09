Requirements to run final_project_CNN_code:
This code assume the library/modules needed have been downloaded:
- tensorflow
- matplotlib.pyplot
- numpy
- pandas
- cv2
- os
- sklearn
- random

The dataset from the github repository > https://github.com/vc1492a/Hey-Waldo?tab=readme-ov-file#readme

The folder paths can be adjust according to how you extracted the data from the downloaded files
A small portion of the entire dataset, ONCE loaded into "initial_data" must be section off into a completely separate folder for prediction testing.
In my case, I called this the "val_data", atleast 3 images should be there.

To run the sliding window code portion, you will need to have run the CNN code and create the best fit model. The also assumes that for everytime the code was run, Model 1 was the outcome winner. This should be adjusted according the each case when the code was separately run.

The image_path variable includes the folder path for an "original image". This folder path should be adjust accordingly as well.