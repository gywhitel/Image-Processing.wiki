# Image Processing Project

标签（空格分隔）： python ComputerVision 

---

## Wrong window size showing images
```python
c = cv2.imread('ketil.jpg')
height, width = c.shape[:2]
cv2.namedWindow('jpg', cv2.WINDOW_NORMAL)
cv2.resizeWindow('jpg', width, height)
cv2.imshow('jpg', c)
r = cv2.waitKey(0)
```

## matplot.imshow show pictures in wrong color

OpenCV uses BGR as its default colour order for images, matplotlib uses RGB. When you display an image loaded with OpenCv in matplotlib the channels will be back to front.

The easiest way of fixing this is to use OpenCV to explicitly convert it back to RGB, much like you do when creating the greyscale image.

`RGB_img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)`

And then use that in your plot.

## PROBLEMS: cannot find current directory after moving files
edit configuration, reset script path to current project


## [openCV 2D framework][1]
## numpy.array
```python
>>> c.shape
(2,)
>>> c = np.array([[1,2]])
>>> c.shape
(1, 2)
```

## rotating image
![rotated image](https://raw.githubusercontent.com/gywhitel/Image-Processing/master/Photos/image.png)

Images would be cropped after rotation (losing pixels) and the centroid would translate.

- resize(expand) the canvas
- translation compensation
```
def rotation(img, degree):
	'''

	:param img: source image
	:param degree:rotation degree
	:return: the rotated image; a 2x2 rotation matrix; new Centre after rotation

	'''
	height, width = img.shape[:2]
	oriCentre = numpy.array([width/2, height/2]).reshape(2,1)
	##size = [height, width]
	roM = cv2.getRotationMatrix2D((width / 2, height / 2), degree, 1)
	sin = abs(roM[1][0])
	cos = abs(roM[0][0])
	newHeight = int(width * sin + height * cos)
	newWidth = int(width * cos + height * sin)
	newSize = (newWidth, newHeight)
	newCentre = numpy.array([newWidth / 2, newHeight / 2]).reshape(2, 1)
	# translation compensate instead of equal
	roM[0][2] = roM[0][2] + (newWidth - width) / 2
	roM[1][2] = roM[1][2] + (newHeight - height) / 2
	roImg = cv2.warpAffine(img, roM, dsize=newSize)
	rotM = numpy.array([[roM[0][0], roM[0][1]], [roM[1][0], roM[1][1]]])

	return roImg, rotM, oriCentre, newCentre
```

## insufficient memory
use a smaller size image and it works.
Seems something wrong with the allocate cpp file, but cannot find the directory.


  [1]: https://docs.opencv.org/3.4.1/da/d9b/group__features2d.html
  [2]: Image-Processing/Photos/image.png