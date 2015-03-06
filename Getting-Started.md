# Install the needed tools

There are a few tools you must install on your computer first to develop and test changes to the WordPress theme.

## Install the Development Stack (**Required**)

1. Download and Install the [Bitnami WordPress Stack](https://bitnami.com/stack/wordpress)
  * This is an all-in-one package which runs Apache, PHP, and WordPress through one application.
2. On Windows, you may get a "Windows Security" prompt for firewall permissions. Uncheck all boxes by any type of network, then click 'Cancel'.

_Bitnami itself isn't required, but a local dev stack is. Feel free to use WAMP, XAMPP, or any other Apache/PHP/MySQL stack you prefer._

Currently, you _must_ work on theme improvements locally on your computer. This is required because the theme on the server is updated automatically when the `roots-ualib` repo is updated (if you edit files directly on the server, they will be erased whenever the repo is updated).

## Git

1. Go to [Git's website](http://git-scm.com/) and download the installer for your OS.
2. For Windows, when you hit the "Adjusting your PATH environment" installer step, be sure to choose "Use Git from the Windows Command Prompt"

**TODO** List helpful Git links

## Node
1. Go to [Node.js website](https://nodejs.org/) and download the installer.
2. ... install!

## Install PhpStorm
1. Go to the [PhpStorm website](https://www.jetbrains.com/phpstorm/) and download the installer.
2. Apply for their [free education license](https://www.jetbrains.com/phpstorm/buy/)

It may take a few days for your approval, but PhpStorm comes with a 30 day free trial, so you can use it right away.

## Clone the roots-ualib repository
1. Check out from Github
  * For fresh PhpStorm installs: Choose "Check out from Version Control" on the welcome screen, then choose Github.
  * Or, go to VCS -> Check out from Version Control -> Github
2. Choose the `ualibweb/roots-ualib` repo
  * If you have contribute access to the `ualib` Github machine account, **Do not** checkout the `ualib/ualib-roots` repo
3. Set the `Parent Directory` to the WordPress `themes` folder in your Bitnami install.
  * Ex: `C:\Bitnami\wordpress-4.1.1-0\apps\wordpress\htdocs\wp-content\themes`
  * If you're not using Bitnami, just set the `Parent Directory` to where ever you have WP installed
3. Click `Clone`

## Install the repo dependencies

After you have cloned the repository from Github, you'll need to install the theme's Grunt and Bower dependencies.

1. In PhpStorm click open the terminal by clicking the `Terminal` button on the bottom left or press `Alt + F12`.
2. Type in the command to install the repository's Node dependencies ```npm install```
3. Install the Bower dependencies: ```bower install```

The `install` commands for Node and Bower look for specific config files in the folder where the command was run. 
The Node dependencies are defined in the `package.json` file.
Bower dependencies are in the `bower.json` file.