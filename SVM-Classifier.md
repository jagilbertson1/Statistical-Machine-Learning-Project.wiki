21/08/16:

The SVM classifier with default gamma option tends to put everything into the most common class, tried with a few values for gamma (1e-4, 1e-5, 1e-6 and 1e-7) and 1e-6 seems to work the best.

This uses a "rbf" kernel instead of polynomial, the MNIST site says they used a 9-degree polynomial but my attempt at it worked pretty terribly. Code adapted from [sklearn SVC tutorial.](http://scikit-learn.org/stable/auto_examples/classification/plot_digits_classification.html).