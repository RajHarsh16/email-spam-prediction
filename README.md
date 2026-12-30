# Email Spam Prediction

A Python message classifier using a count vectorizer and a multinomial naive Bayes model. The command-line script reports test accuracy and classifies a message. The desktop version provides a Tkinter interface.

## Run locally

Place the training CSV at `spam.csv` in this folder. It must contain `v1` labels (`ham` or `spam`) and `v2` message text. The dataset is not included here. Use a dataset you have permission to use.

```bash
python3 -m pip install -r requirements.txt
python3 spam.py
# Optional desktop interface
python3 spam_app.py
```

## Attribution

The supplied scripts came from [shalik06/email-spam-prediction](https://github.com/shalik06/email-spam-prediction), whose initial commit credits Md Shalik. Confirm permission and any additional contributors before publishing.
