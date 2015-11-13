Just use [the official guide](https://help.github.com/articles/generating-ssh-keys/) - but **all important**: save to keychain to retain the authorised ssh-agent across sessions

```
ssh-add -k ~/.ssh/id_rsa
```

(I think Mac may be capital `-K`?)