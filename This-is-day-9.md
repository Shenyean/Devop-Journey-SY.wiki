Again i feel like i am starting to lose track of time
Today kode kloud task 
Create a GP3  vloume 
1.learning point : you can create a storage first, then attach a VM/ EC2 to it 
2. aws ec2 create-volume --volume-type gp3 --size 2 --availability-zone us-east-1a  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=datacenter-volume}]'

It is fucking painful to tag
