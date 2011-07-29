### Step 0: To Clear Up Any Assumptions

ScoutApp...

* is developed using JRuby, Adobe AIR, and a Unix tool-chain
* requires Ruby and Rake to setup the development environment
* uses a self-contained JRuby installation to develop with. (it no longer uses your system ruby)

### Step 1: Clone The Project

    git clone git@github.com:mhs/scout-app.git

### Step 2: Install Dependencies

#### Dependency 0: Ruby and Rake

_Skip this and move onto Dependency 1 if you already have Ruby and Rake installed._

##### RVM

If you do not have RVM then install it, instructions can be found here: http://rvm.beginrescueend.com

##### Ruby

Now that RVM is installed, install the latest stable ruby. Currently we're using 1.9.2:

    rvm install ruby-1.9.2

##### Rake

With ruby installed, install rake:

    gem install rake

#### Dependency 1: Adobe AIR Runtime: Install 2.7 or Greater

From within the directory where you checked out the scout-app repository, you can check your current version:

    rake air:version:check

If you need to update your SDK, you can follow the instructions given from the "air:version:check" or you will need to download/install manually.

### Dependency 2: Setting Up Your Development Environment

From within the directory where you checked out the scout-app repository, you can run the following:

    rake setup_dev

Everything should be automated for you except for the Adobe AIR developer tools. If you don't have those installed follow the instructions printed out by running "rake setup_dev".

### Step 3: Running ScoutApp

You should be able to run ScoutApp now, via a rake task from the project root in a console:

    # run ScoutApp in development (runs with AIR debugger/console)
    rake run:development

As a shortcut, you can simply run "rake" with no arguments and it will launch ScoutApp in development. Note, there are several rake tasks available to you. Run "rake -T" to see them all.