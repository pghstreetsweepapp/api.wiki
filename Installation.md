### Getting Started with the Flask API


## Step 1: Create a Conda environment
### Virtual Conda Environment

Create Virtual Environment (conda--as opposed to Virtualenv)
I chose to use python 3.6 since it is the most stable version of python. There are mini releases above this, but this is the best tested and supported.
```
conda create -n sweep_env python=3.6
```
Install Flask in virtual environment
```
conda install -n sweep_env flask
```
Activate the virtual environment. If you ever deactivate the environment, this is also the command you will use to reactive it.
```
source activate flask_venv
```
You could also run 
```
conda activate sweep_env
```
To deactivate run
```
conda deactivate
```

## Step 2: Clone the git repo
In your virtual environment run the following command:
```
git clone https://github.com/pghstreetsweepapp/api.git
```
cd into the api directory

## Step 3: Install required packages
Run the following command:
```
pip install -r requirements.txt
```

## Step 4: Configure Account Credentials
Place the serviceAccountCredentials.json in the credentials directory. This will be emailed to you. This contains all of the log in/connection credentials for our firebase. Don't share these publicly. The credentials directory is already in the .gitignore

## Step 5: Run the Flask app
From the api directory, run the following command:
```
python app.py
```

## Step 6: View application on local host
In your browser, go to localhost:5000