## 2022-04-19 - Separated even better

The folder path to the both projects are changes, so shared projects have to be removed and readded.

A lot of namespaces in the `Rappen.XRM.Helpers` shared project ha been changed from `Rappen.XTB.Helpers*` to `Rappen.XRM.Helpers*`.

---

## 2021-09-26 - Separate into two projects

Previously everything was in one shared project: `Rappen.XTB.Helpers`.

This is now changed to two share projects:
<br/>&nbsp;  `Rappen.XRM.Helpers.shproj`<br/>&nbsp;  `Rappen.XTB.Helper.shproj`

If you use these helpers, but only for the CRMSDK features, only the `Rappen.XRM.Helper.shproj` is needed.
If you use it for instance for plugins, the second cannot be included, as `Rappen.XTB.Helper.shproj` requires by `System.Windows.Forms`.

When you create XrmToolBox tools or similar, both share projects are added.
