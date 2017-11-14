Contents
--------

[Mac](#mac)

[Windows](#windows)

[Linux](#linux)

--------------------------------


### Mac

- Open Terminal.

- Paste the text below, substituting in your email address.

```
ssh-keygen -t rsa -b 4096 -C "your_email@covisint.com"
```

This creates a new ssh key, using the provided email as a label.

```
Generating public/private rsa key pair.
```

- When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

```
Enter a file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
```

- At the prompt, press Enter twice. This generates an SSH key without a passphrase.

```
Enter passphrase (empty for no passphrase): [Press enter]
Enter same passphrase again: [Press enter]
```

- **OPTIONAL**: At the prompt, type a secure passphrase. For more information, see "Working with SSH key passphrases".

```
Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
```

---------------------

### Windows

- Open Git Bash (Click [here](https://git-scm.com/download/win) if you don't have it installed already).

- Paste the text below, substituting in your email address.

```
ssh-keygen -t rsa -b 4096 -C "your_email@covisint.com"
```

This creates a new ssh key, using the provided email as a label.

```
Generating public/private rsa key pair.
```

- When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

```
Enter a file in which to save the key (/c/Users/you/.ssh/id_rsa): [Press enter]
```

- At the prompt, press Enter twice. This generates an SSH key without a passphrase.

```
Enter passphrase (empty for no passphrase): [Press enter]
Enter same passphrase again: [Press enter]
```

- **OPTIONAL**: At the prompt, type a secure passphrase. For more information, see "Working with SSH key passphrases".

```
Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
```

---------------------

### Linux

- Open Terminal.

- Paste the text below, substituting in your email address.

```
ssh-keygen -t rsa -b 4096 -C "your_email@covisint.com"
```

This creates a new ssh key, using the provided email as a label.

```
Generating public/private rsa key pair.
```

- When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

```
Enter a file in which to save the key (/home/you/.ssh/id_rsa): [Press enter]
```

- At the prompt, press Enter twice. This generates an SSH key without a passphrase.

```
Enter passphrase (empty for no passphrase): [Press enter]
Enter same passphrase again: [Press enter]
```

- **OPTIONAL**: At the prompt, type a secure passphrase. For more information, see "Working with SSH key passphrases".

```
Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
```