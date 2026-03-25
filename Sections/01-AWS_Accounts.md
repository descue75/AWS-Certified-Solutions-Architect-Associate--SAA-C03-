# AWS Accounts

## Root User

- Only used for intial account setup

## IAM

### Basics

- No cost
- Global service
- Allow or Deny its identities on its AWS account
- No direct control on external accounts or users
- Identity federation and MFA (Multi-Factor Authentication)

#### Components

- ID Provider (IDP)
- Authenticate
- Authorize

#### Access Keys
- An IAM user can have two access keys
- Can be created, deleted, made inactive or made active
- Consists of an **Access Key ID** and a **Secret Access Key**
- **Secret Access Key** is only given when Access Key is first created
- Second set is for Access Key rotation
- Not recommended for root user

## AWS CLI v2
```
aws configure --profile iamadmin-production
```
Enter access key and secret access key and closest region (us-west-2)
```
aws s3 ls --profile iamadmin-production
```