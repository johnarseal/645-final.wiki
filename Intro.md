
### 这个数据包含已经分成8类的1500张图片

### 整个算法用的是**Bag of Words (BOW)**的思想，基本的算法流程如下

1. 用20个filters（具体什么样的filters write-up里有讲）对每张image做convolution，由于每张image有RGB 3个通道（如果是grayscale的也先扩展成RGB），因此每张image的每个像素点（pixel）我们会得到一个60维向量
 
2. 对60维向量的像素做K-means聚类得到 visual words。做这一步可以把所有像素用大的类来表示。得到类似于下面的图片  
[[https://github.com/johnarseal/645-final/blob/master/examples/Q1_3_wm0.png|alt=octocat]]  

3. 把这张visual words的图片用histogram的向量来表示成features

4. 对histogram的features做KNN，来做我们的retrieval。注意这里用的similarity score是 **histogram intersection similarity**，原理如下图
[[http://blog.datadive.net/wp-content/uploads/2016/02/intersect.png]]  
在write-up的第8页 **2.3 Comparing images** 也有讲到：The histogram intersection similarity between two histograms is the sum of the minimum value of each corresponding bins. This is a similarity score: the largest value indicates the \nearest" instance.
