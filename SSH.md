# SSH Overview

SSH keys are a matching set of cryptographic keys which can be used for authentication. Each set contains a public and a private key. The public key can be shared freely without concern, while the private key must be vigilantly guarded and never exposed to anyone.

# Get Started

To generate a SSH Key just type in the terminal the following command:

```sh
ssh-keygen -t rsa -b 2048
```

`t = The type of key to be created` also see: [SSH Types](#)
`b = The number of bites to be generated in the key`

This will generate a public and a private key files in ~/.ssh folder.

Go to the folder ~/.ssh and use chmod as follows:

```sh
cd ~/.ssh && chmod 600 *
```

Copy the content of the public key **.pub**.

```sh
cd ~/.ssh && cat id_rsa.pub
```

Then go to the vlogsphere SSH key and paste it.

1. intra > settings > SSH key > New SSH Key

2. paste the public key in the white box and submit.

Now we are able to clone any project avaliable for us as we want.

```sh
git clone <git-vlogsphere-link> libft
```

If you want to have acess in more than one computer you can just copy the private key and then paste it in ~/.ssh folder of the new computer.

```sh
cd ~/.ssh && cat id_rsa
```
And then chmod as follow:

```sh
chmod 600 *
```