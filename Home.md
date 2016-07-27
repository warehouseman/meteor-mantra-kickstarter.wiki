These are the steps I take to set up Meteor Mantra Kickstarter in a virtual machine running Xubuntu Xenial.

1.  Pull in my GitHub SSH credentials from sister VM.

    ```
    scp -r 192.168.122.xxx:/home/you/.ssh .
    ```

1.  Ensure dependencies are clean and up-to-date : 

    ```
    sudo apt-get -y update && sudo apt-get -y upgrade && sudo apt-get -y dist-upgrade && sudo apt-get -y clean && sudo apt-get -y autoremove;
    #
    sudo apt-get install -y git curl
    #
    curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
    sudo apt-get install -y nodejs
    ```

1.  Install and Configure git : 

    ```
    git config --global user.name "You Yourself"
    git config --global user.email "yourself.yourorg@gmail.com"
    git config --global credential.helper cache
    git config --global credential.helper 'cache --timeout=36000'
    git config --global push.default simple
    ```

1. Make a parent directory and step into it : 

    ```
    mkdir -p ~/projects
    cd ~/projects
    ```

1. Clone our repository and step into it :

    ```
    git clone git@github.com:warehouseman/meteor-mantra-kickstarter.git
    cd meteor-mantra-kickstarter    
    ```

1. Switch over to our branch : 

    ```
    git checkout v0.2.1
    ```

1.  : 

    ```
    
    ```

1.  : 

    ```
    
    ```

1.  : 

    ```
    
    ```

1.  : 

    ```
    
    ```

