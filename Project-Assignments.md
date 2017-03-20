**Assignment 1:**
Write a Dockerfile (CentOS 6) to install the following in a Docker continer:
Python 2.7
MongoDB - any version
Apache tomcat 7 - running on port 8080
Please include comments at every command explaining what it does.
Write the command to run the Dockerfile such that once the container boots, apache tomcat's home page is accessible from the host on port 7080.

**Solution:**

cat > Dockerfile
FROM centos:6

RUN yum -y update && yum clean all

RUN yum install python2.7 & /
                               mongo3 & /
		       tomcat7 & /
			 bash & /
                                      vim 

docker build –t zycusdocker .
docker run –d –p 7080:8080  –name some-app  zycusdocker 

**Assignment 2:**
Write a bash/python script that takes list of hostnames (comma separated) as an argument.
This script, when executed, should connect to all the servers via. SSH (standard port) (assume password-less connectivity) and give a single prompt to the user.
When the user executes a command on this prompt, the script should run the command on all connected servers and display the output.
Make this as efficient as possible, code comments appreciated.

**Solution:**
./script.sh host1,host2,host2

#!/bin/bash
for i in $(echo $* | sed "s/,/ /g")
do
	echo "Please enter the command: "
    read cmd
	ssh unix-user@$i "echo 'Command $cmd output on Host:`hostname`'; `cmd`; "
done


**Alternate Solution with Ansible:**
Edit (or create) /etc/ansible/hosts and put one or more remote systems in it. 
Your public SSH key should be located in authorized_keys on those systems

cat > /etc/ansible/hosts
host1
host2
host3

Commands:
ansible all -m ping
ansible all -m shell -a 'echo "Hello Ansible"'


**Assignment 3:**
Consider a monolithic java application stack.
Apache Web Server, Apache Tomcat application server with Active MQ and Oracle and MongoDB backend.
Propose a solution to migrate this application stack to AWS. Mention all the AWS services you would use and how you would maintain HA and Load Balancing (consider app to be stateless). Mention rationale for each design decision.


**Solution:**
Containerizing the services such as  Apache Web Server, Apache Tomcat application server and Oracle and MongoDB backend.
Use Amazon eC2 instances(Micro,Small & Large) depending on configuration required to host these services.
Distributing these services across multiple eC2 instances using swarm cluster to achieve clustered environment and maintain HA and Load Balancing
Creating a volume mount to copy/migrate data of currently running services to the newly created cloud instance.



**Assignment 4:**
Application patch is released by Engineering team to resolve a bug. However, after applying a patch, another issue which was fixed earlier opens up again. What Engineering could have done wrong in their development and release cycle which caused this issue? Also, what is the resolution for the each case that you would mention as issue?


**Solution:**
Monitor the patch status of all your applications : 
First to be aware when new patches are needed. This can be accomplish by employing a solution that monitors your network patch status and notifies you automatically when patches are available.
Test patches before deploying :
Ensure optimum patch testing before patch deployment.
Ensure that you keep perfectly mirrored test machines with the same exact software and same versions of your production network. 
Disaster Recovery:
Best practice is to have a disaster recovery plan should your patch management fail and cause problems. Backups are the easiest option and they can also be used to mitigate other risks such as a virus infection or intrusion.


**Assignment 5:**
Assume a tech-stack as J2EE Application Server (J boss, Web logic, Web sphere, etc) Apache as Web Layer and Oracle RAC as DB layer.J Boss and Apache are working in 3 node cluster. (If not J boss than consider any other application server)We need to upgrade the application which is deployed on J Boss in HA mode with zero downtime to end customer.Tell us the methodology on how this can be achieved. Also, let us know different scenarios which need to be taken care for failure scenarios.


**Solution:**

---

- hosts: app
  max_fail_percentage: 1
  serial: 1

  tasks:

  - name: take out of load balancer pool
    command: /usr/bin/take_out_of_pool {{ inventory_hostname }}
    
  - name: Application upgrade steps
    yum: name=some-app state=latest

  - name: add back to load balancer pool
    command: /usr/bin/add_back_to_pool {{ inventory_hostname }}
    

