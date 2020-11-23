## GitHub

Just use [the official guide](https://help.github.com/articles/generating-ssh-keys/) - but **all important**: save to keychain to retain the authorised ssh-agent across sessions

```
ssh-add -k ~/.ssh/id_rsa
```

(I think Mac may be capital `-K`?)

---

## GitLab

In 2020 I moved to GitLab for site generation, where SSH keys are
ED25519 not RSA ("more secure and performant")

- Docs: [GitLab and SSH keys](https://docs.gitlab.com/ee/ssh/)
- Guide: [Create and add your SSH key pair](https://docs.gitlab.com/ee/gitlab-basics/create-your-ssh-keys.html)
  - Docs: [Generating a new SSH key pair](https://docs.gitlab.com/ee/ssh/#generating-a-new-ssh-key-pair)
