For day 2 i wish to attempt the following
# AWS daily 
Today question is to create a subnet in the private VPC
2 question to answer for my self today

1. What is a subnet?
A subnet is a smaller piece of the network, that is cut out for better management, this mean it control broadcast traffic( meaning it determine which data goes to who) and also for better security management ( some rules would apply for this subnet but maybe not the other)
2. Private VPC recap
private VPC is a piece of the cloud that has been isolated from the rest of the cloud for one's personal usage.

How do i set up a subnet in a VPC?
1. find out the VPC id 
`aws ec2 describe-vpcs`
2. Create subnet
`aws ec2 create-subnet --vpc-id vpc-068ec4453c37c8c9b --cidr-block 172.31.128.0/24`

{
    "Subnet": {
        "AvailabilityZoneId": "use1-az4",
        "MapCustomerOwnedIpOnLaunch": false,
        "OwnerId": "059727668942",
        "AssignIpv6AddressOnCreation": false,
        "Ipv6CidrBlockAssociationSet": [],
        "SubnetArn": "arn:aws:ec2:us-east-1:059727668942:subnet/subnet-039626e0c7c3f3049",
        "EnableDns64": false,
        "Ipv6Native": false,
        "PrivateDnsNameOptionsOnLaunch": {
            "HostnameType": "ip-name",
            "EnableResourceNameDnsARecord": false,
            "EnableResourceNameDnsAAAARecord": false
        },
        "SubnetId": "subnet-039626e0c7c3f3049",
        "State": "available",
        "VpcId": "vpc-068ec4453c37c8c9b",
        "CidrBlock": "172.31.128.0/24",
        "AvailableIpAddressCount": 251,
        "AvailabilityZone": "us-east-1b",
        "DefaultForAz": false,
        "MapPublicIpOnLaunch": false
    }
}
`

3. name the subnet using tag
`aws ec2 create-tags --resources subnet-039626e0c7c3f3049 --tags Key=Name,Value=devops-subnet`


## Devops Quest
Create a linus user with expiry 
`sudo useradd -e 2025-12-31 username`

## docker topic. 
I would like to catch up with the docker topic i tried to cover today . 
docker engine

run -v /opt/data:/var/lib/mysql -d  --name mysql-db -e MYSQL_ROOT_PASSWORD=db_pass123 mysql