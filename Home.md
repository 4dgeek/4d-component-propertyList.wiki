Welcome to the 4d-component-propertyList wiki!
This a component where you can show property list within a webarea from 4d.
Use it as you like.

In the demo database run the test form.

![](https://github.com/4dgeek/4d-component-propertyList/blob/master/Doc/overview.png)

## First steps

1. Create a Database
2. Install the component
3. Create form
4. Add a webarea. Please setup like in the test form
5. Create a callback method as you like and share it
6. Setup in the on load event of the webarea the various properties as you like

`If (True)  //Declaration
C_OBJECT($option_o)
End if 

If (Form event=On Load)  //host widget on load
  //propertyList_SetDemoContent 

  //create an object array
ARRAY OBJECT($propertyList_settings_ao;0)

  //append the various input type as you like an group them
propertyList_AppendText (->$propertyList_settings_ao;"Group one";"email1";"Email 1";"user@hotmail.com")
propertyList_AppendTextarea (->$propertyList_settings_ao;"Group one";"tea1";"Textarea 1";"Example Textarea 1";5;True)
propertyList_AppendPassword (->$propertyList_settings_ao;"Group one";"pw1";"PW 1";"MyPassword")
propertyList_AppendButton (->$propertyList_settings_ao;"Group one";"btn1";"Click me";"Info")
propertyList_AppendCheckbox (->$propertyList_settings_ao;"Group two";"cb1";"Checkbox 1";False;False)
propertyList_AppendNumber (->$propertyList_settings_ao;"Group two";"real1";"My real value";7.8)

  //Select examples
ARRAY OBJECT($OptionValue_ao;0)
OB SET($option_o;"option";"4th Dimension";"value";"4d")
APPEND TO ARRAY($OptionValue_ao;OB Copy($option_o))
OB SET($option_o;"option";"Java Script";"value";"js")
APPEND TO ARRAY($OptionValue_ao;OB Copy($option_o))
propertyList_AppendSelect (->$propertyList_settings_ao;"Group two";"select1";"Select by code";"4d";True;->$OptionValue_ao)

propertyList_SetContent ("propertyList";JSON Stringify array($propertyList_settings_ao);"myCallback")
End if 
`