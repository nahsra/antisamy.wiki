This page explains the purpose of the "directives" in AntiSamy policy files.
| Directive | Type | Default Value |
| --------- | ---- | --------------|
| **useXHTML** <p> When this feature is on, AntiSamy will output the sanitized data in XHTML format as opposed to just regular HTML. | boolean | false |
| **omitXMLDeclaration** <p> When "useXHTML" is turned on, AntiSamy will automatically prepend the XML header. Enabling this feature will tell AntiSamy not to do that. | boolean | true |
| **formatOutput** <p> When enabled, AntiSamy will automatically format the output according to some basic rules and indentation. Kind of like "pretty print." | boolean | true |
| **maxInputSize** <p> This directive specifies the maximum size (in bytes) of user input before its validated. | integer | 100K |
| **embedStyleSheets** <p> When the developer chooses to allow CSS, this directive will specify whether or not remote stylesheets found referenced in the user's input will be pulled down and embedded into the current user input. | boolean | false |
| **maxStyleSheetImports** <p> This feature allows developers to specify how many remote stylesheets can be downloaded from any one input. | integer | 1 |
| **connectionTimeout** <p> When "embedStyleSheets" is enabled, this timeout value (in milliseconds) will be used when fetching the offsite resource in question. This should be used to prevent validation threads from blocking when connecting to 3rd party systems that may purposefully act really, really slowly. | integer | 1K |
| **preserveComments** <p> When enabled, AntiSamy will keep HTML comments supplied in the input. | boolean | false |
| **nofollowAnchors** <p> When enabled, AntiSamy will append rel="nofollow" attributes to all anchor (`<a>`) tags supplied in the input. This is useful for telling search engines not to associate your site with sites that are under the control of your users. | boolean | false |
| **validateParamAsEmbed** <p> When enabled, AntiSamy will treat attributes of `<embed>` tags in the policy the same as any `<param>` tags nested inside the the `<embed>`. This allows users to, according to policy, pass in data in either of those two methods with equal security. This is needed for sites that allow users to supply videos, etc. | boolean | false |
| **preserveSpace** <p> When enabled, this feature is intended to preserve spaces as specified in the input without normalization. Right now it works as implemented by [this method](https://xerces.apache.org/xerces-j/apiDocs/org/apache/xml/serialize/OutputFormat.html#setPreserveSpace%28boolean%29). | boolean | false |
