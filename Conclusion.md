**Conclusion:**

Visualizing and classifying soccer players position based on their
physical and technical attributes lead using machine learning algorithms
lead to very interesting results. Using PCA and K-means, the
visualizations of the cases in a reduced dimension was possible.
Although, 3 PCA eigenvectors only contributed to 56% of the total
variance, the patterns and separability observed from those was helpful
in making future decisions. Using K-means the best K value attained was
17, which made visualization a little tough to the naked eye but, none
the less it helped improve the global accuracy of the RF classifier built with
both the K-means and RF. In addition, analyzing the confusion matrices allowed us to
find out that CB and ST have strong discrepancies compared to the other
two classes, FB and CM. The general higher misclassification of CM and
FB is also understandable, as these positions are much more versatile.

Over all, the accuracies based on the Random Forest models seem to be
around 81%. The combination of k-means clustering and RF classifier
performed a little better with 83% accuracy. Finally, the accuracy of a
linear SVM on two classes seem to be the highest with around 90%.
However, it was important to note that on a typical personal use laptop,
SVM's model took the longest computational time to identify two classes
at an average of 4 minutes 37 seconds. The computational time for
K-means clustering for K-values 1-50, with nstart =100 and iter.max =
100 took an average of 16 minutes 18 seconds. K-means with best k = 17
took an average of 17 minutes and 54 seconds to run. The RF with ntree
from 10 to 400 took around 1 minute and 12 seconds to run while the
attempted improvement RF with 600 ntree took an average of 1 minute and
34 seconds to run. Finally, the best RF with ntree =400 took an average
of 34 seconds to run. In conclusion, in terms of computational times,
the RF algorithm is clearly the most efficient and produces high
accuracy. Although, RF does get a lot of praise for its performance, it
should be noteworthy to mention that it can come at a cost of
interpretability. The most computationally expensive algorithm used in
this paper would have to be the linear SVM, but with the benefit of the
highest accuracy.

Ultimately, comparing positions across a soccer field with machine
learning seemed to have great results, not only with accuracy but also
with feature importance using RF and the KS test. Previously, the focus
of this project was on defensive soccer positions, but that did not do
as good as this because of the similarity between defensive players
themselves. In this paper, a new approach to classify soccer positions
across the whole field gave much higher performances that could
potentially be used by coaches and players themselves. Players can use
this knowledge to gain more insight on how to become better while
coaches can use this information to scout players with important
attributes for their teams.