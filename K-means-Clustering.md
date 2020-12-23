## **K-means clustering: Methodology**

K-means clustering in an unsupervised learning algorithms where it
partitions a set of data into k distinct groups. Unlike PCA, which looks
for a low-dimensional representation of the data that explains a good
fraction of the variance, clustering looks for homogeneous subgroups
among observations. As an unsupervised algorithm, K-means does not know
the true number of classifications, and instead tries to find the true
number by trying different values of k and calculating the sum of the
total variations of each cluster. Cluster variations are calculated by
summing the Euclidean distances between cluster centers and each
observation with the cluster. As the k value increases, the total
dispersion decreases until k reaches n, where n is the number of
observations in the data set, and the dispersion equals zero. When k =
n, each observation is classified as its own cluster. The optimal value
for k can be chosen by determining the value of k where the decreases in
total dispersion per unit increase in k becomes marginal. In addition to
this, if classes are already known for a dataset, analyzing the gini
indexes can also be used to aid in the search of an optimal k.

When K-means is run, each observation is randomly assigned to a cluster
(random initialization). Then the algorithm goes through x iterations of
a 2-step process. In the first step the cluster centroids are determined
by finding the point in n-dimensional space where the dispersions of the
clusters are smallest. In the second step, each case is reassigned to
the cluster to which it is closest (based on the Euclidean distance
between the case and cluster center). With enough iterations the cluster
centers and case assignments eventually stabilize. One issue with this
approach is that K-means finds a local optimum rather than a global
optimum. To aid this issue, we can run K-means algorithm multiple times
each with new random initialization and select the best solution where
the within-cluster variation is smallest.

## **Selecting best K**

**Reduction of Variance - Perf(K)**

When K-means was run for several values of K, at each value of k the
reduction of variance, perf(k), was calculated where:

![image](https://user-images.githubusercontent.com/64944102/102968691-f67da500-44b9-11eb-9509-292188d97981.png)

Here, reduction of variance as the name explains, measures the variance
that is reduced as calculated with total within-cluster variation. The
aim would be to reduce the total within cluster sum of squares and
ultimately increase perf(k) whilst keeping low K clusters.

**Gini Index**

In addition to the perf(K), since we know the true classes for our
dataset (a player's position) we can calculate the total gini index,
G(K) for each K value. The gini index value is used for measuring the
heterogeneity within a cluster. For our data, it computes the value by
utilizing the probability distribution of CB, FB, CM, ST cases inside
the cluster. Since our data has four classes the maximum GINI index a
cluster can get is 0.75, indicating that the cluster is very diversely
populated with all the four classes. A high purity of cluster is
attained when the gini index is closest to zero. Purity is a measure of
the extent to which clusters contain a single class. The equation to
calculate the gini index is given below:

![image](https://user-images.githubusercontent.com/64944102/102968789-2036cc00-44ba-11eb-8d7a-61ae740e1eda.png)

To get G(K), we have to sum all the gini index of the K clusters. For
example, if there the K was set to 3, then the G(K) would be the sum of
the gini of each of the 3 clusters. So ultimately, a higher G(K) value
means that the K clustering is impure. In order to plot this value
visually, a straight approach to graph of G(K) vs K was not taken.
Instead, the G(K) was divided by the maximum impurity the K clustering
could get which would be $0.75*K$. By implementing this method, we can
get a percentage of impurity for a clustering based on 0 to 100%.

![image](https://user-images.githubusercontent.com/64944102/102969071-ae12b700-44ba-11eb-84eb-b98c98f50041.png)

Using the two ideas described above, first, the K-means algorithm was
applied to the standardized data set with K = 1 through 500 with
increments of 20 but with the number of random initialization set to 1
to save computational time. This was done just to explore where the K
value has the most drastic changes in terms of perf(K) and Gini, so a
further investigation could be done.

![image](https://user-images.githubusercontent.com/64944102/102968939-5f651d00-44ba-11eb-95e5-cef3ce36f3a7.png)

Analyzing fig. 4a, which shows the Perf(K) vs K-clusters plot, we can
see that at around k=20 there is a sharp turn in the curve and then a
flattening process occurs in the reduction of variation. Using the
well-known elbow rule to help locate our the optimum k-value, a further
more detail look should be done from K = 1 to 50 clusters (figure 5). In
addition, by analyzing fig 4b. which shows the percent impurity
percentage, it can be noticed that even the impurity starts to stabilize
after k = 50 with an impurity of around 50%. One thing to keep in mind
when analyzing the impurity plot is that, since K-means doesn't have a
clue about classes, it has no intention of reducing the gini, but just
to reduce the total within sum of squares.

![image](https://user-images.githubusercontent.com/64944102/102968960-6e4bcf80-44ba-11eb-812b-ed0c7e2812c1.png)

In figure 5 above, the two curves are plotted again but this time with K
ranging from 1 to 50 with increments of 1 to get a further look into the
elbow. Here the random initializations was also set at 100 to achieve
stable and reliable results. Applying the elbow rule, k-best occurs
where k = 16. Choosing the elbow of the curve is a somewhat subjective
task, so the k-best was chosen based on the rate of change of Perf(k)
decreasing after k = 16 as opposed to higher change of rate before k =
16. Notice that the highest performance with k = 50 clusters was around
60% and if the number of clusters k had kept increasing, the performance
would be getting higher as a result of the decreasing total within
cluster sum of squares, as seen in figure 4.

Now looking at the gini curve showing impurity, we can see that is very
inconsistent and sporadic for the increasing K values. It can be also
noticed that the curve flattens much later at around k=40. Here the
decision was made to lose some purity to focus more on the reduction of
variance since K-means doesn't try to reduce the gini in the first
place. However, to find a more neutral ground the close neighbors of
K=16 was analyzed for impurity. More specifically, k = 14, 15, 16, 17,
18 were analyzed for their impurity. Table 2 below shows the values
attained.

  |**K**        |  **14** |  **15** |  **16**|   **17**|   **18**|
  |-------------- |--------| -------- |--------| --------| --------|
  |**Perf(K)**  | 0.503  |  0.512  |  0.519  |  0.526  |  0.532|
  |**Gini(K)%** |  0.766  |  0.751  |  0.754  |  0.738  |  0.739|

**Table 2.** Perf(K) and Gini values for K = 14,15,16,17,18

In table 2, k = 17 has lowest relative percent impurity, and so to
finalize, the best K, K\* was chosen to be 17. During this process of
finding the best K, the total gini index, G(K) was not really looked at
individually, due to it providing us minimal information for this
selection. However, a further exploration of G(k) is will be done later
as an effort to better understand.

**Analysis of K-means Clustering with best K = 17**

After selecting the optimal K as 17, the K-means algorithm was ran on
the standardized data with parameters K=17 and 100 random
initializations. The 17 corresponding centroids can be calculated by
taking the average of all vectors over all cases belonging to the
specific cluster. Each centroid has 23 coordinates, equal to the number
of features. However, to visually plot these centroids, PCA had to be
used for dimensionality reduction. The first three eigenvectors form the
23x23 correlation matrix were used to obtain the orthogonal projection
of the centroids in 3D space (3 PCs). Plotting these values allows us to
visually see the distances between the cluster centroids as shown in
figure 6.

![image](https://user-images.githubusercontent.com/64944102/102969163-d8fd0b00-44ba-11eb-80ea-d6baa8a93a29.png)

The size, dispersion, gini, and frequency of each class for the 17
clusters have been shown below in table 3. Cluster 3 has been
highlighted as it is the cluster with the lowest gini index of 0.20.
With 635 cases, it is comprised primarily of ST with 89% frequency then
followed by CM and FB, each with 5% frequency and lastly, CB with 1%
frequency. Although cluster 3 had the lowest gini, cluster 4 has the
lowest dispersion with 5909.39. It can also be noted that since 0.75 is
the maximum impurity a cluster can attain, cluster 11 is the more impure
among the 17 clusters. In addition, only the classes, CB and ST have
clusters where their frequency is more than 60%.

![image](https://user-images.githubusercontent.com/64944102/102969303-1366a800-44bb-11eb-9f12-a613738d692b.png)

The 3D projection of cluster each of the on eigenvectors V1, V2, V3
defined previously is shown in the next page (figure 8). Due to the
large amount of clusters, there are four plots shown where the plot is
rotated along the V1 and V2 axis for a better view at all the clusters.
It can be seen that the clusters with the largest dispersion, cluster 17
(darkgreen) and cluster 2 (lightgoldenrod) can be seen quite vividly due
to its large size in area. Below, cluster 3 is shown which has the
lowest gini, and the abundance of ST can be noted.

![image](https://user-images.githubusercontent.com/64944102/102969365-31340d00-44bb-11eb-8161-dafa985fcf42.png)

![image](https://user-images.githubusercontent.com/64944102/102969434-545ebc80-44bb-11eb-88f2-796cae1c2411.png)