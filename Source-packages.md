Sometimes, packages aren't available through `pip.` This is a sad time for everyone. 

When this happens, you have to:
   1. Go to the package's website
   2. Download the latest thispackage.tar.gz file to a directory
   3. Unpack: `tar -xzf thispackage.tar.gz  #  it helps if you have gcc installed`
   4. `cd mypackage/`
   5. Make it work: `./configure && make && make install` 

If you get errors, it might be because you are missing other packages. 