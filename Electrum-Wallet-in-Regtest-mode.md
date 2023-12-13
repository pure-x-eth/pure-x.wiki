1. to run on OSX in regtest mode:
````
open -n /Applications/Electrum.app --args --regtest
```

2. if server changed before running wallet, delete content of certificates folder:
```
cd ~/.electrum/regtest/certs
rm -rf *
```

3. connect to server in electrum wallet:
```
[ip]:50002
```


