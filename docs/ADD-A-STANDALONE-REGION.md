# Add a standalone region (a parent object with no relation)

Use this guide when you want a merge region whose data is not linked to the
`Case` → `Parties` relation. The sample uses `CurrentUser` as the example: one
row with the signed-in user's first name, last name and email.

A standalone region is merged in its own pass, before the Case/Parties pass.
It needs no relation key.

## What you change

| Step | File | What to do |
| --- | --- | --- |
| 1 | `Server-Side/src/Models/FieldSchema.cs` | Add the region name and its fields to `MergeFieldConfig`. |
| 2 | `Server-Side/src/Models/CaseModels.cs` | Add the data class and a property that holds the data. |
| 3 | `Server-Side/src/Data/CaseRepository.cs` | Fill that property when you load the case. |
| 4 | `Server-Side/src/Services/DocumentMergeService.cs` | Add a `Build…Table` method and a `Has…` check for your region name, and merge it in its own pass. |
| 5 | Template | Insert the region in the editor: `BeginGroup:<Region>` … `EndGroup:<Region>` with merge fields inside. |

The sample already has `CurrentUser`. Use it as a model for your own region.

## Step 1: schema

Add one entry per field. The dictionary key must match the merge field name in the template.

```csharp
public const string CurrentUserRegionName = "CurrentUser";

[CurrentUserRegionName] = new Dictionary<string, FieldSchemaEntry>
{
    ["FirstName"] = new FieldSchemaEntry { Type = FieldTypes.String, Label = "First Name", FromData = true },
    ["LastName"]  = new FieldSchemaEntry { Type = FieldTypes.String, Label = "Last Name",  FromData = true },
    ["Email"]     = new FieldSchemaEntry { Type = FieldTypes.String, Label = "Email Address", FromData = true }
}
```

- `FromData = true` means the value comes from your data object.
- `FromData = false` (the default) means the user is asked for the value when it is missing.

## Step 2 and 3: data

Add a property to `CaseData` (or pass the value in another way) and fill it when the case loads.
The sample stores the signed-in user on each case. For a real application, read the user from your
authentication context instead.

```csharp
public class CaseData
{
    // ...existing properties...
    public CurrentUserData CurrentUser { get; set; }
}
```

## Step 4: merge it in its own pass

Build a table with one row, using the field names from the schema:

```csharp
public static DataTable BuildCurrentUserTable(List<CaseData> cases)
{
    var fields = MergeFieldConfig.DataFields(CurrentUserRegionName);
    var dt = new DataTable(CurrentUserRegionName);   // table name == region name
    foreach (var f in fields) { dt.Columns.Add(f); }
    dt.Rows.Add(RowValues(null, cases.FirstOrDefault()?.CurrentUser, fields));
    return dt;
}
```

Then, in `RunMergeOnDocument`, run it before the Case/Parties merge:

```csharp
bool hasCurrentUserRegion = detectedGroups.Any(IsCurrentUserGroup);
// ...
if (hasCurrentUserRegion)
{
    mergeInCurrentUser = true;
    doc.MailMerge.ExecuteGroup(BuildCurrentUserTable(cases));
    mergeInCurrentUser = false;
}
```

Why the extra code is needed:

- `mergeInCurrentUser` tells the handlers which pass is running. Each handler skips groups that belong to the other pass. Without this, the Case/Parties pass would clear the standalone region, and the standalone pass would clear the Case region.
- The standalone pass runs first. Once its region is merged, it is gone from the document, so the Case/Parties pass never sees it.

To add another standalone region, copy this pattern: a constant, a schema entry, a builder, a `Has…` check, and one more `if` block that runs first. Make `IsCurrentUserGroup` check your region name too, or add a second check in the handlers.

## Step 5: template

In the editor, insert the region with the Merge Fields panel's custom region option, or insert these fields:

```
«BeginGroup:CurrentUser»
From: «CurrentUser:FirstName» «CurrentUser:LastName» («CurrentUser:Email»)
«EndGroup:CurrentUser»
```

Fields inside the region appear in the Merge Fields panel automatically, because the panel reads the schema.

## Checking the result

1. Run the sample (backend and client).
2. Build a template with the region.
3. Click **Preview**. The region should show the user's values once.
4. If a value is blank, the prompt dialog asks for it. Check the field is spelled the same in the schema and the template.

## Common mistakes

- Using the same table name for two regions. Each `DataTable` name must be unique in the `DataSet`.
- Forgetting the `mergeInCurrentUser` guard. The Case/Parties pass then clears the region before it is merged.
- A field name in the template that does not match a schema key. The value is then missing and the user is prompted.
