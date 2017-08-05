
### Creating SSH Keys
```sh
# Hit Enter when it asks for passphrase and location
ssh-keygen -t rsa -b 4096 -C "$(git config --global user.email)"
```