Whenever there are changes made to the code that you'd like to make available online, if you don't have an available hosting solution, there are free solutions available

## Cloud9
[Cloud9](https://c9.io) provides a temporary free hosting solution, and more features if you pay. Starting a workspace with their pre-built httpd, php, and mysql environment is a great way to get started.

However, at the moment they are still using Ubuntu Trusty (14.04) which comes with php 5.5.9. Laravel needs at least 5.6 as of this moment. There are a few alternative repos from which to get newer PHP. For version 7.1, you could run the following commands:

    sudo apt-get -y update
    sudo add-apt-repository ppa:ondrej/php
    sudo apt-get -y update
    sudo apt-get install -y php7.1 libapache2-mod-php7.1 php7.1-common php7.1-mysql php7.1-curl php7.1-mbstring php7.1-xml php7.1-zip

Also note that the database root user that it provides by default does not have a password.

In the Web IDE, if you go to the *Window* menu and click *Share...* you will see options for sharing access to the environment with others. If you created a Public workspace, many of the checkboxes for *Public* should already be selected.