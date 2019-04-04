## IBM Cloud

### Introduction

IBM Cloud Catalog provides you with lots of services that can help to manage various aspects of
your IT requirements. However, a developer would be interested in a service or set of services that
shall expedite the process of configuring the IoT Application Development & deployment
environment.

1. Browse to [https://cloud.ibm.com/catalog](https://cloud.ibm.com/catalog) and examine the IBM Cloud catalog. Note that you
can also find Third Party services in the catalog.

2. Examine the categories on the left hand side of the screen.

A cloud application usually consists of one or more applications using several cloud services from
the catalog. The Starter Kits section within the IBM Cloud Catalog offers you with a set of ready to
use of one or more services, that are binded together with an Application of choice. In the scope of
this workshop we will use the Internet of Things Platform Starter kit.

### Create an IBMid on the IBM Cloud

1. Go to [https://cloud.ibm.com/login](https://cloud.ibm.com/login)

2. Click Create an IBM Cloud account

3. Follow the steps to create you IBMid

### Deploy Internet of Things Platform

1. Log into IBM Cloud [https://cloud.ibm.com/login](https://cloud.ibm.com/login) with your IBMid and access the Catalog.

2. Choose to click on the Internet of Things Platform Starter service. This can be found in the
“Starter Kits” section of the catalog.

3. Provide a unique App Name (e.g. My-initials-Workshop), which shall be the Host name for your
application, and keep the default values for Domain, Location, Organization and Space.

4. Keep the default plans for SDK for Node.js, Cloudant NoSQL DB and IoT Platform.

5. Click on Create, provided on the bottom-right corner of the screen, to go ahead and deploy the
Starter service.

6. The deployment process takes couple of minutes to complete.

7. Click the Hamburger-menu on the top left corner and select Resource list.

8. You should see your application with an Up & Running status (Green dot) along the IoT
Platform Service and the Cloudant database.
Note: if the application is not Starting or Running, start it manually using the three- dotsmenu on the right.

9. Click on the application name to open the information page on IBM Cloud. Examine the menus
on the left.

10. On the Overview page click on Visit App URL to browse to the Node-RED flow editor that you
use to create your application.

### The IoTP Starter sample application

1. Browse to your IBM Cloud dashboard (hamburger-menu on the top left corner and select
Dashboard).

2. Click on the application name to open the information page on IBM Cloud. Examine the
menus on the left.

3. On the Overview page click on Visit App URL to browse to the Node-RED flow editor that
you use to create your application.

4. As the Application launches, it prompts you to complete couple of steps: Secure the NodeRED Editor and optionally, allows you to Browse available nodes.

5. The last step in the configuration process summarizes your selections & choices. Click on
Finish to complete the Application configuration.

6. The Configuration choices made shall take couple of moments to be applied to your current
Application environment.

7. Post applying your Configuration settings, you are now good to start with your Node- RED
editor. Click on the Go to your Node-RED flow editor to launch the editor and get started
with your first flow.

### Devices in IBM Watson Iot Platform

1. Open a browser window and go to [https://cloud.ibm.com/login](https://cloud.ibm.com/login) and login to your account.

2. Go to the Dashboard by clicking on the top left so-called “Hamburger-icon” and selecting
“Dashboard”.

3. Within the Dashboard find the find the Internet of Things Platform service listed under
“Cloud Foundry Services”. The name will be different from the one in this screenshot. Click
on it to open the main page.

4. Observe the Welcome page click on Launch button to enter into the IBM Watson IoT
Platform organization space. The IoT organization is a space used for connecting and
managing devices to the IBM Watson IoT Platform, so that your applications can access
their live and historical data.

5. Observe the right top corner of the page, where you’ll find the six character Organization ID
that is created for you to identify your instance of the Watson IoT Platform service. Here
you can add, connect and manage your IoT devices.

#### Create Device Type

1. In the IBM Watson IoT Platform dashboard, click DEVICES menu.

2. Select the Device Types tab, then click on the Add Device Type button as shown below.

3. Observe that there are two options provided now, namely Device type and Gateway type.
As this recipe focuses on adding a device and not a gateway, select Device. (Gateways are
a specialized class of devices in the IBM Watson IoT Platform. Gateways are devices which
serve as access points to the IBM Watson IoT Platform for other devices. Gateway devices
can register new devices and can send and receive data on behalf of devices connected to
them. Refer to the documentation for more information about the Gateway)

4. Specify a name for the device type, use thermostat as this matches the sample Node- RED
flow that we examined earlier. Optionally add a description and click Next.
5. Observe that a template page is given where you can select and define one or more
attributes. All of these attributes are optional. They will be used as a template for new
devices that are assigned this device type. Attributes that you do not define may still be
edited individually later when you add the device. Define the selected attributes
Manufacturer and Model as shown below, then click Done.

#### Add Device in IBM Watson IoT Platform

1. In the IBM Watson IoT Platform dashboard choose the Devices menu on the left, click the
Browse tab and then Add Device button as shown below.

2. Choose the device type “thermostat” that we created in the last step. Enter a unique
device id, in our case use “LivingRoomThermo1”, which will distinguish your device from
all other devices that you might connect to the IoT (you can use 1 or something more
sophisticated like your devices MAC address), then click Next as shown below.
11

3. In the Device Information page you can enter more information about your device. Click
Next.

4. In the next page, you can either add your own authentication token, or allow the IBM
Watson IoT Platform to generate a token for you. The IBM Watson IoT Platform generated
token will be 18 characters long and will contain a mix of alphanumeric characters and
symbols. The token will be returned to you at the end of the registration process. In case if
you want to add your own token, enter the token as shown below, then click Next.

5. As shown below, you will be given a summary page to verify the details before adding the
device to IBM Watson IoT Platform. Verify and click Done.
6. At this step, the device is registered to your Organization and you will be provided with the
registration details as marked below. To get your device connected, you need to add the
credentials to your device. So make a note of them, especially of the token since this is the
last time that you’ll see it.

7. Click the browser’s Back button to get back to the main dashboard and observe that the
device is added in your Organization.