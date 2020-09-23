Sometimes we need to authenticate the requests outgoing from the event manager to other services in some way. EventManager already provides some authentication methods implemented out of the box that you can use.

For the moment, the existing implementations are:

- None auth
- Basic auth
- OAuth client password
- [Custom auth adapter](https://github.com/Cecropia/Event-Manager/wiki/Custom-Authentication-Adapter)