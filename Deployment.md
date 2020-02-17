## AWS
There are currently no Terraform or Ansible scripts for Curious Coffee, everything has been set up manually. 

### Structure
There are two EC2 instances running. One hosts the main app, the other hosts the MongoDB instance. A load balancer sits in front of the main app's EC2 instance, forwarding to the EC2 instance. A Route53 record that specifies a DNS entry pointing at the load balancer.