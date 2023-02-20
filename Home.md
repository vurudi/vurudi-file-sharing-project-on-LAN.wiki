**# Welcome to the vurudi-file-sharing-project-on-LAN wiki!**

this I a python project.
It has two scripts the _**send.py**_ and the **_recieve.py_** 
these two scripts implement file transfer protocol in python.

The receive script acts as the server waiting for new connection. 
and whenever one is detected, it gets ready to receive files. 

The _**send.py**_ script on the other hand acts as the client that tries to 
connect to the server this case recieve.py script at run time. 

if the server is up and running the connection is established and the client or send 
module is ready to share files else connection fails the client crushes. 
