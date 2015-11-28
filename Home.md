# Welcome to the gae-init wiki!

**gae-init** is the easiest way to kick start new web applications on Google App Engine, with everything that you need to start working on your next big thing right away!

If you have some experience already building web applications, you are aware of the fact that there are some common tasks you have to do before you get started. You have to set up a project with a file structure, grab the latest libraries, copy useful code snippets from old projects, or rewrite them, setup a sign in mechanism and other repeated boring stuff.

This project solves exactly that problem. It comes with the most common stuff that you need in order to create a modern web application. No more wasted time on dealing with tools and configurations. You can start working on your next big thing, right away!

## How to setup the development tools

**1. Install Node.JS** ( _latest version_ )

_Checking node version:_
```ssh
$ node --version
v5.1.0
```

_Checking npm version:_
```ssh
$ npm --version
3.3.12
```

**2. Install Gulp globally** ( _admin / root / sudo permissions might be required depending on your OS_ )

```ssh
$ npm install -global gulp
```

_Checking Gulp version:_
```ssh
$ gulp --version
[08:50:15] CLI version 3.9.0
```

**3. Install Coffee Script globally** ( _admin / root / sudo permissions might be required depending on your OS_ )

```ssh
$ npm install -global coffee-script
```

_Checking Coffeee Script version:_
```ssh
$ coffee --version
CoffeeScript version 1.10.0
```

**4. Install Bower globally** ( _admin / root / sudo permissions might be required depending on your OS_ )

```ssh
$ npm install -global bower
```

_Checking Bower version:_
```ssh
$ bower --version
1.6.8
```

**5. Install Grunt globally** ( _admin / root / sudo permissions might be required depending on your OS_ )

```ssh
$ npm install -global grunt-cli
```

_Checking Bower version:_
```ssh
$ grunt --version
grunt-cli v0.1.13
```

Once you finish installing all those tools you also need to install the Google App Engine SDK.

```
https://cloud.google.com/appengine/downloads?hl=en
```

##Now you are ready to clone GAE Init to start working.

**1. Clone the GAE Init repository**

```
$ git clone https://github.com/gae-init/gae-init.git myapp
```
_note: I used "myapp" as the name of the folder where the content of the repo is cloned, but you can use any name._

**2. Edit run.py**

Add the Google App Engine path

**3. Go into the folder that was created from cloning the repo.**

* Install Gulp locally
```ssh
$ npm install --save-dev gulp
```

* Install local gulp requirements
```ssh
$ npm install
```

**4. Run Gulp**

```ssh
$ gulp
```

**5. Happy coding !-)**

Visit http://127.0.0.1:8080 to see the app up and running.