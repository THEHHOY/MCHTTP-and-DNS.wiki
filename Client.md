# MCHTTP Api
## About
Its the client api. This can only talk to the server

## Contents

### `api.request(host,port,body,path,method,timeout)`

Host is the computer id of the server computer.

Port is the port of the webserver.

Body is the body of the message.

Path is the route on the server.

Method is the method to the server: `POST` `GET`

Timeout is the deadline of the message until it cuts off in seconds

Example:

```lua
local api = require("mchttp")

print(api.request(0,80,"hi","/echo","GET",5).body)
```

# DNS Api
## About

This communicates with the DNS api
You need to change the dns server with shell command `set networking.dns YOUR_SERVER`

## Contents

### `dns.lookup(address, timeout)`

Address is the address you want to get the ip from

Timeout is the time in seconds how long it needs to take to cut off

Example:
```lua
local dns = require("dnsapi")
local mchttp = require("mchttp")

print(mchttp.request(dns.lookup("example.com",5),80,"hi","/echo","GET",5).body)
```

# Craftium

## About
A browser engine for MCHTTP Protocol

## Contents

### `craftium.startInstance(code,terminal)`

Code is the sandboxed code

Terminal is the parent terminal of the sandbox

Example:
```lua
local craftium = require("craftium")
local dns = require("dnsapi")
local mchttp = require("mchttp")

if type(arg[1]) ~= "string" then
    error("Argument 1 expected to be string",0)
end

if fs.exists(arg[1]) then
    local handle = fs.open(arg[1],"r")
    local data = handle.readAll()
    handle.close()
    craftium.startInstance(data,term.current())
else
    local addr, err = dns.lookup(arg[1],5)
    if addr then
        print(addr)
        local result = mchttp.request(addr,80,nil,"/","GET",5)
        if result.status == 176 then error(result.body,0) end
        craftium.startInstance(result.body,term.current())
    else
        error(err,0)
    end
end
```