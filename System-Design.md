## Intro
整个系统涉及到2个过程，**batch process**和**query**  

在**batch process**中，要把library里的所有图片提feature，然后存到磁盘中。  
在**query**的时候，要把query的image提feature，然后用distributed KNN跟磁盘中的feature做比较。  

以下定义各个过程API  

## Batch Process  
### 请Guanhao 写2个API

**1.  batchSampleConvolve**
```python
def batchSampleConvolve(directory, alpha):
  """
  directory: directory of the images
  alpha: a constant, usually 200  
  return M: (alpha*N) x 60 matrix. Where N is the number of images
  """
```
   对directory（可能有sub-directory）中的每张图片做卷积，每张图片会得到MxNx60的矩阵，M和N是图片的shape。但此时不可能把每张图片的所有像素都拿去做K-means，那样像素点太多了。所以对每张图片只随机sample alpha个像素点。所以最后会得一个(alpha*n) x 60的二维矩阵，n是图片的数目

**2.  singleConvolve**
```python
def singleConvolve(imgPath):
  """
  imgPath: path of a single image
  return mat: M x N x 60 matrix. Where M and N is the shape of the image
  """
```
   对某一张图片做卷积，每张图片会得到MxNx60的矩阵，直接返回该矩阵即可。  

### Zhen 写2个API
**1.  Kmeans**
```python
def Kmeans(M):
  """
  M: (alpha*N) x 60 matrix output by batchSampleConvolve 
  return centroids: The centroids output by k-means
  """
```
   对batchSampleConvolve输出的矩阵做K-means，然后输出cluster center当成visual words的dictionary，存在磁盘上

**2.  getHistFeature**
```python
def getHistFeature(centroids,imgConvolve):
  """
  centroids: centroids output by kmeans
  imgConvolve: M x N x 60 matrix output by singleConvolve
  return histFeature: the histogram Feature
  """
```
   对每一张图片，输出它的Histogram Feature
  
### Lin 在这个过程中不需要写API  

## Query
### Guanhao 直接复用 **singleConvolve** 即可  
### Zhen 直接复用 **getHistFeature** 即可  
### Lin 需要用Distributed KNN找histogram feature最近的Neighbor 