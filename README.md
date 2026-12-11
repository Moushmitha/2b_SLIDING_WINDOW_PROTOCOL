# 2b IMPLEMENTATION OF SLIDING WINDOW PROTOCOL
## AIM
## ALGORITHM:
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
```
server.py

import socket

s = socket.socket()
s.bind(('localhost', 12345))
s.listen(1)

print("Server is waiting for client...")
conn, addr = s.accept()
print("Client connected")

f = conn.makefile('r')

n = int(f.readline())

for i in range(n):
    frame = f.readline().strip()
    print("Received:", frame)

    ack = "ACK " + str(i + 1)
    conn.send((ack + "\n").encode())
    print("Sent:", ack)

print("All frames received successfully")

conn.close()
s.close()


client.py

import socket

s = socket.socket()
s.connect(('localhost', 12345))

n = int(input("Enter number of frames: "))
w = int(input("Enter window size: "))

s.send((str(n) + "\n").encode())

i = 1

while i <= n:
    print("\nSending frames:")

    for j in range(i, min(i + w, n + 1)):
        print("Frame", j)
        s.send(("Frame " + str(j) + "\n").encode())

    print("\nWaiting for ACKs:")

    for j in range(i, min(i + w, n + 1)):
        ack = s.recv(1024).decode().strip()
        print("Received:", ack)

    i = i + w

print("\nAll frames sent successfully")

s.close()


```
## OUPUT
<img width="1887" height="1078" alt="image" src="https://github.com/user-attachments/assets/5d7f9865-c9fe-406e-9367-5df2f80d59f3" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed
