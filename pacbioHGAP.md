It takes a few minutes to get AWS up and running. Per PB's own [SMRT-on-AWS help page](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/%22Installing%22-SMRT-Portal-the-easy-way---Launching-A-SMRT-Portal-AMI), I'm running an m3.2xlarge instance, which has 30GB(?) of memory and 2x80SSD. 

First, load PB run results (in `tar.gz` format) to Amazon S3 storage. I think we have 5GB for free, and our `tar.gz` results file from a single SMRT cell is at 3.9GB.

Once I have my instance up and running (I'm using spot instances with a $0.10/hr bid), log into `bash` shell using `ssh -i SMRTPortal.pem ubuntu@<public dns>`. Also, log into the GUI from my browser using `http://ec2-54-172-191-184.compute-1.amazonaws.com:8080/smrtportal`.

Once logged in, move to the correct folder `cd /opt/`, get the reads onto my instance `wget https://s3.amazonaws.com/acenito-wgs/pacbio_062_A01.tgz`...