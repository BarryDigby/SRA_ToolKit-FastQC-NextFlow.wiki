The singularity container /image for this practical contains all necessary packages. Before accessing the container and executing any commands, run the following command to ssh to a compute node (don't run anything on the head node!!!)

    salloc
    ssh $(srun hostname)

Commands can be called interactively from inside the container by creating a shell inside the image as such (don't forget to `module load singularity` first): 

    singularity shell practical_1.simg - B /data/yourname/
This `-B` flag tells the cluster we want to mount this directory to the image, so we can seamlessly cross talk between the container and the specified file directory. From this shell, you can try running the following:
    fastqc --help
You should get a locale warning - which is fine - but also get an output of the help section for fastqc. 
To run commands from outside the container, you can use this syntax:

    singularity exec -B /data/yourname/ practical_1.simg fastqc --help
For more information on singularity, see the website detailed below. 

#### Sources:

1. https://singularity.lbl.gov/user-guide