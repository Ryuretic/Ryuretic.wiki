Welcome to the Ryuretic wiki!

# Welcome to the Ryuretic wiki!

This page provides a brief tutorial for using the Ryuretic Platform. Also, see https://github.com/Ryuretic/RyureticLabs for additional examples for the Ryuretic framework. 

First, ensure that Ryu has been installed as your controller platform. The VM from www.sdnhub.org comes with mininet and ryu already installed. 

Second, create the following directory:

$ mkdir ryu/ryu/app/Ryuretic

Then, copy the following files from this [Github directory]{https://github.com/Ryuretic/Ryuretic/tree/master/RyureticFramework} to your ryu/ryu/apps/Ryuetic directory:

1. Ryuretic_Intf.py
2. Ryuretic.py
3. Switch_Mod13.py
4. Pkt_Parse13.py

### About the files: 

* Ryuretic_Intf.py: This is the user interface for the Ryuretic platform. It has five sections (indicated as #[1], #[2], #[3], #[4], #[5] where users can add changes.  

* Ryuretic.py: This is the file that handles events received from Ryu and pushes flow rules to the controller for upload to the OpenFlow switch

* switch_mod13.py: This is a simple, mac-learning application adapted from the original Ryu simple switch. It provided default mac-learning functionality for our controller. 

* Pkt_Parser_13.py: This file converts events into usable pkt objects for users.  

### How to run Ryuretic

1. In your controller terminal type: cd ryu
2. Enter PYTHONPATH=. ./bin/ryu-manager ryu/app/Ryuretic_Intf.py