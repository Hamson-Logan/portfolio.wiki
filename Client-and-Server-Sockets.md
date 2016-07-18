
The java.net.Socket class represents a socket this allows java.net.ServerSocket class to let a server program to listen for clients and establish connections with them through TCP. When establishing a TCP connection between two computers using sockets the server instantiates a ServerSocket object which points at the port the communication is to occur on. The server uses the accept() method of the ServerSocket class, and waits to hear from the client to connect to it through the port number. The constructor of the socket class does the actual attempt of connecting the client to the server and the port. if it is successful the two are able to communicate. After the connection is established, communication occurs using I/O streams.

Here is an Example of sending a message form client to server.


The Server:
'
import java.io.*;  

import java.net.*; 

public class severClass {  

public static void main(String[] args){  

try{  

ServerSocket SC=new ServerSocket(777); // which socket it uses.
  
Socket s=SC.accept();

//establishes the connection   

DataInputStream dataStream=new DataInputStream(s.getInputStream());  

String  string=(String)dataStream.readUTF();  

System.out.println(string);  

SC.close();  // remember to close it 

}catch(Exception e){System.out.println(e);}  // exception encase something happens

}  

}  

'

The Client:
'

import java.io.*;  

import java.net.*;  

public class clientSide {  

public static void main(String[] args) { 
 
try{   
   
Socket s=new Socket("localhost",777); //needs to be the same socket as above
 
DataOutputStream dataOut=new DataOutputStream(s.getOutputStream());  

dataOut.writeUTF("If you can read this it worked");  // the message to be sent

dataOut.flush();  

dataOut.close();  

s.close();  

}catch(Exception e){System.out.println(e);}  
}  
}  
'