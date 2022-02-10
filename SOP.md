![](https://lh5.googleusercontent.com/9lZRnfm9ie8UFFB5T7Sjf3krm6W4hErIyqfnBRDLLenaYUetrNN6ggGpPoSl4wu76PbqF1OkQwyyWaiQHqiEXw7w7mhDzRlkxNgLiuSnUcQqXOEeZml_a5CYhoq3wx_bPLIDtqvC)

# Standard Operating Procedure  
## HubEngage/Github Repository Backup Process - V 1.0                                  


**SOP No: 1**

  
**SOP Title**: Backing up the Github repository code to AWS S3**


|                | **NAME**            | **TITLE** | **DATE**   |
| -------------- | ------------------- | --------- | ---------- |
| **Author**     | Harshavardhan Pawar | Tech Lead | 2022-02-10 |
| **Reviewer**   |                     |           |            |
| **Authoriser** |                     |           |            |

  


| **Effective Date:** | **10th Feb 2022** |
| ------------------- | ----------------- |
| **Review Date:**    |                   |

  


**PURPOSE**

This document (SOP) would act as a guide for anyone in the Hubengage organization, who wants to backup the Github repository for the DR plan. For disaster recovery, In case GitHub went down for a limited or unfined period, we should have a backup somewhere to restore the production released code and continue working normally.

This is the best practice followed in the IT industry and is in compliance with ISO-27001.

  


**SCOPE**

Scope of this SOP is to set up process on GitHub action for backing up the data on AWS S3

  
  


****

**DEFINITIONS**

_Github__:___



GitHub is a code hosting platform for version control and collaboration. It lets you and others work together on projects from anywhere.

  


**RESPONSIBILITIES**

Every repository in Hubengage should be backed up on AWS S3 for data recovery purpose.

  


**SPECIFIC PROCEDURE**

**_Creating S3 Bucket (This is one-time activity, no need to do it as already setupped)_**



1. Login to AWS Console and go to **AWS S3** service


2. Click create bucket

![](https://lh4.googleusercontent.com/Ropc_mcyJZE0xSI3VlZoW9TJ5oC1HoxW5WO5MT5KEfbChD2vNXwwFe17P4GKOQklrp1xp34oK_txqaqyCtT_q_S2ht_mKq9NrwBi27dYHcX61G-F5NCe1Vmhpc1gzmwaCZLaul-t)

3. Provide the Bucket name as**hub-github-backup**, leave everything else as the default setting


4. Click on **Create bucket**

  




**_Create IAM Policy to access S3 (This is one-time activity, no need to do it as already setupped)_**



1. Login to AWS Console and go to**AWS IAM** service.
2. Click on **Policies** on left side menu
3. Click on **Create Policy**button
4. Click on **JSON** tab
5. Set the appropriate permission to access s3 bucket as below

![](https://lh3.googleusercontent.com/pNLQO54gNlu_PxGFeB60JARz-y2BecqwAkefsyxRueyfDOwxpawQqG-uYo7xbm_atXjmPooWPpHsyzi8qc6PhmgHOXRxN3AJ1RToAk38SV1lBMHkGyNnQrUNL2bPaEn1f0Gj7lyB)

6. Click on **Next: Tags**
7. Click on **Next: Review**.
8. Give Name to policy**s3-backup-policy** and add description

![](https://lh6.googleusercontent.com/tH1VT0prv9goXY5LTWBgCKtgjwi0tEGdR4HvsEOXBeCLzTm3sUUv7eHBf8AuaL-_-OZ0jFoaWfJrh6o1Xpl7JDBDvPEgcXKHyM3uzd9sJSUbXIuPwLzucCqJtthdremi26FiJhsq)

9. Click on **Create Policy**

**_Create AWS IAM user to access the s3 (This is one-time activity, no need to do it as already setupped)_**

1. Login to AWS Console and go to **AWS IAM** service..
2. Click on **Add users**
3. Give User name as**s3-backup-user** and check box for **Access key - Programmatic access**

![](https://lh3.googleusercontent.com/XiVBIhyP2Y82oAH-AbNmQPI0HVhr1pR9HvE_azRXRHS7fiPC4f1i5RCZ-Cd53QsrQ4ajdKoTMWapFo1ybwKzydfP2TM6i48APiXF_p0n2f9EVL4WtaWQ3pm1D_pSVhy46_48CfuF)

4. Click on **Next: Permissions**
5. Go to **Attach existing policies directly** tab and Search for newly create policy in the above step **s3-backup-policy**

![](https://lh6.googleusercontent.com/lSltoXnUcx2nSdvnwAtch5pkDYJF6x4XJm23_9iyee7xjS3b_XjRR0zIbU2em6YjH2Vo825PaZdHbf2G0_6_HVD0emWm7727K-VTVUN_peNdbzpR_7rg0NyHN03dGsPwezCtVzlP)

6. Click on **Next: Tags**
7. Click on **Next: Review**
8. Click on **Create user**
9. Now go to the newly created user in IAM
10. Click on **Security Credentials** Tab
11. Under **Security Credentials**go to **Access keys** and click on **Create access key button**

![](https://lh6.googleusercontent.com/g2rpbfgntIW7orKbsrMvS78ERvBry3eoHud1VkQVugvWQ_R32QKLUrO49LD_lhrCgzt_AmyVfhROzW554C9JdE_oxQkqo3ZLHE_zRB7qBZm_6TpnlY1F6V7BgGdve6qEAW5vI_Fj)

12. Download the CSV which contains the **Access** and **Secret** keys (We need this Github action we are going to setup)

  


**_Setup the Github Action to backup code to S3-_**

1. Login to GitHub account and select the repository[hubengage/admin-api](https://github.com/hubengage/admin-api)
2. Go to **Actions**
3. Click on the **New workflow** button
4. Click on the link **set up a workflow yourself**

**![](https://lh5.googleusercontent.com/rJqLSzZj3OYzaXuvGkCTh3l-v-0qYsf1o8mW7ojwvzABck_XAUUhg5VM4N4E_CP1PDk-ADqriNCx2JFOhppw16cM7dABRItQrkvQAn2O_doP6iAHvXUHYpraSA8kp9JzDawQxify)**

5. Give a name to workflow **s3-backup.yml**
6. Added following content to the editor

```
name: Sync Api Code Repo

on:
  workflow_dispatch:
  push:
    branches:
    - master

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - uses: jakejarvis/s3-sync-action@master
      with:
        args: --follow-symlinks --delete
      env:
        AWS_S3_BUCKET: ${{ secrets.ORG_AWS_S3_GITHUB_BUCKET }}
        AWS_ACCESS_KEY_ID: ${{ secrets.ORG_AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.ORG_AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'us-east-1'   # optional: defaults to us-east-1
        DEST_DIR: 'admin-api' **# DEST_DIR** **needs to be replaced with respective repository**
```

![](https://lh3.googleusercontent.com/pKjyJV_gJRvGeLrL3kYO4Do6lqaUYYc_0n7sP3_aIQCjG-5zO4tYORiJ6lZIj_VMBKA7GNr4Jv3rrSZ3RozkK5MYxmkACvKoTC_BSekKLQ-H-K_ZyISiIvGsrlegx_XEMJ68yzM4)

  


7. Change **DEST_DIR** needs to be replaced with respective repository
8. Click on **Start commit**

![](https://lh4.googleusercontent.com/fGUNxTPUgVDVbDvn47U3WNd9ZjK7PqPxHZYsZnC_LKtc4-jmqSrsKiyqMv5jiwhw4Szeuihyr7aOWVRw_4t-sbiwTYJXX84G9PYJ4McX6ixXxXnGg0_xL-UjwDTVa4FeImji-Tku)

9. That's all.

**INTERNAL AND EXTERNAL REFERENCES**

This section is used to list all controlled internal references (e.g. SOPs) and external references referred to within the text of the SOP only.

_Internal References_

<https://github.com/hubengage>

<https://github.com/hubengage/admin-api>

<https://console.aws.amazon.com/console/home?region=us-east-1>

  
  


_External References_

****

**CHANGE HISTORY**

Where the SOP is the initial version:

- SOP No: V1.0
- Effective Date: Significant Changes: State, “Initial version” or “new SOP”
- Previous SOP no.: State “NA”.

Where replacing a previous SOP:

- SOP No: State “NA”.
- Effective Date: Record effective date of the SOP or “see page 1”
- Significant Changes: State “NA”.
- Previous SOP no.: State “NA”.

  
  


| SOP No | Effective Date | Significant Changes | Previous SOP |
| ------ | -------------- | ------------------- | ------------ |
| 1      | 10/02/2022     | Initial Version     | N/A          |

  
  
