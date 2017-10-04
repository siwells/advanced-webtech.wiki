Although most of the required software, including Vim, Python, and Git, is installed on the server already you will need to jump through a couple of hoops to get Flask running. Python uses a tool called virtualenv to manage the various libraries you install so that you can install and use different versions of libraries without them conflicting with each other. virtualenv is already installed so we can use it.

To run Flask on our Ubuntu server we need to install Flask into a virtualenv as follows:

    $ virtualenv python-env
    $ source python-env/bin activate
    $ pip install Flask
    $ deactivate

We should only need to do this project once. What we did was create a virtualenv called 'python-env'. When we do this Python install a complete set of basic Python tools into the new folder. We then ran a script inside our new folder called 'activate' which makes our virtualenv run. We then used the pip tool to install the Flask library. We then shut down the virtualenv using the 'deactivate' script.

Each time we want to run a flask app we need to activate our virtualenv so the libraries installed in it are accessible. So our process is something along the following lines (assuming that 'hello-flask.py' contains a simple flask app):

    $ source python-env/bin activate

Once the virtualenv is running we can continue to develop as normal, e.g. to run our flask app:

    $ python pythonflask.py

Our app will then run and can be accessed at http://localhost:YOUR-ASSIGNED-PORT. You only have to activate the virtualenv at the start of development and can leave it running until you are finished. You can then run the deactivate script, e.g.

    $ deactivate

before logging off. NB. You will need to activate the virtualenv in any terminal that you are using to run a python app. You don't need to activate the virtualenv for editing in vim or using Git.
