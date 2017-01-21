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