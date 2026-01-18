# Setting Up AWS for Nar

Don't worry if you've never used AWS before — this guide walks you through everything step by step.

**What we're doing:** Creating an AWS account and giving Nar permission to deploy your app.

**Time:** About 10 minutes

---

## What You'll Need

- An email address (for AWS account)
- A credit/debit card (AWS requires this, but we'll stay in the free tier)
- Mac or Linux

---

## Step 1: Create Your AWS Account

Already have an AWS account? [Skip to Step 2](#step-2-create-a-user-for-nar)

1. Go to [aws.amazon.com](https://aws.amazon.com)
2. Click **Create an AWS Account**
3. Follow the signup process:
   - Enter your email and choose a password
   - Add your payment method (you won't be charged for free tier usage)
   - Verify your phone number
   - Choose the **Basic (Free)** support plan

You now have an AWS account!

---

## Step 2: Create a User for Nar

Think of this like creating a "key" that lets Nar access your AWS account.

1. Sign in to [AWS Console](https://console.aws.amazon.com)
2. In the search bar at the top, type **IAM** and click on it
3. Click **Users** in the left menu
4. Click the **Create user** button
5. For username, type: `nar-deployer`
6. Click **Next**
7. Select **Attach policies directly**
8. Don't select anything yet — click **Next**
9. Click **Create user**

---

## Step 3: Give the User Permissions

Now we need to give this user permission to create things in your AWS account.

1. Click on your new user **nar-deployer**
2. Click the **Permissions** tab
3. Click **Add permissions** → **Create inline policy**
4. Click the **JSON** tab (important!)
5. Delete everything in the box and paste this:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "NarIamBootstrap",
            "Effect": "Allow",
            "Action": [
                "iam:AttachRolePolicy",
                "iam:CreatePolicy",
                "iam:CreateRole",
                "iam:DeleteAccessKey",
                "iam:DeletePolicy",
                "iam:DeleteRole",
                "iam:DeleteRolePolicy",
                "iam:DeleteUser",
                "iam:DeleteUserPolicy",
                "iam:DetachRolePolicy",
                "iam:DetachUserPolicy",
                "iam:GetPolicy",
                "iam:GetRole",
                "iam:ListAccessKeys",
                "iam:ListAttachedRolePolicies",
                "iam:ListAttachedUserPolicies",
                "iam:ListPolicies",
                "iam:ListRolePolicies",
                "iam:ListRoles",
                "iam:ListUserPolicies",
                "iam:ListUsers",
                "iam:PutRolePolicy",
                "iam:PutUserPolicy",
                "iam:UpdateAssumeRolePolicy"
            ],
            "Resource": "*"
        }
    ]
}
```

6. Click **Next**
7. Name it: `nar_iam_bootstrap`
8. Click **Create policy**

---

## Step 4: Get Your Access Keys

Access keys are like a username/password that Nar uses to connect.

1. Still on the **nar-deployer** user page, click **Security credentials**
2. Scroll down to **Access keys**
3. Click **Create access key**
4. Select **Command Line Interface (CLI)**
5. Check the confirmation checkbox at the bottom
6. Click **Next**, then **Create access key**

**Important:** You'll see two values:
- **Access key ID** (starts with `AKIA...`)
- **Secret access key** (a long string)

**Copy both of these somewhere safe!** You won't be able to see the secret again.

---

## Step 5: Save Keys on Your Computer

Open Terminal and run:

```bash
mkdir -p ~/.aws
```

Create the config file:
```bash
cat > ~/.aws/config << 'EOF'
[default]
region = us-east-1
EOF
```

Create the credentials file (replace with YOUR keys):
```bash
cat > ~/.aws/credentials << 'EOF'
[default]
aws_access_key_id = PASTE_YOUR_ACCESS_KEY_HERE
aws_secret_access_key = PASTE_YOUR_SECRET_KEY_HERE
EOF
```

---

## Step 6: Done!

Nar uses the `default` AWS profile by default. Your credentials are ready — just run Nar!

---

## Using a Different Profile Name

If you already use AWS for other things and want to keep Nar separate, you can use a custom profile name like `myprofile`:

**1. Update your `~/.aws/config`:**
```ini
[default]
region = us-east-1

[profile myprofile]
region = us-east-1
```

**2. Update your `~/.aws/credentials`:**
```ini
[default]
aws_access_key_id = YOUR_OTHER_KEY
aws_secret_access_key = YOUR_OTHER_SECRET

[myprofile]
aws_access_key_id = PASTE_YOUR_NAR_ACCESS_KEY_HERE
aws_secret_access_key = PASTE_YOUR_NAR_SECRET_KEY_HERE
```

**3. Tell Nar to use your profile:**

In Nar, open `awsProfile.json` and change:
```json
{
    "profile": "myprofile"
}
```

Now Nar will use `myprofile` instead of `default`.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Unable to locate credentials" | Check that `~/.aws/credentials` exists and has the right format |
| "AccessDenied" when running init | Make sure you added the `nar_iam_bootstrap` policy in Step 3 |
| "InvalidClientTokenId" | Your access key ID is wrong — create new access keys in AWS |
| "The security token included in the request is expired" | Your secret access key is wrong — create new access keys in AWS |
