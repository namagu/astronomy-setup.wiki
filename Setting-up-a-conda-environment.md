## What is an environment?

Apparently, an environment is a little Python universe where you hand-pick the packages and versions of every Python package included. 

I used `https://conda.io/docs/user-guide/tasks/manage-environments.html` as a guide.

## How to make an environment

I wanted to be fancy and use an `environment.yml` file to automatically import a bunch of the obvious packages, including:
* python 2.7
* astropy
* numpy
* scipy
* matplotlib

The others require installing from source. This means you have to download the tarball (a very compressed ball of files) from the package's website (or a mirror site, if it's big or traffic to the home site is high), and then install it on your own computer.
