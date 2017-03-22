# Getting Started Guide

A Client Library for WebCrm

WebCrm.Client is a client data access library for Web Crm, the customisable online CRM system. WebCrm.Client provides strongly-typed object-orientated access to the Web Crm API, allowing the base entities to be extended and mappings configured using a fluent interface. 

General Features

- Built-in repositories and definitions for all base Web Crm entities
- Add, Update, Get and Document Upload
- Connection and Session management
- Extend base entities using custom field mappings
- Support for lookup fields
 

 
 
What is WebCrm.Client


Why use WebCrm.Client

Getting started

In order to use WebCrm.Client you must have an account with WebCrm. You can create a free trial account at www.webcrm.com/uk 

You must enable the API to begin use. See the page how to enable WebCrm for API access for more information. 

Having enabled the API, you should now have a dbCode, username and password. These are all you need to configure WebCrm.Client

How do I use WebCrm.Client

WebCrm Client is configured by initialising the context with the correct credentials and then optionally configuring any mappings. 
Initialisation is an expensive operations and should therefore be performed on start-up. 

To initialise, call the Initialise method of the Context object as follows: 

Context.Initialise("cm25202tRCWof", "markhoxtontech", "markhoxtontech");

The Repository<T> object is used to access Web Crm data where T is one of the built in WebCrm entities. 

The following code creates an instance of a WebCrm repository for the Organisation type

    var organisationRepository = new Repository<Organisation>();

# Where do I configure WebCrm.Client?

If you're using the static Mapper method, configuration should only happen once per AppDomain. That means the best place to put the configuration code is in application startup, such as the Global.asax file for ASP.NET applications. Typically, the configuration bootstrapper class is in its own class, and this bootstrapper class is called from the startup method. The bootstrapper class should call Mapper.Initialize to configure the type maps.




