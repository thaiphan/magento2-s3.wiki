These are the recommended instructions on how to your Magento 2 instance to sync images to S3 using my extension.

**Note:** Please make sure to back up your media files before you run these instructions! You never know what might happen!

# Installation

You need to install this extension using Composer.

    cd /path/to/magento2/
    composer require thaiphan/magento2-s3

You then need to register the module as enabled in Magento 2.

    php bin/magento module:enable Thai_S3
    php bin/magento setup:upgrade

# Configuration

## Step 1: Configure Magento to use your S3 bucket

    php bin/magento s3:config:set \
        --access-key-id=XXXXXXX \
        --secret-key=XXXXXXX \
        --bucket=XXXXXXX \
        --region=XXXXXXX

## Step 2: Upload all pre-existing images to your S3 bucket

    php bin/magento s3:storage:export

## Step 3: Enable S3 integration for your Magento instance

    php bin/magento s3:storage:enable

## Step 4: Add base URL (optional)
go to `Stores > Configuration > Catalog > Web > Base URLs > Base URL for User Media Files` and add your S3 url, e.g. `https://s3.eu-central-1.amazonaws.com/bucket-name/`. Note the trailing `/`! 

Repeat this step for `Stores > Configuration > Catalog > Web > Base URLs (Secure) > Secure Base URL for User Media Files`
