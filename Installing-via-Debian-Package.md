## Getting the packages
WAND maintains an (unofficial) Debian & Ubuntu apt repository on Bintray where we make packaged versions of our software available to the public.

To enable the libprotoident repository for Debian or Ubuntu, run the following commands:

    sudo apt-get install apt-transport-https curl lsb-release
    echo "deb https://dl.bintray.com/wand/general $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    echo "deb https://dl.bintray.com/wand/libtrace $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    echo "deb https://dl.bintray.com/wand/libflowmanager $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    echo "deb https://dl.bintray.com/wand/libprotoident $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    curl --silent "https://bintray.com/user/downloadSubjectPublicKey?username=wand" | sudo apt-key add -
    sudo apt-get update

Now you should be able to install the libprotoident packages using:

    sudo apt-get install libprotoident libprotoident-dev libprotoident-tools
