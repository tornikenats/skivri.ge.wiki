###Requirments
* Python 3.6

###Clone repo
Go to your workspace and `git clone https://github.com/TornikeNatsvlishvili/skivri.ge.git`

###Install Python
Download and install [Python3.6](https://www.python.org/downloads/release/python-360/)

###Install Dependencies
```
cd application
pip install -r requirements.txt
```

###Run front-end
```
python run.py --nodb --noanalytics
```

### Cached Articles
To make frontend development easier, --nodb flag is supplied. 

When this flag is used, articles are loaded from .json files instead of a database connection. There are two json files in the application folder: geo_articles.json and eng_articles.json