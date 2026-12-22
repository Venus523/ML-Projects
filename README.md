# Medical ML starter projects

Three projects for learning machine learning on public health data. For learning only, not for diagnosis.

| Notebook | Task | Level | Data |
|---|---|---|---|
| [01_breast_cancer](01_breast_cancer.ipynb) | Malignant vs. benign | Beginner | Breast Cancer Wisconsin (Diagnostic), UCI #17, built into scikit-learn |
| [02_heart_disease](02_heart_disease.ipynb) | Disease vs. no disease | Beginner | Heart Disease, UCI #45 |
| [03_pneumonia_xray](03_pneumonia_xray.ipynb) | Pneumonia from X-rays | Intermediate | [Chest X-Ray Images](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia), Kermany et al., Cell 2018 |

Datasets are listed as CC BY 4.0 and are not stored in this repo.

## Run

Open a notebook in Google Colab, or locally:

    pip install -r requirements.txt
    jupyter notebook

## Breast cancer results (80/20 split, random_state=42)

| Model | Accuracy | Malignant recall | Missed cancers |
|---|---|---|---|
| Logistic regression | 0.956 | 0.91 | 4 of 43 |
| Random forest | 0.965 | 0.93 | 3 of 43 |

The random forest did slightly better here, but the difference is one test sample. That is too small to say which model is more trustworthy without cross-validation.

## Limitations

- These are small or narrow datasets, and none of the models is clinically validated.
- The X-ray validation split is by image, not by patient, so validation scores may be optimistic. Judge the model on the test folder.

## Credit

Project ideas and starter code adapted from slides by @vikszzzzzz.
