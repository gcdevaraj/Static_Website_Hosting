# Static_Website_Hosting
This is an static web hosting on aws server

Steps to follow to host an static website on aws ec2 machine

Steps :

1. create an ec2 machine in an aws
2. choose an ami and upload the key value ,edit network setting and launch an ec2 instance
3. Then try to edit inbound rules by allowing the port 80 for http
4. one the ec2 instance launched the open an aws console shell
5. check the git version in it if not try to install it by command
    sudo apt install git

6. Next you clone your source code from the github repo by command
     git clone git_repo_url

7. Install the apche server(acts as an web server to server the static web) in ec2 and command is
    apt install apache2 -y

8. Then try to copy an sourcecode in an ec2 machine to the path /var/www/html
9. Try an command ls it should show you static web files
10. Then try to start and enable your apache2 web server by pasting this commands
    systemctl start apache2
    systemctl enable apache2

11. copy your ec2 public ip adress then try to search in a browser
    http://ec2-public-ip

12. you will get the static website which you have hosted on aws ec2


    <img width="1877" height="961" alt="Screenshot 2026-07-08 124914" src="https://github.com/user-attachments/assets/f78dac14-8c67-4022-94f9-fcaecc50aacd" />

    
