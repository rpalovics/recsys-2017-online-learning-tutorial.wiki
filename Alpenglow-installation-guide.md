<p align="center">
  <img src="https://github.com/rpalovics/Alpenglow/blob/master/misc/alpenglow.png" height=100 alt="alpenglow"/>
</p>

# Alpenglow installation

* Install [Anaconda 3.6](https://www.continuum.io/downloads)
* Create a new conda environment: `conda create -n alpenglow-env python=3.5`
* Activate the new env:
  * Mac/Linux: `source activate alpenglow-env`
  * Windows: `activate alpenglow-env`
* Install neccessary packages:
  * `conda install -c conda-forge alpenglow pyarrow matplotlib`
  * `conda install -c anaconda seaborn `

* **Next, you will need to [install Zeppelin](https://github.com/rpalovics/recsys-2017-online-learning-tutorial/wiki/Zeppelin-installation-guide). Make sure you start Zeppelin from the shell where you activated the conda environment!**