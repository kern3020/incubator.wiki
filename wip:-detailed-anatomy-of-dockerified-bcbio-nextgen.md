To port bcbio-nextgen to the Common Workflow Language(CWL), which is currently being defined, we need a detailed understanding of dockerified bcbio-nextgen. This will enumerate the mount points, I/O, functions, etc.  The goal here is to provide a solid function for CWL. 

## The current state of affairs 

### relevant repository

* **bcbio-nextgen** is the heart and soul of bcbio. If you're looking info source which does something biological computational, this is a good place to start. 
* **bcbio-nextgen-vm** provides code to run bcbio via containers and VMs
* **cloudbiolinux**: For our purposes we will be using this to retrieve data. 

### Setup

In https://github.com/kern3020/incubator/blob/master/cloud/ you'll find the scripts I am using to setup a virtual machine. In addition to installing docker and importing a stable bcbio image, the bcbio-nextgen-vm project (which will be used to call the dockerified version) is installed as well as required ubuntu packages and pip modules. 

### bcbio_vm.py runfn 

**bcbio_vm.py runfn** is used to call the dockerified version. It takes three positional positional arguments. 

* **fn_name** is a function name. These are not fully qualified python function names. You'll find these strings defined in the main.py of the pipeline.  An example is "process_alignment". See https://github.com/chapmanb/bcbio-nextgen/blob/master/bcbio/pipeline/main.py#L148 for more examples.
* **parallel** is a yaml file which is read in as a python dictionary and '_has information about parallelization strategy and this could be empty right now. Longer term it will store details about what files we need to grab to do the process and there is_
_a little of that there right now (in `fresources` = file resources)_' from personal correspondence with Brad.
* **runargs** is a yaml file which is read in as a python directory which is the data object which gets passed around. 

### Mount points

biodata is a key mount point. How is it built? 