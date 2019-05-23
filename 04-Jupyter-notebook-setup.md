Go to the VM instance in GCP

Select VPC Network > External IP adresses

Click on RESERVE STATIC ADDRESSES

Give the name jupyter-ip (for instance), select region-east4, the resulting ip after creating it, it should be as the figure shows (with the green mark).

![image](https://user-images.githubusercontent.com/12820300/45040857-f3362500-b034-11e8-87fd-042771b6b781.png)

Go to "Firewall Rules" on the menu on the left. Click on "Create firewall rule"

Give a name to the rule, let's say "jupyter-fr", Select "All Instances in the network" in "Targets" In "Sourcee IP ranges" enter "0.0.0.0/0", select the "Specified protocols and ports" radio button, mark "tcp" enter "5000".

After this configuration, the rule to be created should look like this: 

![image](https://user-images.githubusercontent.com/12820300/45041705-00541380-b037-11e8-80df-87ef06371447.png)

Afterwards, go to the VM Instance and open a session y clicking on "SSH"

Enter the following:

$sudo apt-get update

$sudo apt-get --assume-yes upgrade

$sudo apt-get --assume-yes install software-properties-common

$sudo apt-get install python-setuptools python-dev build-essential

Then we proceed to install Jupyter, do the following:

$sudo pip install jupyter

$jupyter notebook --generate-config

@sudo nano ~/.jupyter/jupyter_notebook_config.py

We need to add the following lines to the configuration file presented (For instance right after the line that says "# Configuration file for jupyter-notebook.":

c = get_config()

c.NotebookApp.ip = '0.0.0.0'

c.NotebookApp.open_browser = False

c.NotebookApp.port = 5000

Setup the Jupyter password:

$jupyter notebook password

I entered "jlopez".

Now we run the jupyter notebook doing this:

$jupyter-notebook --no-browser --port=5000  Note: this instruction needs to run continuously in order to proceed using jupyter notebook in your browser. Just CTL-X in the VM when is not used anymore.

Enter in the browser (EXAMPLE): 35.227.126.169:5000 (This is the external IP address:5000). Find out your own external IP!

The Jupyter notebook screen will display, after entering the password, it is ready to be used.

I discovered that you wouldn't be able to save any files, unless you perform this in the VM:

$mkdir ~/local
