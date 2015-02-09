To port bcbio-nextgen to the Common Workflow Language(CWL), which is currently being defined, we need a detailed understanding of dockerified bcbio-nextgen. 

## The current state of affairs 

### Setup

In https://github.com/kern3020/incubator/blob/master/cloud/ you'll find the scripts I am using to setup a virtual machine. In addition to installing docker and importing a stable bcbio image, the bcbio-nextgen-vm project (which will be used to call the dockerified version) is installed as well as required ubuntu packages and pip modules. 

### bcbio_vm.py runfn 

**bcbio_vm.py runfn** is used to call the dockerified version. It takes three positional positional arguments. 

