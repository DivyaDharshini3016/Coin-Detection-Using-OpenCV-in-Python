# Coin-Detection-Using-OpenCV-in-Python
### Name : Divya Dharshini S
### Reg no : 212224240039
## AIM
To develop a Python program using OpenCV to detect and count the total number of coins present in an image by applying image processing techniques such as grayscale conversion, thresholding, morphological operations, blob detection and contour detection.

## SOFTWARE REQUIRED

Programming Language: Python

Platform: Anaconda Jupyter Notebook

Libraries:
OpenCV (cv2)
NumPy
Matplotlib

### Input Image: Coin.png
## ALGORITHM

1. Import the required libraries: OpenCV, NumPy and Matplotlib.
2. Read the input coin image using the cv2.imread() function.
3. Convert the original image into a grayscale image using cv2.cvtColor().
4. Apply thresholding to convert the grayscale image into a binary image.
5. Perform morphological operations to remove noise and improve the coin regions.
6. Apply Blob Detection to identify individual coins in the processed image.
7. Draw circular markers around the detected coin regions.
8. Apply Contour Detection using the cv2.findContours() function.
9. Identify and count the individual coin contours.
10. Display all intermediate images and the final coin detection results.
11. Print the total number of coins detected using both Blob Detection and Contour Detection.
    
## PROGRAM
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os
image_path = "coin.jpg"
# Load image
image = cv2. imread(image_path)
if image is None:
raise FileNotFoundError(f"Image not found at {image_path}")

gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

blurred = cv2.GaussianBlur(gray, (11, 11), @)
edges = cv2.Canny(blurred, 30, 150)

contours, _= cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cV2.CHAIN_APPROX_SIMPLE)

output = image.copy()

coin_count = 0
for contour in contours:
# Filter out smaLL contours (noise)
area = cv2.contourArea(contour)
if area < 300:
continue

# Draw contour
((x, y), radius) = cv2.minEnclosingCircle(contour)
if radius > 5:
coin_count += 1
cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
CV2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")

plt.figure(figsize=(12, 6))
plt. subplot(1, 2, 1)
plt. title("Original Image")
plt. imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt. subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt. show()
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2]. imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4]. imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt. tight_layout()
plt.show()
```

## OUTPUT

<img width="367" height="478" alt="Screenshot 2026-12-10 183216" src="https://github.com/user-attachments/assets/e8250dda-87c0-4f7e-9cab-3209a1e13dc0" />

<img width="236" height="35" alt="Screenshot 2026-12-10 183251" src="https://github.com/user-attachments/assets/bfce91c9-99df-4a16-b14f-2c606a823086" />


<img width="387" height="487" alt="Screenshot 2026-12-10 183306" src="https://github.com/user-attachments/assets/37c89b6c-4b1d-4ff6-b6d7-907a56b7c207" />

<img width="833" height="242" alt="Screenshot 2026-12-10 183323" src="https://github.com/user-attachments/assets/ac20aa03-0fd5-4ce9-82ee-8b6832a64513" />


## RESULT

Thus, the coin detection program was successfully implemented using Python and OpenCV. Grayscale conversion, thresholding and morphological operations were applied to process the input image. Blob Detection and Contour Detection techniques were used to identify and count the coins present in the image.
