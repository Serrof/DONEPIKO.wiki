Execute the following with administrator's privileges:


> sudo apt-get install software-properties-common

> sudo apt-add-repository universe && sudo apt-get update

> sudo apt-get install python-pip 

> sudo apt-get install python-tk

> sudo python -m pip install --upgrade pip

> sudo python -m pip install numpy

> sudo python -m pip install matplotlib 

> sudo python -m pip install scipy

> sudo CVOPT_BUILD_GLPK=1 python -m pip install cvxopt


This is enough at least on Ubuntu 16.

Replace "python" by "python3" if you're using Python 3.