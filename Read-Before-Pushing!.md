# **Before pushing to your GitHub repo, and especially before doing a pull request merge, there are a few things to keep in mind.**

 ### Ensure you have your env.py in .gitignore so it's not pushed to the repo.
Your env.py file should be unique to you and contains sensitive information.
### Ensure you have your SECRET_KEY and any other sensitive data stored in your env.py rather than settings.py. 
Since settings.py gets pushed to the repo, this sensitive information will be exposed to anyone viewing your repo. If you accidentally push something sensitive, you will most likely get an email from GitHub alerting you to this.
### Install all correct dependencies.
This can be done by using `pip3 install -r requirements.txt`. If you add any dependencies, make sure to use `pip freeze > requirements.txt`. This will update the requirements.txt file so that anyone who forks _your_ version of the repo will be able to install all dependencies required.