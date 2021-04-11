#### `Srvauth` is a dockered microservice 

Its a microservice in a container, developed in GO. This is an handy add-on to your application __running on your device__ to get your hands off from 

- device authentication
- device registration

It can connect to the designated service api on the cloud and check for authentication and registration. Other worker containers can wait for this to finish and then either choose to continue / abort. `Srvauth` communicates via a socket, and with a fixed json message to let know the status. 

Worker containers each can have their own halt socket that this service sends a message to.

#### What to expect on the listener socket ?

```json
{
    "auth": true,
    "reg": true
}
```

Listeners can expect a short (512 MB, max) message on the `halt.sock` for communication from `srvauth`. This message denotes status of 2 things : Authentication success/ fail, Registration success / fail. Either of the cases the srvauth shall exit once it has deposited the message on all sockets