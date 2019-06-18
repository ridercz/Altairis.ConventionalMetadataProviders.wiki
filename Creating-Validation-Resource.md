This resource file contains messages for validation attributes. You have to create the resources in two cases:

* Your language is not [supported by default](Supported-Languages). In such case, please send pull request with the new translation.
* You are using custom validation attributes. Then you have to add messages for them.

The general principle for creating validation resources is similar as for [display resources](Creating-Display-Resource). 

## Key naming conventions

The validation metadata provider is based on conventions and tries to find metadata based on the following naming scheme:

    [[[Namespace_]TypeName_]PropertyName_]ValidatorType

It's actually simple. Let's say you want to display error message for `[Required]` attribute of property with full name is `Company.Project.Pages.IndexModel+Input.FullName`. The provider will try to get values of the following keys, stopping on the first where it succeeds:

* `Company_Project_Pages_IndexModel_Input_FullName_Required`
* `Project_Pages_IndexModel_Input_FullName_Required`
* `Pages_IndexModel_Input_FullName_Required`
* `IndexModel_Input_FullName_Required`
* `Input_FullName_Required`
* `FullName_Required`
* `Required`

Usually you will have fairly short resource file with single message for each validation type. For example the following table contains the English error messages for standard validation attributes contained in .NET:

Name | Value
---- | -----
`Compare` | '{0}' and '{1}' do not match.
`CreditCard` | The {0} field must contain valid card number.	
`CustomValidation` | The {0} field is invalid.	
`EmailAddress` | The {0} field must contain valid e-mail address.	
`FileExtensions` | The {0} field can contain only files with the following extensions: {1}	
`MaxLength` | The {0} field can have maximum of {1} characters.	
`MinLength` | The {0} field must have minimum of {1} character.	
`Phone` | The {0} field must contain a valid phone number.	
`Range` | The {0} field must contain value from {1} to {2}.	
`Regex` | The {0} field must contain value conforming to regular expression '{1}'.	
`Required` | The {0} field is required.	
`StringLength` | The {0} field must be from {2} to {1} characters long.	
`Url` | The {0} field must contain valid HTTP, HTTPS or FTP address.	

You may use the conventions mentioned above to create more specific error messages for specific properties. The good candidate for this is the `[Regex]` validation attribute, because the default error message will display the raw regular expression which will be probably very confusing for regular human beings. You may describe the regex, ie.:

Name | Value
---- | -----
`PartNumber_Regex` | The {0} field must contain a valid part number, ie. ABCD1234.
