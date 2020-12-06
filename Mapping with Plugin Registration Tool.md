A good way to understand what this solution does, is looking at the mapping to the traditional Plugin Registration Tool.  
If you are used to registering Plugins with that Tool it will be easy to understand how you can leverage the enclosed entity for registering steps.

This article shows the mapping of the entity _Plugin Step Registration_ (mwo_pluginstepregistration) to the entities in the Plugin Registration Tool (PRT).

![PluginType](Pictures/PRT_PluginType.png)  

As seen in this first picture the Plugin Type maps to the Plugin (plugintype) in the PRT. You will not be able to create a new Plugin with the _Plugin Step Registration_ entity, **the Plugin has to exist**!

![PluginType](Pictures/PRT_Step.png)  

With the Tab _Step Configuration_ you are however actually creating something, a Step (sdkmessageprocessingstep). In this image the numbers match, so _SDK Message_ (1) maps to _Message_ (1) and so on. 
Filtering attributes are specified with a comma as separator.
_Secure Configuration_, _User Context_ and _Execution Order_ are currently not supported. _Delete AsyncOperation_ will be "Yes" if you select the Stage _PostOperation & Async = "Yes"_:

![PluginType](Pictures/PRT_async.png)  

In the tab Image configuration you can also configure an Image (sdkmessageprocessingstepimage) for the Step. The mapping is pretty straight forward. Keep in mind that you for example cannot register a PreImage to the Message "Create".

![PluginType](Pictures/PRT_Image.png)  

Last but not least: The Step is now managed by the _Plugin Step Registration_ record, meaning if you update the record, the Step updates, if you deactivate the record, that deactivates the Step and if you delete the record, the Step is deleted, too.  
You can untie this one-way connection between the record and the actual Step by setting the field _Managed_ (1) to "No". You can then for example delete the record and the Step stays untouched.  
If in doubt which record manages which Step, check the _Plugin Step Id_ against Id of the the Step in PRT.

![PluginType](Pictures/PRT_Manage.png)  

One more note: Since version 2.0.0.0 it is also possible to have Service Endpoints as Event Handlers (formerly the field was called _Plugin Type Name_).
Just reference them by name in the _Plugin Event Handler_ entity. You can then select them in the _Event Handler_ Lookup on the _Plugin Step Registration_.
By their nature, they can only haandle asynchronous steps. Trying to register a synchronous step will fail.

![PluginType](Pictures/EH_Creation.png)  
![PluginType](Pictures/EH_Async.png)  