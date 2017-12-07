# Overview
One of the original objectives in the project proposal was to put this application on both the Windows Store and the Play Store. This page will document the steps taken to achieve this.

# Prepare the application
The application must be prepared for both stores. The steps required to prepare both the UWP and Android applications for their respective stores are given below.

### Android
1. Replace the default Xamarin Icon
2. Version the application  
Set the application number and name in the Android manifest section of project Properties.
3. Shrink the APK
  * Linking in the Android Options section of the project Properties
    * None – This turns off the linker.
    * SDK Assemblies Only – This will only link the assemblies that are required by Xamarin.Android.
    * Sdk and User Assemblies – This will link all assemblies that are required by the application, and not just the ones required by Xamarin.Android.
  * Proguard
4. Protect the application  
  * Disable debugging by adding the following to the `AssemblyInfo.cs` file.  
    ```
    #if DEBUG
    [assembly: Application(Debuggable=true)]
    #else
    [assembly: Application(Debuggable=false)]
    #endif
    ```
5. Compile - Build > Rebuild Solution
6. Archive for publishing
  * Right-click the project in Solution Explorer and select the Archive... option 

### UWP
1. Test the application using the [Windows App Certification Kit](https://developer.microsoft.com/en-us/windows/develop/app-certification-kit)

# Certification
Once the apps are prepared we can submit them for certification.

### UWP
1. Login to the [Windows Dev Center](https://developer.microsoft.com/).
2. Navigate to the dashboard and create a new application.
3. Reserve the name of the application.
4. Click on the "Start your submission" option.
5. From here you will need to fill out a number of categories in order to submit the application for certification. These include the following:  
  * Pricing and availability
  * Properties
  * Age ratings
  * Packages
  * Store listings
  * Notes for certification

# Conclusion
I found that there is considerable more effort required to certify and publish a cross-platform app. Each platform introduced different problems and had different requirements that needed to be met.

### References
+ [Preparing an application for release](https://developer.xamarin.com/guides/android/deployment,_testing,_and_metrics/publishing_an_application/part_1_-_preparing_an_application_for_release/)