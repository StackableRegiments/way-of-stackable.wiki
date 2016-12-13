There is one jumpbox for each operational user.  They are the only servers that allow external SSH access.  They act as a bridge to the internal servers, and are disabled when not in use.

    ssh -i "[name].pem" ec2-user@ec2-[XXX-XXX-XXX-XXX].compute-1.amazonaws.com

Scripts to login to other servers are located in `~/bin`.