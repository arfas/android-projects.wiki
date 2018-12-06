# **ANDROID ARCHITECTURE**
Android Architecture in layman terms means the components associated to run an Android device. It is divided into five sections and four layers. The below diagram will give you a clear demonstration of different android architecture stages:

![](https://drive.google.com/open?id=1WOWwW_fUvSFcp0KHjSHoTAegaotl6m0S)

## The Kernel layer:
This layer is responsible for storing all the drivers like camera driver, Display driver, Bluetooth driver, Flash memory drivers driver etc.
## Libraries:
The next layer are the libraries .Most of these are open source some of the most useful libraries are SQLite database which is useful to store data. SSL for internet security.
Some of the important android libraries are explained below:
* Android. Content: Allows content access between applications and application components.
* Android.os :Provides  applications access to standard operating system system.
* Android.opengl :interface to openGL graphics rendering.
* Android.text: Used to manipulate text on a device running android.
* Android.widget: A collection of buttons ,labels ,list views ,layout managers, radio buttons and many more.
* Android.webkit: It is intended to allow web browsing into applications.
## Application Frame work:
It is the third layer in the architecture. It is responsible for higher level services capability to the applications in the form of java classes.
 * Activity Manager: It controls all aspects of application life style
 * Resource Manager:It is responsible for strings ,color settings and user interface
 * Notification Manager: Allows the developers to display notifications to the users
 * Content Providers: Allows applications to share data without external apps
 * View System: Set of Views  to create application UI
## Application Layer:
This is the final layer in the architecture. Every application which you see in your android phone is located in his layer. From clock to games and from contacts to social networking apps all are included in this layer.

