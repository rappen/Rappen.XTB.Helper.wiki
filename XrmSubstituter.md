This is an extension to the [`Entity`🔗](https://docs.microsoft.com/en-us/dotnet/api/microsoft.xrm.sdk.entity?WT.mc_id=BA-MVP-5002475) class used to replace "XRM Tokens" in a text with dynamic data from a Dataverse record.

Read more at https://jonasr.app/xrm-tokens

Code implement the `XRM Tokens`.

Check all code!

Easiest way to use it:
`public static string Substitute(this Entity entity, IOrganizationService service, string text)`

Example:
`var theText = myEntity.Substitute(service, "Name is {name} from {address1_city}, owned by {ownerid.firstname} with id {ownerid|<value>}.");`

See all documents at https://jonasr.app/xrm-tokens/