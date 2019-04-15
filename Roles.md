Never put your access keys in your code.  Especially if that code is getting uploaded to GitHub, since there are people who have written scripts to search for these keys on GitHub.  Keys on GitHub should be assumed to be comprimised. 

Instead use IAM Roles:
•	A role can be created that allows EC2 to communicate with S3, for example 
•	Roles are preferred from a security perspective 
•	Roles are controlled by policies (JSON) and they take immediate affect when changed, without any reboot required
•	After a role has been applied, if there are invalid credentials saved on an EC2 instance, then the credentials need to be cleared out from a hidden directory on the instance.  This can be done by running the following commands 

`cd ~/.aws`
`rm credentials `
`y`
`rm config`
`y`
