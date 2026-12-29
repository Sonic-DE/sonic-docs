---
title: "GridFormGroup QML Type"
description: "A container class for related rorm entries. When there is enough horizontal space, it will show the entries in a two columns grid. This type was introduced in Qt 6.33."
---

# GridFormGroup QML Type

A container class for related rorm entries. When there is enough horizontal space, it will show the entries in a two columns grid. This type was introduced in Qt 6.33. [More...](#details)

- Import Statement: import org.kde.kirigami.forms
- Since: Qt 6.33
- Inherits: [FormGroup](qml-org-kde-kirigami-forms-formgroup.md)

## Detailed Description {#details}

Use this group when you want to have controls in two columns, they will be represented as a grid of little cards. This element should always be positioned in a Form. It is used to group together related form controls, to separate different settings categories.

A [FormGroup](qml-org-kde-kirigami-forms-formgroup.md) should contain only elements of type [FormEntry](qml-org-kde-kirigami-forms-formentry.md) or [FormSeparator](qml-org-kde-kirigami-forms-formseparator.md) (or derivates).

Example usage:

```qml
import QtQuick.Controls as QQC
import org.kde.kirigami as Kirigami

Kirigami.Form {
  Kirigami.GridFormGroup {
      title: "Theme Options"
      Kirigami.FormEntry {
          title: "Colors"
          contentItem: QQC.CheckBox {
              text: "Dark Theme"
          }
      }
      Kirigami.FormEntry {
          contentItem: QQC.CheckBox {
              text: "High Contrast"
          }
      }
      Kirigami.FormEntry {
          contentItem: QQC.CheckBox {
              text: "Show Sidebar"
          }
      }
      Kirigami.FormEntry {
          contentItem: QQC.CheckBox {
              text: "Auto Save"
          }
      }
      ...
  }
}
```

*See also* [Form](qml-org-kde-kirigami-forms-form.md), [FormEntry](qml-org-kde-kirigami-forms-formentry.md), [FormGroup](qml-org-kde-kirigami-forms-formgroup.md)

## Property Documentation {#property-documentation}

### background : Item {#background-prop}

Group background Item.

In the [GridFormGroup](qml-org-kde-kirigami-forms-gridformgroup.md) when there is more than one column a different background for each entry will be drawn.

Sometimes it might be desiderable to vave groups without a background, such as when groups are inside a small popup dialog. in those cases set this property to null.

### \[read-only\] columns : alias {#columns-prop}

How many columns the grid has in this moment.

### maximumColumns : alias {#maximumColumns-prop}

This property holds the maximum number of columns.

This layout will never lay out the items in more columns than maximumColumns, when there is not enough space it might use less columns

default: 2
