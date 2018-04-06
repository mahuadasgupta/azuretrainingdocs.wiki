# How to become admin of your own container

As per the current setup  in training environment all users logs on as To  do system admin task we need  to  first become admin of our own container
steps:

* Login to  kshounish.com using putty 
* login to your container using your id
*  Become  admin of you system:sudo -s
* Become normal user back again: exit


# SSH Trusted Relationship Setup 


1) login to your account in training server kshounish.com and **do it  one time**.
> ssh-keygen -t rsa (  just press  couple of  return/enter  keys and complete)

this  will create   .ssh/id_rsa and .ssh/id_rsa.pub in you home directory 

2) using remote login create a  .ssh folder on destination  machine

> ssh username@<destinationdockerip> mkdir -p .ssh
> example 
> ssh nikhil@172.17.0.6 mkdir -p .ssh

3) using pipe concept   append the id_dsa.pub key to destination .ssh/authorized_key
( caution never use > operator . this will overrite the file. instead alawasy use >>)
> cat .ssh/id_rsa.pub | ssh username@<destinationdockerip> 'cat >> .ssh/authorized_keys'

> cat .ssh/id_rsa.pub | ssh nikhil@172.17.0.6 'cat >> .ssh/authorized_keys'

4) set the required permission on remote server
> ssh nikhil@172.17.0.6 "chmod 700 .ssh; chmod 640 .ssh/authorized_keys"

5)  login to remote system . It will login you in wihtout password 
> ssh nikhil@172.17.0.6

> Reference.(https://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/)

### How to use your own keys from putty
> install puttygen
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step1.png)<br>
> launch puttygen<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step2.png)<br>
> generate  key <br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step3.png)<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step4.png)<br>
>copy key on the box<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step5.png)<br>
> save it on .ssh/authorized_key of the intended user on server<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step6.png)<br>
>  click on  save private key and save .ppk keys in local filesystem.<br>

![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step7.png)<nr>
>start putty and set username@servername<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step8.png)<br>
>setup the auth section with  the private key saved<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step9.png)<br>
> click on open<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step10.png)<br>
> it should automatically log you in.<br>
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/puttygen-step11.png)<br>
 



<pre>Exercise: 1)
* login to kshounish.com using ssh
* login to  your own container
* create a user called testssh
* setup a trusted relationship between  your kshounish.com user and container user testssh. i.e when  you login to testssh in your  container it  should login without asking password.
Exercise: 2) create your own key and login to your user using putty without password.
Exercise: 3) enforce putty to use a user credential of remoteserver.(kshounish.com)
