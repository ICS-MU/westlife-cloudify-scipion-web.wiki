# Data handling in Scipion

Data handling for Scipion is based on following principles:
* primary storage for the data is a OneData folder
* when deploying a Scipion instance, the data is copied onto computation nodes
* to protect the data, locking is in place--a primary storage folder can be deployed just once at the same time. To deploy it somewhere else, un-deploy where it is currently deployed.
* working data is periodically copied into OneData to keep the primary storage in sync with the working environment
* when un-deploying a Scipion instance, the data is finally copied back into OneData and the computation nodes are cleaned and released
