Installing astrometry.net is kind of involved.

Here is its README: <http://astrometry.net/doc/readme.html#mac-os-x-using-homebrew>

* Download and extract its tarball using these instructions: [[link | source-packages]]

* Download a ton of FITS images:
  ```
     # recursive, doesn't import parents, doesn't overwrite existing, doesn't save to hostname folder, doesn't download index.html
     wget -r -np -nH -N -R index.html http://data.astrometry.net/4200/ 
  ```