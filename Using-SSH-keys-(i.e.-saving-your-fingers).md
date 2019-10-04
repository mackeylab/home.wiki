# What are SSH keys?

SSH is an authentication system. An SSH key is an access credential in the SSH protocol. Its function is similar to that of user names and passwords, but the keys are primarily used for automated processes and for implementing single sign-on without having to type in passwords. 

Functionally SSH keys resemble passwords. They grant access and control who can access what. You can use them to avoid typing in your password each time you access a cluster or push/pull from Github.

# How does it work?

It consists of a public & private keypair, where the private key is typically named something like `id_rsa` and the public key is `id_rsa.pub`. The private key stays on the system you're logging in *from* (your local computer, in this case), and the public key goes somewhere on the system you logging in *to* (the CfN cluster, in this case). SSH protocol matches them up and authenticates them. The gory details are below in the **Setting it up** section below.

# Setting it up

## Generate a key
1. Open Terminal.

2. Generate a new SSH key locally with `ssh-keygen -t rsa -b 4096`

This creates a new ssh key.

```Generating public/private rsa key pair.```

If you already have a local public/private keypair (for example, that you're using to authenticate to Github), you can use those, too. 

3. When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

`Enter a file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]`

4. At the prompt, hit Enter.

```
Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
```

Github has [good documentation](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) on ssh keys.

## Adding your key to the cluster


## Modifying your configuration file

# Using SSH Keys with Github

Instructions on how to use SSH keys to avoid typing your password each time you push to Github are [here](https://help.github.com/en/articles/connecting-to-github-with-ssh). 

You'll want to skip generating a new key, and simply use your existing `id_rsa.pub` on your local computer in `~/.ssh/id_rsa.pub` to connect to github. You will need to add Github as a host in your `~/.ssh/config` file, with the text below. You may also need to reconfigure your repos to work with SSH keys, that is, pointing them to `git@github.com:your_repo_name` instead of `https://github.com/your_repo_name`.

```Host github.com
  User username@gmail.com
  Hostname ssh.github.com
  Port 443
  IdentityFile ~/.ssh/id_rsa
```