Now in droide-forms 1.2, new features have been applied to improve sending and building code.

** Release:

1 Dynamic send layout (use of attributes in tags with dom manipulation)
2 Extending librarie javascript sendDroideForms new events (droideclear, droideclone, droideonoff, droidecep)

# Dynamic send layout

Created a lib called DroideLayout, this lib controls the gift of the sending layout, so it is possible to make a clean sending construct with scheduled resources, making it possible to hide or display fields before sending, clone elements to multiple fileds.

To use this feature you have defined fields reserved for manipulation of the gift, which are:

## date-element
Now this field is mandatory in version 1.2 of the droid-forms, it is responsible to inform the gift that in this field there is a variable that will be replaced by a value, this was made necessary by the cloning resources and functions within the layout.

```html
 < p date-element = " name " > < strong > Name: </ strong > {name} </ p >
 < p date-element = " phone " > Phone: {phone} </ p >
 < p date-element = " email " > Email: {email} </ p > 
```

## data-turnon
This attribute lets you check whether the field has been clicked or selected, and activates the fields if true.

```html
< div data-turnon = " tp_person == Yes " >
     < p date-element = " cpf " > CPF: {cpf} </ p >
 </ div >
 < div data-turnon = " check_name == Ok " >
     < p date-element = " name " > Name: {name} </ p >
   </ div > 
```
In the above code we activate the div when the tp_people field is Yes, the name field will be activated if the check_name field is iqual to Ok

## data-boxforeach and data-foreach

These attributes are important for clone capabilities in the sending html code, they interpret an array of data to populate the variables defined in data-foreach.

The data-boxforeach serves to identify the group of elements that will be cloned, the data-foreach tells you that for each group there are certain fields for replication.

```html
< div data-boxforeach = " div_phones " style = ' background: #eee;  padding: 5px;  margin-top: 5px;  margin: bottom: 5px;  ' >
         < p data-foreach = " name " > Name: {name} </ p >
         < p date-foreach = " phone " > Phone: {phone} </ p >
 </ div > 
```
Here's an example of sending html:

```html
< button > ADD New </ button >
 < div class = " clone " >
    < input type = " text " name = " div_phones [name] [] " placeholder = " Name " />
    < input type = " text " name = " div_phones [phone] [] " placeholder = " Phone " />
 </ div >
```
**Observer that it is very important to define the name that is in the boxforeach inside the field name, and the field as matrix to work correctly, this data will be handled by the lib and DroideLayout accuracy be in this format.

