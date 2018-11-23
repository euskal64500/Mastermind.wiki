# Setting up your Android development and testing environment

## Install Java JDK
[Java JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html)

## Install Android SDK
[Android studio](https://developer.android.com/studio/)

## Set up the following environment variables
Replace the paths below with those of your Java JDK and Android SDK installations

```bash
export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk-11.0.1.jdk/Contents/Home"
export ANDROID_HOME="/Users/origaut/Library/Android/sdk"
export PATH="{$PATH}:$JAVA_HOME/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$ANDROID_HOME/tools:$ANDROID_HOME/tools/bin"
```


