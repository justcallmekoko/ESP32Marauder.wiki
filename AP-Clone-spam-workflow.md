# AP Clone spam workflow

## Display workflow

Use the guided steps on [AP Clone Spam](ap-clone-spam): select APs inside the attack, review the complete scope, then choose **Start Attack**.

## CLI workflow

1. Collect APs with `sniffbeacon`, then stop with `stopscan`.
2. Display APs with `list -a`.
3. Select the authorized AP indices with `select -a 0,1,2`.
4. Confirm with `list -a`.
5. Run `attack -t beacon -a`.

The old `scanap` command is not present in v1.20.

### References

- [sniffbeacon](sniffbeacon)
- [list](list)
- [select](select)
- [attack](attack)
