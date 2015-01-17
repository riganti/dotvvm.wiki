In Redwood, you can use Model Validation known from other ASP.NET technologies, like MVC, Web API or WebForms. You can validate either whole ViewModel, or only a part of it. You can also add your own validation logic in the code.


If you want to validate some property, just use standard attributes from **System.ComponentModel.DataAnnotations**. Redwood can translate some validation rules into Javascript, so the validation can be executed also on the client side. Currently only _Required_ and _RegularExpression_ rules are translated but another rules will be implemented soon on the client. However all rules, including those that cannot be translated to Javascript, are still executed on the server side, and the validation errors will be displayed to the user.


The validation rules are set on ViewModel properties. You can also set the ErrorMessage parameter, or use the error message from resource files - it will work.
```C#
[Required]
public string NewTaskTitle { get; set; }
```

## Validation Controls

In the page, you can use **ValidationSummary** control that renders all validation errors as a list. 
```HTML
<rw:ValidationSummary />
```

Or you can use **ValidationMessage** to display errors for individual fields.
```HTML
<rw:TextBox Text="{value: NewTaskTitle}" />
<rw:ValidationMessage ValidatedValue="{value: NewTaskTitle}" AsteriskText="*" />
```
This will display the ```*``` character when the field contains invalid value. The _ValidatedValue_ contains a binding to the ViewModel property that is being validated.

You can also use _Mode_ property which changes the behavior of the **ValidationMessage** control:
* Mode="HideWhenValid" (default) - the ```AsteriskText``` or the inner content of the control is displayed when the property is not valid
* Mode="AddCssClass" - the control is always visible but a CSS class set to the ```InvalidCssClass``` property is applied when the ViewModel property is not valid
* Mode="DisplayErrorMessage" - when the field is not valid, the text of the error message is displayed instead of the ```AsteriskText``` or inner content of the control

  


## Validation Scopes
Sometimes you don't want to validate the whole ViewModel - you may only want to validate only a part of it. Therefore you can apply the **Validate.Target** property:
```HTML
...		
    <fieldset Validate.Target="{value: Customer}">
    ...
    </fieldset>
...
```
You can apply this property to any HTML element and to almost all Redwood controls. Everywhere in the _fieldset_ control in the sample, the validation will be executed only on the **Customer** property of the ViewModel. The rest of the ViewModel will not be validated. By default, the whole ViewModel is validated.

You can also disable validation by specifying **Validate.Enabled="false"**, it works also on all HTML elements and most of the Redwood controls.