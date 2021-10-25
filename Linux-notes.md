Listing here some notes about linux use.

### Ensure your timezone is right
Make sure timezone setting is set right if you use linux without desktop like Ubuntu Server (I do).

Check current:
```shell script
timedatectl
```

List available ones:
```shell script
timedatectl list-timezones
```

Take in use:
```shell script
sudo timedatectl set-timezone Europe/Helsinki
```
* `Europe/Helsinki` replace with your actual timezone.

after this.. check current again to verify change.