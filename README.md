# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!
## CODE
```
# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Load the Face Image
faceImage = cv2.imread('photo_me.jpeg')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")
faceImage.shape
# Replace the eye ROI with the output from the previous section
faceWithGlassesArithmetic[450:500,670:1020]=eyeRoiFinal

# Display the final result
plt.figure(figsize=[20,20]);
plt.subplot(121);
plt.imshow(faceImage[:,:,::-1]);
plt.title("Original Image");
plt.subplot(122);
plt.imshow(faceWithGlassesArithmetic[:,:,::-1]);
plt.title("With Sunglasses");
```
## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

Feel free to fork, contribute, or customize this project for your creative needs!
## OUTPUT
<img width="805" height="723" alt="image" src="https://github.com/user-attachments/assets/e0189316-f3ee-4553-b73a-b8d37078188d" />
<img width="480" height="60" alt="image" src="https://github.com/user-attachments/assets/0168be14-c561-4e90-9b89-fdbf4454ca8f" />
<img width="316" height="67" alt="image" src="https://github.com/user-attachments/assets/ee74011c-7e7e-4fcc-a777-31ad8f0d4c1d" />
<img width="1006" height="507" alt="image" src="https://github.com/user-attachments/assets/7cfefa84-e9ba-47d0-a588-a2e63f9146f5" />
<img width="1732" height="230" alt="image" src="https://github.com/user-attachments/assets/1e13274a-cbea-49ef-b26b-4aa6409b9a42" />
<img width="761" height="637" alt="image" src="https://github.com/user-attachments/assets/e340b2d7-00ce-45fd-99aa-85eeea64df6d" />
<img width="1741" height="143" alt="image" src="https://github.com/user-attachments/assets/2742c085-e473-48c6-aae1-873c696b5b88" />
<img width="1527" height="712" alt="image" src="https://github.com/user-attachments/assets/b8732444-2588-4183-a259-8ed1fa2d4acc" />
