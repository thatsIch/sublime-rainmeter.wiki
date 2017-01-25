# Using Package Control

The easiest way to install is via [Package Control](https://packagecontrol.io/). If you don't have it
installed yet, I highly recommend it. Package Control will manage your
packages and update them automatically.

If you have Package Control installed:

* open the command palette (default <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>p</kbd>)
* run `Package Control: Install Package` command
* search for `Rainmeter` and hit enter

The package will now be installed and kept up-
to-date automatically.

# Using Git

Browse to your Sublime Text 3 Package folder 
(e.g. <em>C:\\Users\\\[Your Username\]\\AppData\\Roaming\\Sublime Text 3\\Packages</em> on Windows).
Then [clone](https://git-scm.com/docs/git-clone) the package there using [git](https://git-scm.com/):

	git clone https://github.com/thatsIch/sublime-rainmeter.git Rainmeter

As a result, this path should exist: <em>C:\\Users\\\[Your Username\]\\AppData\\Roaming\\Sublime Text 3\\Packages\\Rainmeter\\README.md</em>.

Don't forget to update regularly by running

	git pull

in the Rainmeter package directory.

# Manual Package Installation

* Download the latest version from the [build server](https://ci.appveyor.com/project/thatsIch/sublime-rainmeter/build/artifacts)
* Drop the .sublime-package file into your <em>Installed Packages</em> folder
  (<em>C:\\Users\\\[Your Username\]\\AppData\\Roaming\\Sublime Text 3\\Installed Packages</em> on Windows)

# Manual ZIP Installation

* Download the latest version from [github](https://github.com/thatsIch/sublime-rainmeter/archive/e-29-rewrite-readme.zip)
* Unzip it
* Rename the folder to *Rainmeter*
* Move it to *C:\\Users\\\[Your Username\]\\AppData\\Roaming\\Sublime Text 3\\Packages\\*
