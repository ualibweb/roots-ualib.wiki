# Install the needed tools

There are a few tools you must install on your computer first to develop and test changes to the WordPress theme.

## Install the Development Stack (**Required**)
_This is an "all in one" dev stack, but you are free to setup any dev stack you're comfortable with._

1. Download and Install the [Bitnami WordPress Stack](https://bitnami.com/stack/wordpress)
  * This is an all-in-one package which runs Apache, PHP, and WordPress through one application.
2. 

Currently, you must work on theme improvements locally on your computer. This is required because the theme on the server is updated automatically when the `roots-ualib` repo is updated (if you edit files directly on the server, they will be erased whenever the repo is updated).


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
2. After typing in your Github credentials, Choose the `ualibweb/roots-ualib` repo
  * If you have contribute access to the `ualib` Github machine account, **Do not** checkout the `ualib/ualib-roots` repo

## Install the repo dependencies
1. In PhpStorm click open the terminal by clicking the `Terminal` button on the bottom left or press 'Alt + F12`.
2. Type in the command to install the repository's Node dependencies ```npm install```
3. Install the Bower dependencies: ```bower install```

The Node dependencies are defined in the `package.json` file.
Bower dependencies are in the `bower.json` file.