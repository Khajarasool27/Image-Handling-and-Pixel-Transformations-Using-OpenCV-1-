# Experiment 1: Image Handling and Pixel Transformations Using OpenCV

### Name: B. Khaja rasool
### Reg.no: 212224230040

## Aim

To perform basic image handling and processing operations using Python, OpenCV, and Matplotlib, including image loading, displaying, drawing shapes, color space conversion, pixel manipulation, resizing, cropping, and flipping.

## Objectives

- To read and display an image using OpenCV and Matplotlib.
- To identify image dimensions and color channels.
- To draw lines, circles, and rectangles on an image.
- To add text to an image.
- To convert images into different color spaces, such as RGB, HSV, Grayscale, and YCrCb.
- To modify selected pixels in an image.
- To resize and crop an image.
- To perform horizontal and vertical flipping operations.

## Algorithm

1. Start the program.
2. Import the OpenCV and Matplotlib libraries.
3. Read the input image using `cv2.imread()`.
4. Convert the image from BGR to RGB format for proper display using Matplotlib.
5. Display the original image.
6. Obtain the image dimensions using the `shape` attribute.
7. Draw a line, circle, and rectangle on the image using OpenCV functions.
8. Add text to the image using `cv2.putText()`.
9. Convert the image into HSV, Grayscale, and YCrCb color spaces.
10. Modify a selected region of pixels in the image.
11. Resize the image using `cv2.resize()`.
12. Crop a region of interest using array slicing.
13. Flip the image horizontally and vertically using `cv2.flip()`.
14. Display the processed images using Matplotlib.
15. Stop the program.

## Program

### 1. Import Libraries and Read the Image

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("My_Image.png", cv2.IMREAD_COLOR)

img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")
plt.show()

print("Image Shape:", img_rgb.shape)
```

### OUTPUT:
<img width="1702" height="530" alt="image" src="https://github.com/user-attachments/assets/0f4a22cb-6d2d-4401-bcbd-f8e1b91b8d1c" />

### 2. Draw Shapes and Add Text

```python
# Draw a line
line_img = cv2.line(
    img_rgb.copy(), (0, 0), (768, 600), (255, 0, 0), 2
)

# Draw a circle
circle_img = cv2.circle(
    img_rgb.copy(), (250, 350), 200, (255, 0, 0), 10
)

# Draw a rectangle
rectangle_img = cv2.rectangle(
    img_rgb.copy(), (0, 0), (490, 610), (0, 0, 255), 10
)

# Add text
text_img = cv2.putText(
    img_rgb.copy(),
    "OpenCV Drawing",
    (10, 30),
    cv2.FONT_HERSHEY_SIMPLEX,
    1,
    (200, 200, 200),
    10
)

# Display the image with text
plt.imshow(text_img)
plt.title("Image with Text")
plt.axis("off")
plt.show()
```

### OUTPUT:
<img width="1696" height="532" alt="image" src="https://github.com/user-attachments/assets/ace2e571-8e57-4fe6-b026-70c98db46976" />
<img width="1690" height="532" alt="image" src="https://github.com/user-attachments/assets/397879a7-ea3d-4559-bece-f55bc646b9f1" />
<img width="1695" height="530" alt="image" src="https://github.com/user-attachments/assets/e8452af5-38cf-4988-9518-bc28d4601e7f" />
<img width="1701" height="532" alt="image" src="https://github.com/user-attachments/assets/d24a5fb5-f291-4425-b356-7bdcae5dd0bf" />


### 3. Color Space Conversion

```python
# Convert RGB to HSV
image_hsv = cv2.cvtColor(img_rgb, cv2.COLOR_RGB2HSV)

# Convert RGB to Grayscale
image_gray = cv2.cvtColor(img_rgb, cv2.COLOR_RGB2GRAY)

# Convert RGB to YCrCb
image_ycrcb = cv2.cvtColor(img_rgb, cv2.COLOR_RGB2YCrCb)

# Display grayscale image
plt.imshow(image_gray, cmap="gray")
plt.title("Grayscale Image")
plt.axis("off")
plt.show()
```

### OUTPUT:
<img width="1681" height="526" alt="image" src="https://github.com/user-attachments/assets/21b28087-625c-4358-8bd4-f0f34e960d5c" />
<img width="1692" height="572" alt="image" src="https://github.com/user-attachments/assets/093e4379-0f9e-46b7-a459-a04a20375947" />
<img width="1705" height="571" alt="image" src="https://github.com/user-attachments/assets/c6ed979f-4b6a-4477-b728-d5eed04a7dd5" />
<img width="1692" height="573" alt="image" src="https://github.com/user-attachments/assets/33fcf16f-15e0-4686-958d-b15811a80633" />

### 4. Pixel Manipulation

```python
image = cv2.imread("My_Image.png", cv2.IMREAD_COLOR)

# Modify a selected region to white
image[40:400, 40:400] = [255, 255, 255]

image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

plt.imshow(image_rgb)
plt.title("Image with White Block")
plt.axis("off")
plt.show()
```

### OUTPUT:
<img width="1687" height="570" alt="image" src="https://github.com/user-attachments/assets/2aabbe19-2710-4ba1-aa92-98ee5d2ac71b" />
<img width="1691" height="527" alt="image" src="https://github.com/user-attachments/assets/741bddeb-2b8f-489e-8023-8aa8ccfe68c3" />


### 5. Image Resizing

```python
image = cv2.imread("My_Image.png", cv2.IMREAD_COLOR)

resized_image = cv2.resize(image, (384, 300))

resized_image_rgb = cv2.cvtColor(
    resized_image, cv2.COLOR_BGR2RGB
)

plt.imshow(resized_image_rgb)
plt.title("Resized Image")
plt.axis("off")
plt.show()

print("Resized Image Shape:", resized_image_rgb.shape)
```

### OUTPUT:
<img width="1693" height="530" alt="image" src="https://github.com/user-attachments/assets/b273ac7d-661a-4c9f-933c-bb508cd93418" />

### 6. Image Cropping

```python
image = cv2.imread("My_Image.png", cv2.IMREAD_COLOR)

roi = image[40:390, 40:390]

roi_rgb = cv2.cvtColor(roi, cv2.COLOR_BGR2RGB)

plt.imshow(roi_rgb)
plt.title("Cropped Region of Interest")
plt.axis("off")
plt.show()
```

### OUTPUT:
<img width="1707" height="531" alt="image" src="https://github.com/user-attachments/assets/7d6e89a0-faa1-445a-88d1-f0ca59c67aed" />

### 7. Image Flipping

```python
image = cv2.imread("My_Image.png", cv2.IMREAD_COLOR)

# Horizontal flip
flipped_horizontally = cv2.flip(image, 1)

# Vertical flip
flipped_vertically = cv2.flip(image, 0)

# Display horizontally flipped image
plt.imshow(cv2.cvtColor(
    flipped_horizontally, cv2.COLOR_BGR2RGB
))
plt.title("Horizontal Flip")
plt.axis("off")
plt.show()

# Display vertically flipped image
plt.imshow(cv2.cvtColor(
    flipped_vertically, cv2.COLOR_BGR2RGB
))
plt.title("Vertical Flip")
plt.axis("off")
plt.show()
```
### OUTPUT:
<img width="1701" height="571" alt="image" src="https://github.com/user-attachments/assets/080ab9de-951e-4877-872b-f275f8db387b" />
<img width="1662" height="572" alt="image" src="https://github.com/user-attachments/assets/241b83b6-d8dc-4d12-9cd6-15902d27f803" />

## Result

Thus, basic image handling and processing operations were performed successfully using Python, OpenCV, and Matplotlib. The image was loaded, displayed, analyzed, annotated, converted into different color spaces, modified, resized, cropped, and flipped.
