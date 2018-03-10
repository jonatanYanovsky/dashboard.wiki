Welcome to the dashboard wiki!
 
### Installing things:
1. virtualenv $HOME/myenv
2. source $HOME/myenv/bin/activate
3. cd $HOME
4. pip install radical.pilot
5. git clone https://github.com/radical-cybertools/radical.entk.git
6. cd radical.entk
7. git checkout devel
8. pip install .

### Some warnings / dependencies. Make sure to have the following installed
* python, python3, python-dev, python3-dev
* [other pip installs based on what is imported in the .py files]

### Setting up part 1:
* When running the two commands here, leave password/username/filename blank (just press enter when prompted)
1. ssh-keygen -t rsa
2. cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys

### Setting up part 2. environment:
* go to home dir, or type: cd $HOME
* then type: gedit .bashrc
* enter the following lines at the bottom:
1. source $HOME/myenv/bin/activate
2. export RADICAL_PILOT_DBURL="mongodb://138.201.86.166:27017/ee_exp_4c"
3. export RADICAL_PILOT_PROFILE=True
4. export RADICAL_ENTK_PROFILE=True
5. export RP_ENABLE_OLD_DEFINES=True
6. export FLASK_APP=$HOME/dashboard/server.py

### To start server:
* type in terminal **at the "dashboard" directory**: flask run
* Then wait for this to spit out two lines:
1. Serving Flask app "server"
2. Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
* Then open up the index.html file in firefox through the "files" program. Refresh page as needed
