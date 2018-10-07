The third resource file used by this set of providers contains error messages used in ASP.NET model binding. 

These messages are used when validation error occurs not due to special validation attributes, but due to type requirements. Ie. non-numeric values for `int` property etc.

If your language is one of [supported by default](Supported-Languages), you probably don't have to modify these resources. If it's not, you have to create new one. Feel free to send pull request if you do.

## Key names

The following are required key names and their values in English:

Key | Value
--- | -----
`AttemptedValueIsInvalid` | The value '{0}' is not valid for {1}.
`MissingBindRequiredValue` | A value for the '{0}' property was not provided.
`MissingKeyOrValue` | A value is required.
`MissingRequestBodyRequiredValue` |  A non-empty request body is required.
`NonPropertyAttemptedValueIsInvalid` | The value '{0}' is not valid.
`NonPropertyUnknownValueIsInvalid` | The supplied value is invalid.
`NonPropertyValueMustBeANumber` | The field must be a number.
`UnknownValueIsInvalid` | The supplied value is invalid for {0}.
`ValueIsInvalid` | The value '{0}' is invalid.
`ValueMustBeANumber` | The field {0} must be a number.
`ValueMustNotBeNull` | The value '{0}' is invalid.

The key names are fixed. There isn't any interpolation or convention-based generation.