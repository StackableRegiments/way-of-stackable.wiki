There is one jumpbox for each operational user.  They are the only servers that allow external SSH access.  They act as a bridge to the internal servers, and are disabled when not in use.

    ssh -i "doug.pem" ec2-user@ec2-XX-XX-XX-XX.compute-1.amazonaws.com