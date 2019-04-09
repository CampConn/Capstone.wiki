### Current Requirements

* Three implementations tested against strawman [2.2].
* Best implementation becomes the final product [2.2].
* Project will only identify the arm itself [2.2].
* Client (sponsor) gathers images [3.1].
* Images used for both training and testing [3.1].
* Strawman is K-means clustering over all images [3.1].
* Images will be grouped based on arm pose (nearest neighbor) [3.1].
* Each group has a unique version of each method [3.1].
	(E.g. each group has it's own SVM neural network.)
* The three methods are k-means clustering, support vector machines, and [custom] neural network [3.1].
* [The best method] should have at least 80% accuracy [3.2].
* Ideally, it will have 90% accuracy [3.2].
* False negatives are worse than false positives [4].

### Proposed Changes

* The pictures of the arm will monoscopic (instead of stereoscopic pairs).
* Nearest neighbor groupings are based on timestamp (edit: and the arm's apparent position).
* ~~Rather than having a unique sub-implementation for each nearest neighbor group, each nearest neighbor group has an index that can be used as an extra dimension for a data point.
For example, image A of group 4 would define a data point as (234, 135, 98, 4) [red, green, blue, nearest neighbor group index].~~ (It might be faster for training to simply have data points have three components).
* There will be a provided rough pose which can be transformed into a rectangle (subspace within the image). Every pixel within the rectangle needs to be predicted. Every pixel outside of the rectangle will be assumed true negative.
* False positives are worse than false negatives. (Is this accurate?)
* The best method should have at least 90% accuracy across the whole image. Verification of this will require 10% of pixels (randomly distributed across the image) to be left out of a training set and used for testing.
* Accuracy is defined as number of true positives plus true negatives divided by total pixels. ```float accuracy = ((truePositives + trueNegatives) / totalPixels);```.
* The platform any implementation is designed for doesn't matter.
* Clarification: While there are 21 nearest neighbor groups based on time stamp, implementations can combine groups. For example, SVM could combine the 21 nearest neighbor groups into 7 nearest neighbor groups and have 7 sub-implementations (unique SVMs) for each group. (edit: is this even necessary to clarify? I don't think the original requirements don't specify the number of nearest-neighbor groups. We could just do and not specify the change in the requirements)