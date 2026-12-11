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
add access & secret key to vault file
```

3. Run the playbook to create EC2 instance

```
ansible-playbook -i inventry.ini variable-playmbook.yml --vault-password-file ~/.vault.pass

```
```
ansible-playbook -i inventry.ini variable-playmbook.yml --vault-password-file ~/.vault.pass -e type=32
.small

```











