The application uses encrypted sockets to send messages between the server and the client.
To establish correct communication it is required that each party has a certificate.
The client sends its certificate and validates the server certificate.
## Server site
> ssl.wrap_socket(client_socket, server_side=True, certfile=SERVER_CERT, keyfile=SERVER_KEY)

## client site
> context.wrap_socket(socket, server_side=False, server_hostname=SERVER_HOSTNAME)