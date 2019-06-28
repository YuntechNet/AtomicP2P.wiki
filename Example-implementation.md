This page shows how to introduce this library into your own project.

# 1) Customize handler class
Write a Handler class which inherit AtomicP2P's Handler class.  
If you have any problems while customizing one.  
You can check out atomic_p2p.utils.communication.handler.py
```python
from atomic_p2p.utils.communication import Handler, Packet


class CustomHandler(Handler):
    pkt_type = "custom_pkt"

    def __init__(self, peer):
        super(CustomHandler, self).__init__(
            peer=peer, pkt_type=type(self).pkt_type)
    
    def on_send_pkt(self, target):
        # Here is some operations you may want to take while sending a packet.
        # ... statements ...
        # This will show out at sender's logger.
        self.peer.logger.info("send")
        return Packet(dst=target, src=self.peer.server_info.host,
                      _hash=self.peer._hash, _type=type(self).pkt_type, _data={
                          "This is your test data": "12345"
                          })
    
    def on_recv_pkt(self, src, pkt, conn):
        # Here is some operations when you recv a packet from remote peer.
        # ... statements ...
        self.peer.logger.info("src: {}, pkt: {}".format(src, pkt))
```

# 2) Customize peer class
Write a Peer class which inherit AtomicP2P's Peer class . 
```python
from atomic_p2p.peer import Peer
from custom_handler import CustomHandler


class CustomPeer(Peer):

    def __init__(self, host, name, role, cert, _hash):
        super(CustomPeer, self).__init__(
            host=host, name=name, role=role, cert=cert, _hash=_hash)
    
    def _register_handler(self):
        # You have to use this super() statement to call parent's _register_handler method.
        # Otherwise, this peer is not capable to communicate with other peer.
        # Please check atomic_p2p.peer.__init__.py's Peer class for more details.
        super(CustomPeer, self)._register_handler()
        installing_handlers = [
            CustomHandler(self)
        ]
        for each in installing_handlers:
            self.pkt_handlers[type(each).pkt_type] = each
```

# 3) Start use it!
```python
if __name__ == "__main__":
    import argparse
    from os import getcwd
    from time import sleep

    from atomic_p2p.peer.communication.net import JoinHandler
    from atomic_p2p.utils.security import (
        create_self_signed_cert as cssc
    )
    from custom_peer import CustomPeer


    parser = argparse.ArgumentParser()
    parser.add_argument('address', help='Service\'s host address.')
    parser.add_argument('-t', '--target', default='127.0.0.1:9000',
                        help='A peer address in Net.', dest='target')
    args, left = parser.parse_known_args()

    host = args.address
    target = args.target

    cert_file, key_file = cssc(cert_dir=getcwd(), cert_file="test.pem",
                               key_file="test.key")
    # This is a trick that allowed us to do any modified without restart a net.
    # For the reason of security, please DO NOT COPY AND PASTE AND USE while production.
    hash_str = "THIS IS A HASH"

    p = CustomPeer(
        host=host.split(":"), name="name_a", role="role_a",
        cert=(cert_file, key_file), _hash=hash_str)
    p.start()

    if target != host:
        # This is the manual way to join an exists net.
        # And the statement is equality to command 'peer join [target host]' 
        p.onProcess(['join', target])
        
        sleep(5)
        target_addr = target.split(":")
        target_addr[1] = int(target_addr[1])
        # This statement unicast the packet to target.
        p.handler_unicast_packet(host=(target_addr[0], target_addr[1]),
                                 pkt_type=CustomHandler.pkt_type)
```

# Something else...
## How to send a packet manually?
Every packet is strait defined by handler.  
So it is very important to predefine your handler's behavior first.  
Then you can make a unicast or broadcast like below:  
```python
# Unicast
p.handler_unicast_packet(host=(target_addr[0], target_addr[1]),
                         pkt_type=CustomHandler.pkt_type)
# Broadcast
# "all" will broadcast to each peer
# You can specified a role like "core" or something else.
role = "all"
p.handler_broadcast_packet(host=(None, role),
                           pkt_type=CustomHandler.pkt_type)
```

## How do I know what handler a peer have registered?
Currently we don't provide any way to operate on registered handler.  
You can not list all handler that the peer has registered.  
But you do can test a handler is registered or not like below:  
```python
handler = p.select_handler(pkt_type=TestExistsHandler.pkt_type)
if handler is None:
    # handler not registered.
    pass
else:
    # handler is registered.
    pass
```

## Can I send a packet that its handler is not registered?
Technically, no, you can't do it while that packet's handler not registered.
Both `handler_unicast_packet` and `handler_broadcast_packet` checks register relation while trying to pend the packet into sending queue.
But you do can archive with a very tricky way which is directly operate sending queue inside peer class.

AND HERE IS A VERY BIG BUT:
We don't recommend that way to force peer to send the packet.
Because we are trying to make every packet has properly handle by handler.
Once an improper packet has been pend in sending queue, the remote peer may not function normally.

## How do an instance which contains a CustomMessageHandler to handler value from other peer?
The idea of this structure is that we highly encapsulated the relation b/w Packet and Handler.  
It seems that any additional operation of packet from outer class is impossible.  
But actually, through your customize handler class, you do can decide what kind of arguments you want to give, when a handler is going to be initialize.  

And the solution is to give a callback argument would be very good and gentle.  
```python
from atomic_p2p.utils.communication import Handler


class CustomHandler(Handler):
    pkt_type = "custom_pkt"

    def __init__(self, peer, callback):
        super(CustomHandler, self).__init__(
            peer=peer, pkt_type=type(self).pkt_type)
        self.callback = callback
    
    ... statements ...
    
    def on_recv_pkt(self, src, pkt, conn):
        # Here is some operations when you recv a packet from remote peer.
        # ... statements ...
        self.peer.logger.info("src: {}, pkt: {}".format(src, pkt))
        # This gives the data to callback.
        self.callback(pkt.data)
```

But unfortunately, this solution will make the peer initialization been a little bit complex.  
The handler would take one more argument while registering the handler.  
And here comes two approach.  
### A) Also changes peer class's arguments
This will make arguments of class be very very hard to read.
```python
from atomic_p2p.peer import Peer
from custom_handler import CustomHandler


class CustomPeer(Peer):

    def __init__(self, host, name, role, cert, _hash, handler_callback):
        super(CustomPeer, self).__init__(
            host=host, name=name, role=role, cert=cert, _hash=_hash)
        # If you have a lot of handler needs callback, this may annoy you.
        self.handler_callback = handler_callback
    
    def _register_handler(self):
        super(CustomPeer, self)._register_handler()
        installing_handlers = [
            # Here puts the poor handler_callback
            CustomHandler(self, callback=self.handler_callback)
        ]
        for each in installing_handlers:
            self.pkt_handlers[type(each).pkt_type] = each
```

### B) Manual register handler outside peer class
At the definition of `_handler_register` inside Peer class.  
```python
def _register_handler(self) -> None:
    installing_handlers = [ ... handlers ... ]
    for each in installing_handlers:
        self.pkt_handlers[type(each).pkt_type] = each
```
You can manually register a handler outside custom peer class just like `_handler_register` method do.  
For example:  
```python
def handler_callback(data):
    pass

p = CustomPeer(...)
handler = CustomHandler(peer=p, callback=handler_callback)
p.pkt_handlers[type(handler).pkt_type] = handler
p.start()
```

I know this approach is very tricky, and I will provide a handler register method asap.  