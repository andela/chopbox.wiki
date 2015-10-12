# Travis Integration
The main repository is already set up on Travis so you don't need to do this. However, these notes are here for your reference should you wish to set up Travis in a future Laravel project.

## .travis.yml
The first step is to create a file `.travis.yml` file placed in the root of your repository. This file override some of the default settings that are assumed by Travis.

The main setting we need to override is the PHP version and we also have to specify the name of the language being used. As of the time of writing Travis assumed that your PHP project requires PHP version `5.3`. Laravel `5.1`, however, requires PHP version `5.5`. So in that .travis.yml you would need to write the following to specify the language being used and override the default assumption of the php version:

```
language: php

php:
  - 5.4
  - 5.5
  - 5.6
  - 7.0
  - hhvm
```

Save the file, commit and push.

## Travis
If you log in to your Travis account and navigate to add projects you should be able to find a list of repositories you contribute to. Select your repository and click on the build button.

This first build will probably fail due to the fact that Laravel was unable to find an `APP_KEY` environment variable. On the project settings page, you should see an entry called environment variables. Create `APP_KEY` and set it's value to anything that's 32 characters long. e.g xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.

Now you can go back to the failed build and click rebuild.

Done!