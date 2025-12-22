Welcome to the Devop-Journey-SY wiki!

This is the Offical day one of my devops journey and I intend to document it as far as i can go. 

I have been working on kodekloud for the last couple of days and i have completed some of the basic linux lesson. 
I am starting to work on kodekloud 100 days of dev ops  .
The first puzzle for today is to create a user with non interactive shell. 
So the first question i have is , what is meant by a non-interactive shell? 
A non-interactive shell is a linux shell that allow you to run commands without human intervention. Apparently it is like a script only shell, it opens up, run the code, then shut downs.
It is a import security measure as it prevent hackers who have the access to these account to run command manually in the system. 

Here are 2 things that i learn/ recap in this exercise to create a user in an app server with non interactive shell 
1. login to server a different user 
`ssh username@where_you_want_to_be`
2. sudo adduser -s /sbin/nologin username
3. how to use grep (simple use case) 
grep what_you_finding where_you_looking_at