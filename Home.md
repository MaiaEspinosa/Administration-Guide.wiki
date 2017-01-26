# **DSI Administrator Guide**

### Introduction
* Platform overview
* pre-installation
* Installation & configuration
* Platform validation
* Administrations duties
* Platform and performance troubleshooting

### Prerequisite Knowledge
* TCPIP networking
* Database and SQL operations
* Logic processing
* Enterprise back office systems and ERPs

## **Mobile Applications Development Platform**

With its flexible integrated development environment, or IDE, the DSI Platform allows you to develop high impact, database-driven application that can run on a variety of mobile devices.

The applications can be built to operate in multiple modes, On-Network within the four walls of a warehouse or distribution center, or Off-Network, as standalone database-driven mobile applications outside the four walls, in the field.

With these applications, workers can connect to the server to bring down a set of business data to their mobile devices, work with this data, and then reconnect to the server to synchronize data.

The system tracks changes from host data to Platform data repository and finally to individual device databases. Smart replication tracks only relevant records to eliminate unnecessary traffic.

## **On-Network applications**

On-Network applications are designed to operate while the device is in a connected state, meaning it uses data form the enterprise or back office data souces. these are primarily used in manufacturing and distribution environments where network connectivity is not an issue.

## **Off-Network Applications**

Off-Network applications are design to operate while the device is not in a connected state.
these applications use data that is replicated locally to the device via DSI _Platform Replication_. Off-Network applications are primarily used in field environments, for example, proof of delivery or field inventory.

## **Integrated middleware server**

We consider the DSI _Application Server_ the information bridge between mobile devices and enterprise or back office systems. It streamlines common business processes by allowing end users to complete transactions at the point of activity. The system contains components that operate at all three layers of the client server computing model.

DSI builds and maintains integration interfaces that are installed in the back office or ERP system. The _Application Server_ acts as the traffic cop between the mobile client device and the back off system. Finally, DSI builds and maintains a mobile client application that turns on a variety of mobile devices and servers as a container for executing application logic built within in DSI _Application Studio_.

The heart of the DSI Platform is the DSI _Application Server_ which serves two purposes:

* Primarily, to act as a server to the mobile devices, also known as _Mobile Client™_ devices. There are two primary client types supported, _Full Client (Device Mobile Client™)_. Support for HTML5 will be available in a future release.

* Secondarily, the _Application Server_ acts as a client to the ERP or back office system to the Platform is interfacing whit. Information is collected by the mobile device(_Mobile Client™_) and is sent directly to the DSI _Application Server_. This is known as a device request. The DSI _Application Server_ interprets the device request, logs it, formats it and passes it to the ERP or back office system for processing.

## **User Interfaces**

The DSI Platform main user interface in web-based and better known as the DSI _Platform Manager_. User interaction is conducted through a supported web browser and no deployment of software is required for Platform administration and development.

Mobile device and users, on the other hand, utilize the DSI _Mobile Client™_ as the user interface. There are many types of _Mobile Client™_ including _Mobile Client™_ PC, iOS, Android, _Device Mobile Client™_, _Mobile Client™ Web_ and the use of a Telnet emulator to access _Mobile Client™_ via Telnet. Windows Phone and HTML5 will be available in a future.
