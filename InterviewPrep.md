# Protecting AWS Root User:
1. Use MFA (multi-factor authentication)
2. Use IAM user instead of root user

# Best Practices working with Root user:
1. Strong Password
2. Don't share password or access keys with anyone.
3. Disable or delete access keys
4. Do not use root user for admin tasks

Different types of users in AWS:
1. Account owner (root user): the user who created AWS account has full access
2. AWS IAM Identity Center users: users managed in AWS IAM Identity center
3. Federated users: Users from external identity providers who are granted temporary access to AWS through federation.
4. IAM users: Individual users created within AWS IAM.

Users have either long term or temp credentials. Root and IAM users have longterm credentials.


