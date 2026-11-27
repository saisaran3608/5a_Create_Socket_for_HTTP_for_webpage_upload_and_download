# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
### client
```
import socket

s = socket.socket()
s.connect(("localhost", 8081))

ch = input("1. Download  2. Upload : ")

if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())

    data = s.recv(4096)
    print(data.decode())

else:
    msg = input("Enter data to upload: ")

    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())

    data = s.recv(1024)
    print(data.decode())

s.close()
```
### server
```
```python
import socket

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()

    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html", "r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]

        f = open("upload.txt", "w")
        f.write(data)
        f.close()

        c.send(
            "HTTP/1.1 200 OK\n\nFile Uploaded".encode()
        )

    c.close()
```

## OUTPUT
<img width="960" height="504" alt="Screenshot 2026-11-27 084240" src="https://github.com/user-attachments/assets/e1833972-44df-475b-a254-365ebffb2a68" />
<img width="960" height="504" alt="Screenshot 2026-11-27 084245" src="https://github.com/user-attachments/assets/fa685ab0-fc01-4f4d-af6e-a2f169d05777" />
<img width="960" height="504" alt="Screenshot 2026-11-27 083759" src="https://github.com/user-attachments/assets/a892b161-afc9-4b4b-b14c-33cd9d341956" />
<img width="960" height="504" alt="Screenshot 2026-11-27 083842" src="https://github.com/user-attachments/assets/a00a3589-ddf6-4cc8-92f7-30a07b246ef4" />
<img width="960" height="504" alt="Screenshot 2026-11-27 084227" src="https://github.com/user-attachments/assets/c2bac020-bbfa-4687-bfb4-e23e988a4ff0" />


## Result
Thus the socket for HTTP for web page upload and download created and Executed
