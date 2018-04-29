Example plugin configurations for `/etc/munin/plugin-conf.d`.

Please take a look at the source code of each plugin for more explanations!

### ADSL_VIGOR120
```ini
[adsl]
env.hostname  my-vigor.local
env.address   192.168.1.1
env.password  password
```

### DOVADO_TINY
```ini
[dovado]
env.hostname      my-dovado.local
env.www_address   192.168.0.1
env.www_username  admin
env.www_password  password
env.guestmode     false
env.smsforward    user@example.net
```

### XDSL_VV2220
```ini
[xdsl]
env.hostname      my-adb.local
env.www_address   10.0.0.138
env.www_username  Telek0m
env.www_password  […]
env.extended      true
```
