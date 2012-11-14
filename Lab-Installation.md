### Additional Environmental Variables 

Set the environmental variable ``PYTHONPATH`` to include script files:
On linux, add the following line to ``/etc/environment``, e.g:

``export PYTHONPATH=$PYTHONPATH:/home/USERNAME/LabRAD/``

### Directory Structure

Each experiment uses two git repositories: Haeffner-Lab-LabRAD-Tools for common servers and clients and one containing code that is only useful for that experiment. To achieve this, we use the following directory structure

    LabRAD\
           __init__.py
           \common\...
           \experiment_name\...