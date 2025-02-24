# Using AWS Management Console

    Sign in to AWS Console
        Log in to the AWS Management Console as an IAM user with sufficient privileges or as the root user.
        Open the IAM (Identity and Access Management) Dashboard: [AWS IAM Console](https://console.aws.amazon.com/iam/).

    Navigate to Users
        In the IAM Console, click on Users from the left navigation panel.
        Select your IAM user from the list.

    Attach AdministratorAccess Policy
        Click the Add permissions button.
        Choose Attach policies directly.
        Search for AdministratorAccess.
        Check the box for AdministratorAccess.
        Click Next and then Add permissions.

    Verify Permissions
        Go back to the IAM Users list.
        Click on your IAM user and verify that AdministratorAccess appears under the Permissions policies tab.

### List All S3 Buckets 
```
aws s3 ls
2024-11-10 12:40:37 vivek-demo-s3-bucket
2024-11-10 12:40:37 vivek-s3-bucket-origin-v1
2024-05-02 16:08:27 vivek-s3-bucket-replica-v2
```

### Delete a S3 Bucket 
```
$ aws s3 rb s3://vivek-s3-bucket-origin-v1 --force  
remove_bucket: vivek-s3-bucket-origin-v1
$ aws s3 rb s3://vivek-s3-bucket-replica-v2 --force   
remove_bucket: vivek-s3-bucket-replica-v2
```

### Delete a non-empty Bucket 
```
aws s3 rb s3://vivek-demo-s3-bucket --force 
remove_bucket failed: s3://vivek-demo-s3-bucket An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty. You must delete all versions in the bucket.
```

#### Empty the Bucket before deleting 
##### List Objects and version inside a S3 bucket
```
aws s3api list-object-versions --bucket vivek-demo-s3-bucket 
{
    "DeleteMarkers": [
        {
            "Owner": {
                "ID": "8210690eaadc93efaff02317686feafe47320ba73dcc989177527fe7752c6ef9"
            },
            "Key": "beach.jpg",
            "VersionId": "UsPwrt3jhpJe9vlt5YBDHxzhQKrToyzV",
            "IsLatest": true,
            "LastModified": "2025-02-24T14:08:50+00:00"
        },
        {
            "Owner": {
                "ID": "8210690eaadc93efaff02317686feafe47320ba73dcc989177527fe7752c6ef9"
            },
            "Key": "coffee.jpg",
            "VersionId": "xCyqqpsNbZfhpx_VjwxHwbMDt0Gq37.W",
            "IsLatest": true,
            "LastModified": "2025-02-24T14:08:50+00:00"
        },
        {
            "Owner": {
                "ID": "8210690eaadc93efaff02317686feafe47320ba73dcc989177527fe7752c6ef9"
            },
            "Key": "index.html",
            "VersionId": "9HOBz8wF6xRgj9Gzkg0atMF2_bNUbSXL",
            "IsLatest": true,
            "LastModified": "2025-02-24T14:08:50+00:00"
        }
    ]
}
```

##### Deleting List of Objects in a S3 bucket
```
aws s3api delete-objects --bucket vivek-demo-s3-bucket --delete '{
    "Objects": [
        {"Key": "beach.jpg", "VersionId": "UsPwrt3jhpJe9vlt5YBDHxzhQKrToyzV"},
        {"Key": "coffee.jpg", "VersionId": "xCyqqpsNbZfhpx_VjwxHwbMDt0Gq37.W"},
        {"Key": "index.html", "VersionId": "9HOBz8wF6xRgj9Gzkg0atMF2_bNUbSXL"}
    ]
}'
{
    "Deleted": [
        {
            "Key": "beach.jpg",
            "VersionId": "UsPwrt3jhpJe9vlt5YBDHxzhQKrToyzV",
            "DeleteMarker": true,
            "DeleteMarkerVersionId": "UsPwrt3jhpJe9vlt5YBDHxzhQKrToyzV"
        },
        {
            "Key": "index.html",
            "VersionId": "9HOBz8wF6xRgj9Gzkg0atMF2_bNUbSXL",
            "DeleteMarker": true,
            "DeleteMarkerVersionId": "9HOBz8wF6xRgj9Gzkg0atMF2_bNUbSXL"
        },
        {
            "Key": "coffee.jpg",
            "VersionId": "xCyqqpsNbZfhpx_VjwxHwbMDt0Gq37.W",
            "DeleteMarker": true,
            "DeleteMarkerVersionId": "xCyqqpsNbZfhpx_VjwxHwbMDt0Gq37.W"
        }
    ]
}
```
### Creating a Bucket in S3
```
$ aws s3 mb s3://big-data-bucket-02 --region eu-west-2 
make_bucket: big-data-bucket-02
$ aws s3 ls 
2025-02-24 14:34:14 big-data-bucket-02
```
### Copy files into the bucket
```
aws s3 cp reducer.py s3://big-data-bucket-02/   
upload: ./reducer.py to s3://big-data-bucket-02/reducer.py   

aws s3 cp mapper.py s3://big-data-bucket-02/    
upload: ./mapper.py to s3://big-data-bucket-02/mapper.py 

aws s3 cp input.txt s3://big-data-bucket-02/input/
upload: ./input.txt to s3://big-data-bucket-02/input/input.txt 
```

### List Bucket Content 
```
aws s3 ls s3://big-data-bucket-02/input/
2025-02-24 14:39:01         40 input.txt
```
### List Roles 
```
aws iam list-roles | grep EMR
"RoleName": "AWSServiceRoleForEMRCleanup",
"Arn": "arn:aws:iam::402691950139:role/aws-service-role/elasticmapreduce.amazonaws.com/AWSServiceRoleForEMRCleanup",
"RoleName": "EMR_AutoScaling_DefaultRole",
"Arn": "arn:aws:iam::402691950139:role/EMR_AutoScaling_DefaultRole",
"RoleName": "EMR_DefaultRole",
"Arn": "arn:aws:iam::402691950139:role/EMR_DefaultRole",
"RoleName": "EMR_EC2_DefaultRole",
"Arn": "arn:aws:iam::402691950139:role/EMR_EC2_DefaultRole",
```
## Create EMR_DefaultRole (EMR Service Role)
### Create the Role
```
aws iam create-role --role-name EMR_DefaultRole \
    --assume-role-policy-document '{
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Principal": {
                    "Service": "elasticmapreduce.amazonaws.com"
                },
                "Action": "sts:AssumeRole"
            }
        ]
    }'
{
    "Role": {
        "Path": "/",
        "RoleName": "EMR_DefaultRole",
        "RoleId": "AROAV3QSPQY5W4HK6ACXP",
        "Arn": "arn:aws:iam::402691950139:role/EMR_DefaultRole",
        "CreateDate": "2025-02-24T15:04:59+00:00",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "elasticmapreduce.amazonaws.com"
                    },
                    "Action": "sts:AssumeRole"
                }
            ]
        }
    }
}
```
### Attach Required Policy
```
aws iam attach-role-policy --role-name EMR_DefaultRole \
    --policy-arn arn:aws:iam::aws:policy/service-role/AmazonElasticMapReduceRole
```
### Create an Instance Profile
An instance profile is needed to associate the role with EC2 instances.  
```
aws iam create-instance-profile --instance-profile-name EMR_EC2_DefaultRole
{
    "InstanceProfile": {
        "Path": "/",
        "InstanceProfileName": "EMR_EC2_DefaultRole",
        "InstanceProfileId": "AIPAV3QSPQY5TCCGZEZPG",
        "Arn": "arn:aws:iam::402691950139:instance-profile/EMR_EC2_DefaultRole",
        "CreateDate": "2025-02-24T15:08:13+00:00",
        "Roles": []
    }
}
```
### Add Role to the Instance Profile
```
aws iam add-role-to-instance-profile --instance-profile-name EMR_EC2_DefaultRole --role-name EMR_EC2_DefaultRole
```

### Listing all the clusters
```
aws emr list-instances --cluster-id $CLUSTER_ID --query "Instances[*].{ID:Ec2InstanceId, Type:InstanceType, State:Status.State, Group:InstanceGroupId}" --output table
---------------------------------------------------------------------
|                           ListInstances                           |
+-------------------+-----------------------+----------+------------+
|       Group       |          ID           |  State   |   Type     |
+-------------------+-----------------------+----------+------------+
|  ig-3P8VCU1IU0MKH |  i-088353309bf785ef5  |  RUNNING |  m5.xlarge |
|  ig-3P8VCU1IU0MKH |  i-00aea65da6ca457cb  |  RUNNING |  m5.xlarge |
|  ig-2DFPEU7KDOU6T |  i-0db1e77a0ecccd121  |  RUNNING |  m5.xlarge |
+-------------------+-----------------------+----------+------------+
```
### Terminate All the Clusters
```
aws emr terminate-clusters --cluster-ids $CLUSTER_ID
```
### Check the Cluster Status 
```
aws emr describe-cluster --cluster-id $CLUSTER_ID | grep -i "State"
            "State": "TERMINATED",
            "StateChangeReason": {
                    "State": "TERMINATED",
                    "StateChangeReason": {
                    "State": "TERMINATED",
                    "StateChangeReason": {
```
### List all the clusters 
```
aws emr list-instances --cluster-id $CLUSTER_ID --query "Instances[*].{ID:Ec2InstanceId, Type:InstanceType, State:Status.State, Group:InstanceGroupId}" --output table
------------------------------------------------------------------------
|                             ListInstances                            |
+-------------------+-----------------------+-------------+------------+
|       Group       |          ID           |    State    |   Type     |
+-------------------+-----------------------+-------------+------------+
|  ig-3P8VCU1IU0MKH |  i-088353309bf785ef5  |  TERMINATED |  m5.xlarge |
|  ig-3P8VCU1IU0MKH |  i-00aea65da6ca457cb  |  TERMINATED |  m5.xlarge |
|  ig-2DFPEU7KDOU6T |  i-0db1e77a0ecccd121  |  TERMINATED |  m5.xlarge |
+-------------------+-----------------------+-------------+------------+
```
### Detach Policies from Roles
```
### Delete all objects and their versions inside the bucket
```
aws s3 rm s3://big-data-bucket-02 --recursive
```
