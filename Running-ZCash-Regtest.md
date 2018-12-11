## Installation

In order to run zcash regtest, you'll need `zcashd` and `zcash-cli`. You can get those by following this guide: https://zcash.readthedocs.io/en/latest/rtd_pages/user_guide.html#installation

I also suggest setting up an alias for running regtest commands, something like
```
alias zreg='zcash-cli -regtest -rpcuser=zcash_user -rpcpassword=zcash_password'
```

## Running regtest

Run the following to get the regtest daemon started (Refer to README if you're running )

```sh
zcashd -experimentalfeatures -developersapling -daemon -datadir=./.zcash
```

Confirm it's running by using `zcash-cli` to check something:

```sh
zcash-cli -regtest getnetworkinfo
```

You can stop it by running

```sh
ps aux | grep zcashd
# Grab the process id and then run
kill (pid)
```



## Mining blocks & getting funds

Blocks must be mined manually in regtest mode. You can do so by running

```
zcash-cli -regtest generate (num blocks)
```

This will generate blocks that reward you with the coinbase. You can run `z_gettotalbalance` after to confirm you now have money. It takes ~100 blocks before you start being able to access mining rewards.



## Reading logs

You can `tail -f .zcash/regtest/debug.log` if you want to monitor logs. Running zcashd with `debug=1` will add a lot more detail to the logging.



## Wiping regtest

If you want to start regtest over from scratch, just delete the whole regtest folder (`.zcash/regtest` if run using command in README) and start again.