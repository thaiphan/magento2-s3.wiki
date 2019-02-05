These are instructions on how to remove this extension.

**Note:** Please make sure to back up your media files before you run these instructions! You never know what might happen!

## Step 1: Download all images from your S3 bucket back onto the local filesystem

You will need to manually download your images back onto the local filesystem.

This extension currently doesn't allow you to import your images from S3 back onto your filesystem. Feel free to [create a pull request](https://github.com/thaiphan/magento2-s3/pulls) if you want to contribute.

## Step 2: Disable S3 integration

The following command will re-enable your local filesystem to use for your Magento instance's file backend storage

    php bin/magento s3:storage:disable