## Ensure the VM is running
- `cd ~/Homestead`
- `vagrant up`

## Aliases
I have set up an alias to my current stable version of Redis - `redis-stable` is an alias of `cd /DOMAIN/redis-3.2.8`

## Start Redis
- `redis-stable`
- `cd src`
- `redis-server`

## Check Redis and/or debug
- `redis-stable`
- `cd src`
- `redis-cli`

## Start the Node service
- `cd ~/Homestead`
- `vagrant ssh`
- `cd ~/Code/town-crier`
- `node socket.js`
