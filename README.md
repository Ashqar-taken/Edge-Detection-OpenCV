# Edge-detection-opencv

## Aim

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

---

## Software Required

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

## ⚙️ Algorithm

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply **Sobel operator** using OpenCV to detect edges.

### Step 5:
Apply **Prewitt operator** using custom kernels.

### Step 6:
Apply **Roberts operator** using custom kernels.

### Step 7:
Apply **Laplacian operator** using OpenCV.

### Step 8:
Apply **Canny edge detector** using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

---

## Developed By

- **Name:** Ashqar Ahamed S T
- **Register No:** 212224240018

### Program:

```
import cv2
import matplotlib.pyplot as plt
import numpy as np

img = plt.imread('images.jpg')
img = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)
plt.imshow(img, cmap='gray')
plt.axis('off')

# Sobel Operator 

sobel_img_x = cv2.Sobel(img, cv2.CV_64F, 1, 0, ksize=5)
sobel_img_y = cv2.Sobel(img, cv2.CV_64F, 0, 1, ksize=5)
sobel_img = cv2.magnitude(sobel_img_x, sobel_img_y)
plt.imshow(sobel_img, cmap='gray')
plt.title('Sobel Operator')
plt.axis('off')

## Prewitt Operator
prewitt_kernel_x = np.array([[ -1, 0, 1],[ -1, 0, 1],[ -1, 0, 1]])
prewitt_kernel_y = np.array([[ 1, 1, 1],[ 0, 0, 0],[ -1, -1, -1]])
prewitt_img_x = cv2.filter2D(img, cv2.CV_64F, prewitt_kernel_x)
prewitt_img_y = cv2.filter2D(img, cv2.CV_64F, prewitt_kernel_y)
prewitt_img = cv2.magnitude(prewitt_img_x, prewitt_img_y)
plt.imshow(prewitt_img, cmap='gray')
plt.title('Prewitt Operator')
plt.axis('off')
  

## Roberts Operator
roberts_kernel_x = np.array([[ 1, 0],[ 0, -1]])
roberts_kernel_y = np.array([[ 0, 1],[ -1, 0]])
roberts_img_x = cv2.filter2D(img, cv2.CV_64F, roberts_kernel_x)
roberts_img_y = cv2.filter2D(img, cv2.CV_64F, roberts_kernel_y)
roberts_img = cv2.magnitude(roberts_img_x, roberts_img_y)
plt.imshow(roberts_img, cmap='gray')
plt.title('Roberts Operator')
plt.axis('off')

## Laplacian Operator
laplacian_img = cv2.Laplacian(img, cv2.CV_64F)
plt.imshow(laplacian_img, cmap='gray')
plt.title('Laplacian Operator')
plt.axis('off')

## Canny Edge Detection
canny_img = cv2.Canny(img, 100, 200)
plt.imshow(canny_img, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')


```
---

## Output

###  Sobel Edge Detector
- Detects edges in horizontal and vertical directions  
- Produces gradient-based edge map  
    ![alt text](sobel.png)

###  Prewitt Edge Detector
- Similar to Sobel but simpler kernel  
- Detects directional edges  
    ![alt text](prewitt.png)

###  Roberts Edge Detector
- Detects edges using diagonal gradients  
- Sensitive to noise  
    ![alt text](roberts.png)

###  Laplacian Edge Detector
- Detects edges using second-order derivatives  
- Highlights rapid intensity changes  
    ![alt text](laplacian.png)

###  Canny Edge Detector
- Multi-stage edge detection  
- Produces clean and thin edges  
    ![alt text](canny.png)

---

## Result

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
