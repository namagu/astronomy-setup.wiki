Installing astrometry.net is kind of involved.

Here is its README: <http://astrometry.net/doc/readme.html#mac-os-x-using-homebrew>

* Download and extract its tarball using these instructions: [[link | source-packages]]

* Download a ton of FITS images. Apparently you can download just the set that is useful for your purpose, but I went ahead and downloaded them all. 
  ```
     # recursive, doesn't import parents, doesn't save to hostname folder, doesn't overwrite existing, doesn't download index.html
     wget -r -np -nH -N -R index.html http://data.astrometry.net/4200/ 
  ```