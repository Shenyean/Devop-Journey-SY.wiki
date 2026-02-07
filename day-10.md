This is Day 10
Objective of today's activity: 
We are trying to understand the use of route 53
1. create ec2 
2. create target groups, one for each of the ec2 instance that are in different subnet
3. Created the ALB then assign both the target group to the alb
4. route 53  create aliases for the 2 app and send them to the same alb
5. create 2 rules for the 2 different alias for the 2 application that will know when to send the request to the right target group / EC2 
6. what this does is that when the client key in the first add , example1.add.com it 