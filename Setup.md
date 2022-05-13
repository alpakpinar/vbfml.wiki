## Setup on LXPlus

The `vbfml` code can be set up as follows on an LXPlus machine. We source a Python3.9 virtual environment, and install the `vbfml` package and it's dependencies on top of that. Regarding the ML library dependencies, please see the note below.

### Initial Setup

While installing the `vbfml` package for the first time, the following workflow should be followed:

```
# Source the python3.9 environment on lxplus
source /cvmfs/sft.cern.ch/lcg/views/LCG_101swan/x86_64-centos7-gcc8-opt/setup.sh

# Create a Python virtual environment to make your life easier
cd /path/to/your/working/area
ENVNAME="vbfmlenv"
python -m venv ${ENVNAME}

# Type "deactivate" to get out of the environment at any time
source ${ENVNAME}/bin/activate

# Clone the vbfml repository and install the dependencies
git clone git@github.com:alpakpinar/vbfml.git
pip install -e vbfml

# Add your new virtual env packages to PYTHONPATH
export PYTHONPATH=/path/to/vbfmlenv/lib/python3.9/site-packages:${PYTHONPATH}

# And you are good to go!
cd vbfml/vbfml
```

### Setup for Reuse

To easily set up the working environment after the initial setup, the user just needs to source the two virtual environments and include the `vbfmlenv` in the `PYTHONPATH` variable. It is handy to set up a function in `.bash_profile` or `.bashrc` to handle these tasks. Here is an example:

```
# In ~/.bash_profile
# Note that you need to update the "/path/to" placeholder paths 
# according to your vbfml/vbfmlenv directory structure!
function vbfmlsetup {
  source /cvmfs/sft.cern.ch/lcg/views/LCG_101swan/x86_64-centos7-gcc8-opt/setup.sh
  source /path/to/vbfmlenv/bin/activate
  cd /path/to/vbfml/vbfml
  export PYTHONPATH=/path/to/vbfmlenv/lib/python3.9/site-packages:${PYTHONPATH}
}
```

And when you log in to an LXPlus machine, you can simply execute this command to set up the environment:

```
vbfmlsetup
```

## Note on ML Dependencies

During the initial `vbfml` setup, the list of packages to be installed on top of the packages found in `LCG_101swan` environment are listed in [this](https://github.com/alpakpinar/vbfml/blob/main/requirements.txt) file. Note that in this file, requirements like `tensorflow`, `torch` and `xgboost` are **not** included. This is done on purpose, since these packages are already included in the `LCG_101swan` environment, and we're simply using the versions available on that environment, rather than re-installing them.

The list of packages included in `LCG_101swan` environment and their versions are listed in [this](https://lcginfo.cern.ch/release_packages/x86_64-centos7-gcc8-opt/101swan/) link.
 

