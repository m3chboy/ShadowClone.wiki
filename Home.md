Welcome to the ShadowClone wiki!

## Puredns bruteforce

```
python3 shadowclone.py -i subs.txt --no-split /root/wordlist/resolvers.txt -c "cat {INPUT} | /go/bin/puredns bruteforce tesla.com -r {NOSPLIT}"

```