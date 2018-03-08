Installing astrometry.net is kind of involved.

Here is its README: <http://astrometry.net/doc/readme.html#mac-os-x-using-homebrew>

* Download and extract its tarball using these instructions: [[link | source-packages]]

* Download a ton of FITS images. It's recommended to just download the ones relevant to your work. The whole set is many GB. For TESS, the relevant images are index-4208 to index-4219.fits.

  ```
     # recursive, doesn't import parents, doesn't save to hostname folder
     # doesn't overwrite existing, doesn't download index.html
     wget -r -np -nH -N -R index.html http://data.astrometry.net/4200/index-420[89].fits 
     wget -r -np -nH -N -R index.html http://data.astrometry.net/4200/index-421?.fits 
  ```

* Make sure you have all the necessary dependencies. I had to `brew install`/source install gcc, pkg-config, swig, PCRE, and cairo. My `brew` is weird and puts everything in `/usr/local/Cellar`, so I had to tell it to put things in `/usr/local/bin` instead:
  ```
   ln -s /usr/local/Cellar/gcc/7.3.0/bin/gcc-7 /usr/local/bin/gcc
  ```

* I also had to add the following to my `~/.bash_profile`:
  ```
  export PATH="/usr/local/opt/bzip2/bin:$PATH"
  export PATH="/usr/local/astrometry.net/bin:$PATH"
  ```

* In `/usr/local/astrometry/etc/astrometry.cfg`, add path to the index FITS images:
  ```
   add_path /Users/nmg/tess/qlp/tessninja/astrometry.net-0.73/4200
  ```

* Follow the instructions in the README above to make astrometry.net. 
  ```
  make 
  make py
  make extra
  sudo make install
  ```