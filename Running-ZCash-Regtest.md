## Installation

In order to run zcash regtest, you'll need `zcashd` and `zcash-cli`. You can get those by following this guide: https://zcash.readthedocs.io/en/latest/rtd_pages/user_guide.html#installation

## Running regtest

Run the following to get the regtest daemon started

```sh
zcashd -regtest -daemon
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

This will generate blocks that reward you with the coinbase. You can run `z_gettotalbalance` after to confirm you now have money.

## Wiping regtest

If you want to start regtest over from scratch, just delete the whole regtest folder (Typically `/Users/{your-username}/Library/Application Support/Zcash/regtest`.) If you can't find it, try running `zcashd -regtest` again and it'll tell you it can't get a lock on where regtest is already running.