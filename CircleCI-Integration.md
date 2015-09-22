# Circle CI Integration
The main repository is already set up on CircleCI so you don't need to do this. However these notes are here for your reference should you wish to set up CircleCI in a future Laravel project.

## circle.yml
The first step is to create a file `circle.yml` file placed in the root of your repository. This file override some of the default settings that are assumed by CircleCI.

The main setting we need to override is the PHP version. As of the time of writing CircleCI assumed that your PHP project requires PHP version `5.3`. Laravel `5.1`, however, requires PHP version `5.5`. So in that circle.yml you would need to write the following to override the default assumption:

```
machine:
  php:
    version: 5.5.11
```


save the file, commit and push.