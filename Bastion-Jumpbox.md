There is one jumpbox for each operational user.  They are the only servers that allow external access.  They act as a bridge to the internal servers, and are disabled when not in use.

# SSH

To SSH (Secure SHell) to the jumpbox:

    ssh -i "[name].pem" ec2-user@ec2-[XXX-XXX-XXX-XXX].compute-1.amazonaws.com

Scripts to login to other servers are located in `~/bin`.

# SCP

To SCP (Secure CoPy) to the jumpbox using PuTTY:

    pscp -i [name.ppk] [sourceFilename] ec2-user@ec2-[XXX-XXX-XXX-XXX].compute-1.amazonaws.com:[destFilename]

To SCP to internal servers from the jumpbox:

    scp -i "[name].pem" [sourceFilename] ec2-user@[internalHostName]:[destFilename]