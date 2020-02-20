```c
char* net_ip();
```
Returns the IP address of your 3DS as a string
- This string *SHOULD NOT* be freed


```c
int net_udp_recv(char* buffer, int size, int* received);
int net_tcp_recv(char* buffer, int size, int* received);
```
Receives data (such as pkx, WC, etc.) sent from a client running on another device
- `char* buffer`: pointer to an existing `char` Array to hold the data being received
- `int size`: expected number of bytes
- `int* received`: pointer to an existing `int` variable to hold the number of received bytes
- returns `0` if data was successfully received (scripts will need to check the validity of the received data themselves)


```c
int net_tcp_send(char* ip, int port, char* buffer, int size);
```
Sends data to a compatible client on another device
- `char* ip`: IP address of device to send data to
- `int port`: port on device to send data to
- `char* buffer`: data to send
- `int size`: size of data being sent, in bytes
- returns `0` if successful


```c
int fetch_web_content(char** out, int* outSize, char* url);
```

> Added after v8.0.3
