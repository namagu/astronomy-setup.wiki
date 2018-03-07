Installing astrometry.net is kind of involved.

Here is its README: <http://astrometry.net/doc/readme.html#mac-os-x-using-homebrew>

* Download and extract its tarball using these instructions: [[link | source-packages]]

* Download a ton of FITS images. Apparently you can download just the set that is useful for your purpose, but I went ahead and downloaded them all. 
  ```
     # recursive, doesn't import parents, doesn't save to hostname folder, doesn't overwrite existing, doesn't download index.html
     wget -r -np -nH -N -R index.html http://data.astrometry.net/4200/ 
  ```

* Make sure you have all the necessary dependencies. I had to `brew install`/source install gcc, pkg-config, swig, PCRE, and cairo. I also had to add the following to my `~/.bash_profile`:
```
export PATH="/usr/local/opt/bzip2/bin:$PATH"
export PATH="/usr/local/astrometry.net/bin:$PATH"
```

* Follow the instructions in the README above to make astrometry.net. 
