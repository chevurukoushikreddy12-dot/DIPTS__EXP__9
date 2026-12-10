# DIPTS__EXP__9
# Experiment: Image Morphological Operations Using OpenCV


# DEVELOPED BY:
## Name: chevuru koushik
## REg.No: 212225240028
## Date:04-12-2026
## Aim
To implement and study basic morphological operations, namely **Erosion and Dilation**, on a grayscale image using OpenCV and NumPy.

## Objective
- To create a grayscale image using NumPy.
- To insert text into the image using OpenCV.
- To create a structuring element (kernel).
- To perform image erosion and dilation.
- To compare the original, eroded, and dilated images.

## Requirements

**Software Requirements:**
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## Theory

Morphological image processing is a technique used in digital image processing to analyze and modify the shape and structure of objects in an image.

It uses a small matrix called a **Structuring Element (Kernel)** to perform operations on the pixels of an image.

### 1. Erosion

Erosion is a morphological operation that reduces the boundaries of foreground objects in an image.

- It makes white objects thinner or smaller.
- It removes small noise and unwanted white pixels.
- It can separate objects that are connected by thin regions.

### 2. Dilation

Dilation is a morphological operation that expands the boundaries of foreground objects in an image.

- It makes white objects thicker or larger.
- It fills small gaps between objects.
- It can connect nearby objects.

### 3. Structuring Element (Kernel)

A structuring element is a small matrix used to determine how morphological operations are performed.

In this experiment, a 5 × 5 matrix of ones is used as the structuring element.

## Procedure

1. Import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank grayscale image using NumPy.
3. Insert the text "MORPHOLOGY" into the image using `cv2.putText()`.
4. Display the original image.
5. Create a 5 × 5 structuring element using `np.ones()`.
6. Apply erosion using `cv2.erode()`.
7. Apply dilation using `cv2.dilate()`.
8. Display the eroded and dilated images.
9. Compare all three images: original, eroded, and dilated.

## Python Implementation
## Code:
~~~
# Step 1: Import required libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

~~~
## Code:
~~~
# Step 2: Create a blank image using NumPy
image = np.zeros((300, 600), dtype=np.uint8)
~~~
## Code:
~~~
# Step 3: Insert text onto the image
cv2.putText(
    image,
    'MORPHOLOGY',
    (50, 170),
    cv2.FONT_HERSHEY_SIMPLEX,
    2,
    255,
    5,
    cv2.LINE_AA
)

~~~
## Output:
<img width="855" height="205" alt="image" src="https://github.com/user-attachments/assets/8a647287-6c2f-4e99-b4f7-52613c549b60" />

## Code:
~~~
# Step 4: Display the original image
plt.figure(figsize=(10, 4))
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')
plt.show()

~~~
## Output:
<img width="787" height="426" alt="image" src="https://github.com/user-attachments/assets/41b8be14-c861-432b-a2e2-a23488b2ac72" />

## Code:
~~~
# Step 5: Create a structuring element (kernel)
kernel = np.ones((5, 5), np.uint8)
print(kernel)

~~~
## Output:
<img width="467" height="216" alt="image" src="https://github.com/user-attachments/assets/6080aeae-dff5-4251-843f-3a2bc21d4a9c" />

## Code:
~~~
# Step 6: Image Erosion
eroded_image = cv2.erode(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')
plt.show()

~~~
## Output:
<img width="791" height="427" alt="image" src="https://github.com/user-attachments/assets/7b53a217-b53d-4a06-898a-b3bbf0c30715" />

## Code:
~~~
# Step 7: Image Dilation
dilated_image = cv2.dilate(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')
plt.show()

~~~
## Output:
<img width="786" height="423" alt="image" src="https://github.com/user-attachments/assets/5922462a-9738-4807-99b1-2eb10c27ca16" />

## Code:
~~~
# Step 8: Compare Original, Eroded and Dilated images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')

plt.tight_layout()
plt.show()

~~~
## Output:
<img width="1263" height="226" alt="image" src="https://github.com/user-attachments/assets/f758aa39-1e92-40b2-adf0-6959de7b3066" />



## Result

Thus, the morphological operations **Erosion and Dilation** were successfully implemented using OpenCV. The experiment demonstrates how erosion reduces the size of foreground objects, whereas dilation increases their size using a structuring element.
