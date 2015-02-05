Useful Links:
* [HGAP Overview](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/HGAP)
* [HGAP Specifics](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/HGAP-in-SMRT-Analysis)
* [SMRT on AWS](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/%22Installing%22-SMRT-Portal-the-easy-way---Launching-A-SMRT-Portal-AMI)
* [Another User's Blog](https://clydeandforth.wordpress.com/) - describes, among other things, the directory structure necessary to get things up and running.

It takes a few minutes to get AWS up and running. Per PB's instructions, I'm running an m3.2xlarge instance, which has 8 virtual CPUs, 30GB memory, and 2x80GB SSD storage. 

First, load PB run results (in `tar.gz` format) to Amazon S3 storage. I have 5GB for free for a year, and the `tar.gz` results file from a single SMRT cell is at 3.9GB. Hopefully `wgets` to Amazon EC2 don't count as "transfers" because we only get 15GB/mo for free :(

To reduce costs, I'm using spot instances. First, scope out the recent price history for the EC2 compute resource I need to use, then place a bid that's a bit more than that. For example, EC2 in Availability Zone `us-east-1a` has been running ~$0.06/hr, so I placed a $0.10/hr max bid. Once I have my instance up and running, log into `bash` shell using `ssh -i SMRTPortal.pem ubuntu@<public dns>`. Also, log into the GUI from my browser using `http://ec2-54-172-191-184.compute-1.amazonaws.com:8080/smrtportal`.

Once logged in, move to the correct folder, `sftp` the reads from local computer, and untar:

    cd /opt/smrtanalysis/userdata/inputs_dropbox
    tar -zxvf pacbio_062_A01.tgz

Next, in the SMRT Analysis browser view under "Import and Manage", add the path to the untarred project and scan for it.

For now (5 Feb 2015), it seems like the following parameters on 2 SMRT Cells (one using P5 and one using P6 chemistry) gives us the best performance: 

* Minimum Seed Length 500
* Minimum SubRead Length 4000 
* Genome Size 4M
* Total Coverage 15

This gives us:

* Number of Contigs: 33
* Longest Contig: 2069150
* N50 Contig Length: 524473