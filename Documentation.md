###Setting up SINGA

This section describes how to set up and configure SINGA, so that you can quickly perform deep 

learning tasks.

####Prerequisites

GNU/Linux is supported as a development and production platform.

Required Software

* g++
* python
* mpich
* Hadoop HDFS

Required External Library
* gflags
* glog
* gtest
* google-protobuf
* boost
* opencv

####Installing Software and Library

If your cluster doesn’t have the requisite software or library you will need to install it.
For example:
XXXXXX
#####Download
To get a SINGA distribution, download a recent stable release from XXXXXX.

#####Configure Environment
Unpack the downloaded SINGA distribution. In the distribution, edit the file Makefile to configure the 
compiling environment.
Set HOME_DIR as the folder that installs all required external libs, eg:

    HOME_DIR := /home/user/install

Set INCLUDE_DIRS and  LIBRARY_DIRS for header folders and lib folders respectively, eg:

    INCLUDE_DIRS := $(HOME_DIR)/include $(HOME_DIR)/mpich/include ./include/da ./include\
    LIBRARY_DIRS := $(HOME_DIR)/lib64 $(HOME_DIR)/lib $(HOME_DIR)/mpich/lib\

####Compile
In the SINGA directory, compile the whole program in the terminal

    $ make

Or, build the loader component specifically

    $ make loader

####Run Data Loader
The data loader is responsible for distributing the workloads in the HDFS into local file systems on 
worker nodes. It is launched by the file script/load_data.py. Run the following command to list all arguments for the script

     $ ./script/load_data.py –h

Note that the argument n (dataset size) is compulsory to be explicitly determined.
Run the scripts to partition the workloads, for example:

    $ ./script/load_data.py 1000 –local /data1/user/validation –hdfs imagenet12/validation