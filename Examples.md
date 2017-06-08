# Multi-Node With Redis Adapter

```js
const IO = require('koa-socket-2');
const Koa = require('koa');
const redis = require('socket.io-redis');

const app = new Koa();
const io = new IO();

io.attach(app);
io.adapter(redis({ host: 'localhost', port: 6379 }));
```