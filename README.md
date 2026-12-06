# IBM Article Recommendation System

[Notebook](Recommendations_with_IBM.ipynb) · [Executed HTML report](Recommendations_with_IBM.html)

This Udacity project covers data exploration, popularity ranking, user-user
collaborative filtering with a popularity fallback, title-based TF-IDF/LSA/KMeans
recommendations, and SVD.



## Running

Open the notebook in Jupyter or VS Code, select a Python kernel, and run all cells
from top to bottom with this folder as the working directory. Required packages
are pandas, NumPy, matplotlib, scikit-learn, Jupyter, and nbconvert. Validation was
performed with Python 3.13.3.

The final cell exports an HTML report. For a fresh-kernel command-line run:

```powershell
py -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 Recommendations_with_IBM.ipynb
py -m jupyter nbconvert --to html Recommendations_with_IBM.ipynb
```

All supplied [Udacity tests](project_tests.py) and the notebook's regression
checks passed.

## Results and limitations

The elbow curves selected **51 title clusters** and **150 SVD factors for
reconstruction**. For recommendations, the separate per-user validation split
selected **10 SVD factors**. The prescribed 200-factor example remains for
the Udacity test.

| Method | Test Recall@10 |
| --- | ---: |
| SVD (10 factors) | 0.134 |
| Popularity baseline | 0.102 |
| SVD (200 factors) | 0.070 |
| Title-only TF-IDF cosine | 0.062 |

These results cover 2,837 users on the same candidate set of articles with
training interactions. The split is reproducible but not temporal and does not
establish online improvement. Full article text is unavailable; the report
lists title-based results for the full catalog separately.

The `sol_5_test` uses a separate cosine ranking by distinct reads; the core
collaborative recommender retains dot-product similarity and ranks ties by
total interactions, including repeated reads.
