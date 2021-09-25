# Rappen.XTB.Helper

This is a C# Shared Project with various [WinForm](https://docs.microsoft.com/en-us/visualstudio/ide/create-csharp-winform-visual-studio?WT.mc_id=BA-MVP-5002475) UI controls, helper classes and extention methods to work smoothly with [Microsoft Dataverse SDK](https://docs.microsoft.com/en-us/powerapps/developer/data-platform/?WT.mc_id=BA-MVP-5002475).

## Adding to your project

1. Open a terminal at the root of a local repo and type:<br/>`git submodule add https://github.com/rappen/Rappen.XTB.Helper`
1. Right click your solution in Visual Studio, select Add Existing Project, and include the `Rappen.XTB.Helpers.shproj` project from the cloned submodule.
1. In your project, add a Reference to the added shared project `Rappen.XTB.Helpers`.
1. Compile the project once, to make sure everything works and to make it possible for Visual Studio to find the controls in the tool window.
1. Open a WinForm designer and the Tool window, and all the controls listed below should be available under a group with the name of your project.
1. Helper and extension classes can now be used and examined within the added project.

Sometimes, the submodules are not of right version of no files local, try this from the `Rappen.XTB.Helpers` folder:<br/>`git submodule update --force`

&nbsp;
## Updating your project with latest
1. Open a terminal at the root of the helper submodule. This is probably<br/>`[your project folder]\Rappen.XTB.Helpers`.
2. Type:<br/>`git pull`

Yes, there may be slightly breaking changes, but that's life on the cutting edge.

Majorly breaking changes will be announced in this readme.

&nbsp;
## Sample Code

Check out repo [Rappen.XTB.Helper.Tester](https://github.com/rappen/Rappen.XTB.Helper.Tester) for a complete sample project using all controls.

---
&nbsp;

# Controls
Read all info: https://github.com/rappen/Rappen.XTB.Helper/wiki/Controls

&nbsp;

---
&nbsp;
# XrmSubstituter
This is an extension to the [`Entity`🔗](https://docs.microsoft.com/en-us/dotnet/api/microsoft.xrm.sdk.entity?WT.mc_id=BA-MVP-5002475) class used to replace "XRM Tokens" in a text with dynamic data from a Dataverse record.

Read more at https://jonasr.app/xrm-tokens

&nbsp;

---
&nbsp;

# History

This project stems from tools and snippets collected over a number of years.
Some of the controls have been inherited/migrated from the [xrmtb.XrmToolBox.Controls](https://github.com/jamesnovak/xrmtb.XrmToolBox.Controls) project created and maintained by [@jamesnovak](https://github.com/jamesnovak/). 
This was partially in turn inherited/migrated from [CRMWinForm](https://github.com/rappen/CRMWinForm) by [@rappen](https://github.com/rappen/).
