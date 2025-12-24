Topic covered today . 
1.Docker
* docker network 

There are 3 net work type in docker. 
> 1. bridge( default)
> 2. None
> 3. Host - make use of host network, so there is mapping of port and also means a port cannot be used by multiple containers

We can create net work with 
`docker network create \
  --driver bridge \
  --subnet 182.18.0.0/16 \
  custom-isolated-network`

2. AWS 
* Elastic IP

What is elastic IP? 

Elastic IP is known as static external IP in other cloud service ( which make more sense). It is a set of static public IPV4 IP that has been allocated by AWS for your resources. Meaning that even if the servers ( EC2 service) the IP doesnt not change. traditionally IP will be return and there need to be a change of IP. 

this is how you can create a IP

`aws ec2 allocate-address \
    --domain vpc \
    --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=abc}]'`

3.Linux
How to turn off ssh root access for all user . 
First we need to configure the SSHD 
the first mistake i made was not updating the SShd in every server 
so go into every server, find the ssdh config and change the permission

*sudo vi /etc/ssh/sshd_config
