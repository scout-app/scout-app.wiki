### Step 0: To Clear Up Any Assumptions

ScoutApp...

* is developed using JRuby, Adobe AIR, and a Unix tool-chain
* requires Ruby and Rake to setup the development environment
* uses a self-contained JRuby installation to develop with. (it no longer uses your system ruby)

### Step 1: Clone The Project

    git clone git@github.com:mhs/scout-app.git

### Step 2: Install Dependencies

#### Dependency 0: Ruby and Rake

_Skip this and move onto Dependency 1 if you already have Ruby and Rake installed as this is only needed to start setting up the development environment._

##### RVM

If you do not have RVM then install it, instructions can be found here: http://rvm.beginrescueend.com

##### Ruby

Now that RVM is installed, install the latest stable ruby. Currently we're using 1.9.2:

    rvm install ruby-1.9.2

##### Rake

With ruby installed, install rake:

    gem install rake

### Dependency 1: Setting Up Your Development Environment

From within the directory where you checked out the scout-app repository, you can run the following:

    rake dev:setup

If something cannot be automatically installed this task will print out instructions or information for how to install the missing components.

_Note: once setup_dev is installed everything to run ScoutApp in development will be handled through a vendorized installation of JRuby and Bundler. From here on out you will want to run "bin/rake" to ensure you are running with JRuby. 

### Step 3: Running ScoutApp

You should be able to run ScoutApp now, via a rake task from the project root in a console:

    # run ScoutApp in development (runs with AIR debugger/console)
    bin/rake

Running "bin/rake" is a shortcut to running "bin/rake run:development". There are several rake tasks available to you. Run "bin/rake -T" to see them all.


### Misc Things That May Be Of Use

* "bin/rake dev:clean" will clean your vendorized development environment. You can re-run "bin/rake dev:setup" to re-initialize it.
* "bin/rake dev:redo" will clean and then setup your development environment. This can be useful when you want to start fresh.
* JRuby and Rubygems are vendorized into site/vendor/