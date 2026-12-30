# Email Spam Prediction

A Python message classifier using a count vectorizer and a multinomial naive Bayes model. The command-line script reports test accuracy and classifies a message. The desktop version provides a Tkinter interface.

## Run locally

The included `spam.csv` contains labeled SMS messages. The scripts use the `v1` label and `v2` text columns.

```bash
python3 -m pip install -r requirements.txt
python3 spam.py
# Optional desktop interface
python3 spam_app.py
```

Run these commands from the repository root. Tkinter is required for the desktop interface.

## Dataset

The included CSV is adapted from the [SMS Spam Collection](https://doi.org/10.24432/C5CC84) by Tiago Almeida and José María Gómez Hidalgo, distributed by the UCI Machine Learning Repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original tab-separated data was converted to CSV and URLs, email addresses and long number sequences were replaced with placeholders. This is an SMS dataset used for message classification.

## Attribution

The supplied scripts came from [shalik06/email-spam-prediction](https://github.com/shalik06/email-spam-prediction), whose initial commit credits Md Shalik. Confirm permission and any additional contributors before publishing.
