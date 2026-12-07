# Osysharp.PageBuilder — changes

## 2.0.0
- Grouped into classes (`osy restructure`); one component per file. Calls move:
  - `DropPagesWords(…)` → `PagesWordsDraft.Drop(…)`
  - `OpenPagesWords(…)` → `PagesWordsDraft.Open(…)`
  - `PagesUploadPicture(…)` → `PagesEditing.UploadPicture(…)`
  - `SavePagesWords(…)` → `PagesWordsDraft.Save(…)`
- No longer public, so a project cannot call them: `PageSlug(…)`, `InTheMail(…)`, `LookName(…)`, `MenuValue(…)`, `PageOf(…)`, `PreviewSentence(…)`, `RefOf(…)`, `RegionState(…)`, `RegionsIn(…)`, `Said(…)`, `ValueOf(…)`, `VersionSentence(…)`, `VersionState(…)`, `WhereItIs(…)`, `Words(…)`. They are the desk's own wording and value helpers, internal members of `PagesDeskWords` and `PagesEditing` now.
- The desk's own components are internal: the region editor, the page and mail previews (`PagesMailPreview`), the field editors, the picture upload and the menu's list editor (`PagesMenuEditor`). An app places `PagesDesk`.
- The desk's words editor (`PagesWordsDraft.Open`, `Save`, `Drop`) and picture upload (`PagesEditing.UploadPicture`) are
  server doors that refuse anyone the app's `ArrangesPages` does not admit, before they read or write anything.
- A picture upload publishes only the caller's own photograph, just uploaded: the desk uploads it privately, and
  `PagesEditing.UploadPicture` refuses any other path ("Upload the picture again, from this page.") and uses the upload up.
  A caller who passes a path of their own must pass one `File.SaveUpload` or `Upload(privately: true)` gave them.
- A words draft (`PagesWordsDraft`) is created only by someone the app's `ArrangesPages` admits, through the data API as well
  as through the desk.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.PageBuilder@2;`, then the calls above.
