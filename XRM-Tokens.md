*Renamed from XrmSubstitutes to XRM Tokens on 2022-11-10*

This is an extension to the [`Entity`🔗](https://docs.microsoft.com/en-us/dotnet/api/microsoft.xrm.sdk.entity?WT.mc_id=BA-MVP-5002475) class used to replace **XRM Tokens** in a text with dynamic data from a Dataverse record.

# The Method

Signature:
```csharp
public static string Substitute(this Entity entity, IOrganizationService service, string text)
```

Example:
```csharp
var theText = myEntity.Substitute(service, 
   "Name is {name} from {address1_city}, owned by {ownerid.firstname} with id {ownerid|<value>}.");
```

Result:
```
Name is Rapp Solutions AB from Täby, owned by Jonas with id b0178a3c-553e-ec11-8c63-000d3a4a08d0.
```

# Docs

See all documents at https://jonasr.app/xrm-tokens/