## SVM Code Example

```
x = [[50, 80, 230], [120, 150, 52]]
y = [1, 0]
clf = svm.SVC(gamma='scale')
clf.fit(x, y)
print(clf.predict([[60, 120, 80]]))
----------------------------------------
>>> [0]
```

### Explanation

In this context, the code is being given pixel data and made to determine whether it's part of class 0 or class 1.
Going line by line, x is all pixel data with predefined classes.
y is the class definitions.
Specifically, it means pixel [50, 80, 230] is part of class 1 and [120, 150, 52] is part of class 0.
The next line defines the grouping method which is a little more clear in [reference 1](https://scikit-learn.org/stable/modules/svm.html).
The fit function will being to train using your data.
It will run for a certain period of time before being completed.
You can't run it for a certain period of time and check on it's progress, unfortunately.
Once trained, you can make predictions with new data in the same structure.

### References

1. General Support Vector Machine [Documentation](https://scikit-learn.org/stable/modules/svm.html).
2. Model Preservation [Documentation](https://scikit-learn.org/stable/modules/model_persistence.html).