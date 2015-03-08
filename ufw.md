# ufw firewall setup
## install ufw
```
sudo apt-get install ufw
```

## checkout firewall status
```
ufw status
```

## add rule
### allow port 80 for any
```
ufw allow 80
```
### allow ip for any port
```
ufw allow from $ip
```
### allow ip for port 22
```
ufw allow from $ip to any port 22 
```

## ufw config file backup
```
/lib/ufw/user.rules
/lib/ufw/user6.rules
```