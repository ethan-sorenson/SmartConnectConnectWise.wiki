# ConnectWise Custom Fields
The ConnectWise Connector for Business Central has access to all the standard ConnectWise fields. If integration with custom fields is required, these steps can be followed.

### 1. Find the custom field Caption
We will extract the custom field from our data source based on the field caption.

### 2. Add the Custom Field as a Data Source Field

1. Log into **SmartConnect** > **Maintenance** > **REST Services**.
   
2. Edit the **ConnectWise 1.0.0.1** REST Service.
   
3. Select **Service Data Sources** and edit the data source you will modify.
![Imgur](https://i.imgur.com/OGN3T2r.png)

4. Select the **Fields** tab and a new field named **customFields** with a type of **ValueArray** as show below.
![Imgur](https://i.imgur.com/F6oUBDf.png)

5. Click **Save**.

### 3. Add a Source Calculation to extract field value

1. On the **Service Data Sources** > **Fields** tab scroll to the bottom and click **Add Calculated Field**
   
2. Set the **Field Name** to a name that is easy for you to find.
   
3. Set the **Field Type** to **String**.
   
4. Enter the below **Script** in the window.
   
5. On the second line of script replace *Test* with the Caption for your field.

![Imgur](https://i.imgur.com/WHo4c6r.png)

```javascript
//Replace the value below with the caption for your custom field.
var myFieldName= "Test"

//do not edit below code
var list = eval(<<customFields>>);
if(list.length == 0) return '';
for(var I = 0; I < list.length; I++){
  var item = list[I];
  if(item.caption== myFieldName)
    return item.value;
}
return '';
```
1. Click **OK** and **Save** your Service Data Source.
2. Navigate to the Data Source setup screen for your data source.
3. Click add data source and click **Select Fields** add the calculated field to the data source.

![Imgur](https://i.imgur.com/I6ww5w8.png)