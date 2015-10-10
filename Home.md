To SSH into OpenShift:  

    rhc ssh oakbot
    cd app-root/data

To install the OpenShift command-line tools

    sudo gem install rhc
    rhc setup

To create the Android Javadoc ZIP:

1. git clone --depth=1 https://github.com/android/platform_frameworks_base.git
1. java -jar oakbot-doclet.jar  
   Enter Maven ID or path to source ZIP/JAR/folder: /home/michael/platform_frameworks_base/core/java  
   Library name: android  
   Library version: 5  
   Library's base javadoc URL (optional): http://developer.android.com/reference/  
   Library's javadoc URL pattern (optional): {baseUrl}{full /}.html  
   Library's website (optional): http://developer.android.com/
