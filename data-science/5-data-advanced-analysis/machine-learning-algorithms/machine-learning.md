# Machine Learning

**Introduction**

- Machine learning is about transforming features into labels
- Typical question : Given a scatter plot, what would be the color of a new point? Machine learning also define a decision surface, generalize to new never seen data points
- Bias-Variance dilemma:
  - A high bias machine learning algorithm ignores the data
  - A high variance machine learning algorithm can only reproduce data seen before


## Machine Learning algorithms

### 1. Supervized Learning (with labels, classification)
Examples for supervised classification : recognize someone based on tagged photos (Facebook) or make suggestions based on previous purchases (amazon) (Based on known features, samples).

  * **Non-ordered or discret output**:
      - [Naive Bayes](naive-bayes)
      - [Support Vector Machine (SVM)](support-vector-machine)
      - [Decision Tree](decision-tree)
      - [K Nearest Neighbors](k-nearest-neighbours)

  * **Ordered or continous output**:
      - [Regression](regression)

### 2. Unsupervized Learning (without labels)

- [K Means Clustering](k-means-clustering)
- [Principal Component Analysis](pca)
- [Outlier Rejection](outlier-detection)


[[machine-learning.png | PLAIN TEXT]]

#### References:
- https://classroom.udacity.com/courses/ud120/
