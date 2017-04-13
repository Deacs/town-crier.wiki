## Ensure the VM is running
- `cd ~/Homestead`
- `vagrant up`

_Please note: DOMAIN is a placeholder for your local root_

## Aliases
I have set up an alias to my current stable version of Redis - 
`redis-stable` is an alias of `cd /DOMAIN/redis-3.2.8`

## Start Redis
- `redis-stable`
- `cd src`
- `redis-server`

## Check Redis and/or debug
- `redis-stable`
- `cd src`
- `redis-cli`

## Start the Node service
_Please note: I have a standard Homestead set up, hence the ~/Code root for the app_
- `cd ~/Homestead`
- `vagrant ssh`
- `cd ~/Code/town-crier`
- `node socket.js`
