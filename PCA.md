**Principal Component Analysis (PCA): Methodology**

PCA is used primarily for data compression by reducing the original
dimension of the dataset. This transforms the original features onto a
new feature subspace with a lower dimension and aims to contain most of
the variation of the original data. The selected new features are used
for data visualization or data pre-processing before any supervised
techniques are applied.

PCA can be implemented by using eigenvalues and eigenvectors. Both,
eigenvalues and eigenvectors, exist in pairs, meaning each eigenvector
has a corresponding eigenvalue. In a p x p symmetric matrix A with
scalar λ and nonzero vector V such that 𝐴∗𝑉=𝜆 ∗𝑉 , where λ is an
eigenvalue and V is an eigenvector associated with an eigenvalue. An
eigenvector is a vector whose direction remains unchanged when a linear
transformation is applied to it. An eigenvalue tells us how much
variance there is in the data in the direction of the eigenvector.

In order to obtain the eigenvalues and eigen vectors, the 23x23
correlation matrix of the standardized features was obtained. Then,
using the eigen() function in computational software R, the eigenvalues
and eigenvectors were easily extracted. Finally, computing the principal
components was through transpose of the eigenvectors matrix W and the
original standardized features as shown below.

𝒀(𝒏) = 𝑾𝑻∗ 𝑿(𝒏)

The number of features obtained through the matrix multiplication
remained 23, same as the number of eigenvalues and eigenvectors. These
new features are also called principal components. In the next section,
a method to reduce the number of features is explained. Also, since PCA
allows the visualization of high dimensional data, later on this report,
scatter plots of the data separated in classes is plotted for the first
three principal components.

**Principal Component Analysis on standardized features**

The figure below (Figure 1) shows the plot of the eigenvalues, Lr, vs r
as a decreasing function where r corresponds to principal component
number of the respective eigenvalue. By analyzing figure 4, it is clear
that the first values of r have the highest eigenvalues. The eigenvalues
can also tell us about the distances of the projected data points on a
one-dimensional line from the origin. The higher the sum of those
distances, the greater the eigenvalue and the first principal components
associated with those highest eigenvalues account for most of the
variance in the data. It can also be observed that the values drop very
quickly and starts to slow (around r = 3). Then, at around r=10, the
eigenvalues are almost zero and that tell us that the features relating
to those eigenvalues are related by a linear relation. The extremely low
eigenvalues, also suggests that the data projected onto a
one-dimensional line through the origin have a low sum of distances of
the projected data points on a one-dimensional line to the origin.



**Figure** **1.** Eigenvalues vs Number of Principal Components

Figure 2 shows a plot of the Percentage of Variance Explained (PVE)
against the r eigenvectors. The 23 PVE values were computed by dividing
the cumulative sum of the eigenvectors by the total sum of the
eigenvectors, 23 (equal to the number of features). This plot is useful
to see how many eigenvectors can explain most of the data. Here the PVE
is an increasing function with respect to r. By looking at the curve, we
can see that the first eigenvector explains around 28 percent of the
variance and the full 23 eigenvectors explains 100 percent of the
variance in our data. To get the general optimal value of eigenvectors
and principal components, 16 eigenvectors can be chosen, at r =16 the
PVE is 95 percent. This indicates that from our original 23 features, a
projected subspace of a reduced 16 new features accounts for 95 percent
of the variability in our data. With an unavoidable loss of data with
PCA, only five percent of the variability in our data is unexplained
with r as 16. The 16 new features could potentially be used for further
machine learning applications as it keeps the strong patterns in our
dataset and simplify the required structure to represent the original
data. In our case, since the original number of features isn't too large
to be computationally demanding, the original 23 standardized features
will be used. However, the first three principal components will be used
for visualization purposes.

­­![](media/image2.png){width="5.34in" height="2.9in"}

**Figure** **2.** Percentage of Variance Explained vs Principal
Component Analysis Eigenvectors

Table 1 below shows the first three eigenvalues, the percentage of the
total variance each eigenvalue contributes, and also the cumulative
total variance by the three eigenvalues. As it can be seen, the first
three eigenvalues explains 56% of the original full dataset. Hence, the
corresponding three eigenvectors associated with the principal
components can be used to project the data to visually plot data points
in 3D space. The 3D projection on the first three PCA eigenvectors will
account for more than half (56%) of the variability ­­of the original
data represented on 23 features. A 2D plot can also be plotted that
account for 47.7% of the variability using the first 2 eigenvectors but,
a 3D plot gives us an extra 8.4% of explained variance.

                            **r = 1**   **r = 2**   **r = 3**
  ------------------------- ----------- ----------- -----------
  **Eigenvalues**           6.5         4.5         1.9
  **% of total variance**   28.1%       19.6%       8.4%
  **PVE**                   28.1%       47.7%       56.0%

**Table 1.** First 3 numerical eigenvalues along with its % of total
variance and PVE.

**3D Visualization for each pair of classes**

So with the first three established PCA eigenvectors (V1, V2, V3), our
data can be projected into 3 dimensional space. On the next page, six 3D
plots are shown where each plot contains a pair of class. Pairs of
classes was chosen to illustrate visually as it can be less congregated
to look at with the eyes. It is important to note that although the
representation of the data in these plots serve as good visual tools to
notice separability between classes, they are still far from perfect
visualizations as it only contains 56% of the total variability.

**3D Projections of classes using first 3 PC**

![](media/image3.png){width="6.5in" height="1.7479166666666666in"}

![](media/image4.png){width="6.5in" height="1.7479166666666666in"}

![](media/image5.png){width="6.5in" height="1.7479166666666666in"}

**Figure 3a (top left),3b (top right),3c (middle left),3d (middle
right),3e (bottom left),3f (bottom right).** Each figure shows a pair of
class color coded. Red for Center Backs (CB), Purple for Full Backs
(FB), Cyan for Center Midfielders (CM) and Orange for (Strikers).

By analyzing the figures above, it is difficult to conclude on classes
that are definitely outstanding and separable from other classes. It can
be suggested that Center Backs (CB) shown in red is the class that has
the relative potential for the most separability compared to the others.
Fig. 3a shows CB against Full Backs (FB; purple), fig. 3b shows CB
against Center Midfielders (CM; cyan), and fig. 3c shows CB against
Strikers (ST; orange). In all three figures, a distinct boundary can be
noticed that separates the two classes, albeit there are definitely
areas of overlap. But this can still give us an idea at a lower level
considering that, even at 56% of variance being visualized, small
separations between these classes can be observed. Similar observation
can also be made for FB and CM as can be seen in figure 3d. In terms of
classes that are not separable, it cannot be said with great confidence
by looking at these plots because perhaps in a higher dimension, some
classes are separated more clearly. For example, by analyzing just on
the basis of these plots on the first 3 eigenvectors, Strikers (ST) seem
to be the class that have the most overlap as it can be seen with them
against FB and CM (Fig. 3e & 3f respectively)