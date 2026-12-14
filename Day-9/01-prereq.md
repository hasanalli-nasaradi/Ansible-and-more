# Setup EC2 Collection and Authentication

## Install boto3

```
pip install boto3
```

## Install AWS Collection

```
ansible-galaxy collection install amazon.aws
```

## Setup Vault 

1. Create a password for vault

```
openssl rand -base64 2048 > vault.pass
```

2. Add your AWS credentials using the below vault command

```
ansible-vault create group_vars/all/pass.yml --vault-password-file vault.pass
```

3. to create file with vault use below command

```
ansible-vault create <name of your file> --vault-passward-file vault.pass
```


4. to decrypt file use below

```
aansible-vault decrypt credentials.yml --vault-password-file vault.pass
```



5. to view file use below

```
ansible-vault view credentials.yml --vault-password-file .vault.pass
```

6. to edit file use below

```
ansible-vault edit credentials.yml --vault-password-file .vault.pass
```


5. to encrypt particular variable

```
ansible-vault encrypt_string foobar --vault-password-file ~/.vault.pass
```

6.you can directly set password to your vault using below command using CLI

```
ansible-vault create aws_credentials.yml

it will ask you to set password for your vault
```







