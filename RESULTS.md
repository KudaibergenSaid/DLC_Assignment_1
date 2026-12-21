Conclusion:
After comparing three models, we found that Gradient
Boosting performed best with a PR-AUC of 0.999791.
The MLP achieved similar results but required more
training time.
The model detected most attacks successfully. However,
Bot attacks were harder to detect, with only 52.38% recall.
We also found that 13.87% of test samples in the naive
pipeline matched training samples. This shows why removing
duplicates before splitting the dataset is important.
