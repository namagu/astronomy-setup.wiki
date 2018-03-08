## What is an environment?

Apparently, an environment is a little Python universe where you hand-pick the packages and versions of every Python package included. 

I used <https://conda.io/docs/user-guide/tasks/manage-environments.html> as a guide.

## How to make an environment

### Build the environment
I wanted to be fancy and use an `environment.yml` file to automatically import a bunch of the obvious packages, including:
* python 2.7
* astropy
* numpy
* scipy
* matplotlib

I'm not 100% on what "yml" stands for. I put mine up in the repo. 
Basically, you give a name for your little universe (I chose "ffitry" and recommend choosing similarly short, snappy, moderately descriptive names) and the names and versions of the packages you want. Apparently it can screw things up if you create an environment, then add packages in later. I don't know how bad this actually is, but I wanted to try bulk-building an environment with as much initially installed as possible.

```
mkdir your-cool-science-directory
cd your-cool-science-directory
vim environment.yml     # add your cool packages here
```

### Implement the environment:
```
conda env create -f environment.yml
```

#### Common error:
I got this error a lot if a package wasn't in pip and needed to be installed from a website.
```
Solving environment: failed

ResolvePackageNotFound: 
   - nameofpackage
```

If you want to see if a package is on pip:
```
pip search thispackage
```

### Activating
Activate the environment (a.k.a. enter the new little universe)
```
source activate myenv
```

### Deactivating
Leave the tiny universe
``` 
source deactivate myenv
```

The other packages [[require installing from source|Source-packages]]. This means you have to download the tarball (a very compressed ball of files) from the package's website (or a mirror site, if it's big or traffic to the home site is high), and then install it on your own computer. 

If you screw up or want to start over:
```
conda remove --name myenv --all
```
