---
title: "IconTitleSubtitleWithActions QML Type"
description: "A delegate that can show an icon, title, subtitle, and trailing action buttons. This type was introduced in Qt 6.32."
---

# IconTitleSubtitleWithActions QML Type

A delegate that can show an icon, title, subtitle, and trailing action buttons. This type was introduced in Qt 6.32. [More...](#details)

- Import Statement: import org.kde.kirigami.delegates
- Since: Qt 6.32
- Inherits: [Item](https://doc.qt.io/qt-6/qml-qtquick-item.html)

## Detailed Description {#details}

This is meant to be used in lists for items that have actions where an icon is also useful. If you don't need an icon, use `TitleSubtitleWithActions` instead.

Example usage as contentItem of an [ItemDelegate](https://doc.qt.io/qt-6/qml-qtquick-controls-itemdelegate.html):

```qml
ItemDelegate {
    id: itemDelegate

    icon.name: "user"
    text: i18nc("@title:row", "Konqi")
    readonly property string subtitle: i18nc("@label", "The Konqueror")
    Accessible.description: subtitle

    Kirigami.Theme.useAlternateBackgroundColor: true

    onClicked: [...]

    contentItem: Kirigami.IconTitleSubtitleWithActions {
        icon.name: itemDelegate.icon
        title: itemDelegate.title
        subtitle: itemDelegate.subtitle

        elide: Text.ElideRight
        selected: itemDelegate.pressed || itemDelegate.highlighted

        actions: [
            Kirigami.Action {
                icon.name: "edit-entry-symbolic"
                text: i18nc("@action:button", "Modify user…")

                onTriggered: [...]
            },
            Kirigami.Action {
                icon.name: "edit-delete-remove-symbolic"
                text: i18nc("@action:button", "Remove user…")
                tooltip: text

                displayHint: Kirigami.DisplayHint.IconOnly

                onTriggered: [...]
            }
        ]
    }
}
```

*See also* [TitleSubtitleWithActions](qml-org-kde-kirigami-delegates-titlesubtitlewithactions.md), [IconTitleSubtitle](qml-org-kde-kirigami-delegates-icontitlesubtitle.md), [TitleSubtitle](qml-org-kde-kirigami-delegates-titlesubtitle.md), [ActionToolBar](qml-org-kde-kirigami-actiontoolbar.md)

## Property Documentation {#property-documentation}

### actions : list\<Action\> {#actions-prop}

This property holds a list of visible actions.

These actions will be given to [ActionToolBar](qml-org-kde-kirigami-actiontoolbar.md). To make an action be icons-only, set `displayHint`: Kirigami.[DisplayHint](qml-org-kde-kirigami-layouts-displayhint.md).IconOnly on it.

Empty by default, so no actions will be present.

*See also* [ActionToolBar](qml-org-kde-kirigami-actiontoolbar.md)

### color : color {#color-prop}

The color to use for the title.

By default this is \`Kirigami.Theme.textColor\` unless \`selected\` is true in which case this is \`Kirigami.Theme.highlightedTextColor\`.

### displayHint : enumeration {#displayHint-prop}

This property determines how the icon and text are displayed within the button.

Permitted values are:

- Button.IconOnly
- Button.TextOnly
- Button.TextBesideIcon
- Button.TextUnderIcon

default: `Button.TextBesideIcon`

*See also* [ActionToolBar](qml-org-kde-kirigami-actiontoolbar.md), [AbstractButton](https://doc.qt.io/qt-6/qml-qtquick-controls-abstractbutton.html)

### elide : int {#elide-prop}

The text elision mode used for both the title and subtitle.

### font : font {#font-prop}

The font used to display the title.

### icon group {#icon-prop}

### icon.color : color {#icon.color-prop}

### icon.fromControlsIcon : function {#icon.fromControlsIcon-prop}

### icon.height : real {#icon.height-prop}

### icon.name : string {#icon.name-prop}

### icon.source : var {#icon.source-prop}

### icon.width : real {#icon.width-prop}

Grouped property for icon properties.

> **Note:** By default, [IconTitleSubtitle](qml-org-kde-kirigami-delegates-icontitlesubtitle.md) will reserve the space for the icon, even if it is not set. To remove that space, set \`icon.width\` to 0.

| Name | Description |
| --- | --- |
| name | This property holds icon name. The icon will be loaded from the platform theme. If the icon is found in the theme, it will always be used; even if icon.source is also set. If the icon is not found, icon.source will be used instead. |
| source | This property holds the icon source. The icon will be loaded as a regular image. |
| width | This property holds the width of the icon. |
| height | This property holds the height of the icon. |
| color | This property holds the icon tint color. The icon is tinted with the specified color, unless the color is set to "transparent". |
| fromControlsIcon | Bind this icon to all matching properties of a Controls icon group. This function automatically binds all properties to matching properties of a controls icon group, since we cannot just reuse the Controls icon group. To use it, you can assign the result to an [IconPropertiesGroup](qml-org-kde-kirigami-primitives-iconpropertiesgroup.md), like so: ```qml icon: icon.fromControlsIcon(control.icon). ``` |

### reserveSpaceForSubtitle : bool {#reserveSpaceForSubtitle-prop}

Make the implicit height use the subtitle's height even if no subtitle is set.

### selected : bool {#selected-prop}

Should this item be displayed in a selected style?

### subtitle : string {#subtitle-prop}

The subtitle to display.

### subtitleColor : color {#subtitleColor-prop}

The color to use for the subtitle.

By default this is color mixed with the background color.

### subtitleFont : font {#subtitleFont-prop}

The font used to display the subtitle.

### textFormat : alias {#textFormat-prop}

\* The way the text property for the title and subtitle should be displayed.

### \[required\] title : string {#title-prop}

The title to display.

### truncated : bool {#truncated-prop}

Is the title or subtitle truncated?

### wrapMode : int {#wrapMode-prop}

The text wrap mode used for both the title and subtitle.

## Signal Documentation {#signal-documentation}

### linkActivated(string *link*) {#linkActivated-signal}

Emitted when the user clicks on a `link` embedded in the text of the title or subtitle.

> **Note:** The corresponding handler is `onLinkActivated`.

### linkHovered(string *link*) {#linkHovered-signal}

Emitted when the user hovers on a `link` embedded in the text of the title or subtitle.

> **Note:** The corresponding handler is `onLinkHovered`.
