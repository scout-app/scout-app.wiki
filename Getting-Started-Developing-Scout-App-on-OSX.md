### Step 0: To Clear Up Any Assumptions

ScoutApp...

* is developed using JRuby and Adobe AIR
* requires Ruby, Rake, and Bundler to setup the development environment

### Step 1: Clone The Project

    git clone git@github.com:mhs/scout-app.git

### Step 2: Install Dependencies (Ruby, Rake, Bundler)

The first two dependencies are that you have Ruby 1.9.x and Rake installed first. If you do not have Ruby on Rake please see [[Installing-Ruby,-Rake-for-Developing-ScoutApp]] otherwise you can skip this step altogether.

Lastly, you need to have [coffee-script][0] installed. If you have [homebrew][1] installed then running "rake" will auto-install it for you. If you do not have [homebrew][1] installed you will need to install coffee-script yourself.

### Step 3: Setting Up Your Development Environment

From within the directory where you checked out the scout-app repository, you can run the following:

    bundle install
    rake build:development

If something cannot be automatically installed this task will print out instructions or information for how to install the missing components.

### Step 4: Running ScoutApp

You should be able to run ScoutApp now, via a rake task from the project root in a console:

    rake run:development

### Misc Things That May Be Of Use

* "rake dev:clean" will clean your vendorized development environment. You can re-run "bin/rake dev:setup" to re-initialize it.
* "rake dev:redo" will clean and then setup your development environment. This can be useful when you want to start fresh.

[0]: http://jashkenas.github.com/coffee-script/
[1]: https://github.com/mxcl/homebrew