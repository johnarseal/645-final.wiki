### This tutorial is based on installation guide on [https://wiki.tiker.net/PyCuda/Installation/Linux](https://wiki.tiker.net/PyCuda/Installation/Linux)

***
1. Make sure you have 100M available space on your disk by typing `du -sh` in your home directory
2. Download package as stated in the installation guide
3. extract the package, and cd to pycuda-VERSION, run `python configure.py  `
 USUALLY here you do not need to specify any option arguments
4. Here comes the tricky part. You need to specify where to install the package since we do not have permission to install it under the root directory.  
First, find a place you want to install it. For example, I want to install it under the ~local directory in my home diretory, I added  
> --home=/afs/andrew.cmu.edu/usr2/zhenz2/~local

In the install directory in the Makefile.
Then, to add this path to the PYTHONPATH environmental variable, I append  
> export PYTHONPATH="/afs/andrew.cmu.edu/usr2/zhenz2/~local/lib64/python/"

to the ~/.bash_profile file. You will need to replace the andrew ID here.  
Now after running `source ~/.bash_profile` you should be able to run `make install` ~!
