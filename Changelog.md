v1.2
 - [Events](https://github.com/php-helix/event) added: `close`, `shutdown`, `accept`
 - Reactor automatically removes closed sockets.
 - Reactor can select / be polled without invoking callbacks.
 - Other convenience functions.

v1.1
 - [Add Socket->getDomain()](https://github.com/php-helix/socket/issues/5)
 - [Abstractify Socket, Client, Server](https://github.com/php-helix/socket/issues/4)
 - [Add static Socket::getType()](https://github.com/php-helix/socket/issues/3)