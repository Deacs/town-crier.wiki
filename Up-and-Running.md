## Ensure the VM is running
- `cd ~/Homestead`
- `vagrant up`

## Start Redis
- `cd /DOMAIN/redis-3.0.7/src/`
- `redis-server`

## Check Redis and/or debug
- `cd /DOMAIN/redis-3.0.7/src/`
- `redis-cli`

## Start the Node service
- `cd ~/Homestead`
- `vagrant ssh`
- `cd ~/Code/town-crier`
- `node socket.js`

## Aliases
I have set up an alias to my current stable version of Redis - `redis-stable` is an alias of `cd /DOMAIN/redis-3.2.8`