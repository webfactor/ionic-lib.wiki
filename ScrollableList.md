Shows horizontal scrollable list items.
Looks quite neat in toolbars. 👌

## I/O

`items: { title: string, imageUrl: string, icon: string}`typescript  
Items to display. Can contain title, imageUrl and icon name.

`display?: 'card' | 'chip'`typescript  
Default: 'card'. Show items as _ion-card_ or _ion-chip_.  No icon is shown in Card Mode.

`color?: string`typescript  
Default: 'light'. Shows chips in the corresponding color. Use colors defined in _variables.scss_ file.

`(itemClick)`typescript  
Event is thrown on clicking an item. Returns clicked item as _$event_ param.

## Example
```html
<wf-scrollable-list [items]="items" (itemClick)="onItemClick($event)" display="chip">
    <!-- Additional content is placed at the beginning of the list. Don't use <ion-label> in here. -->
    <ion-chip>
        <ion-icon name="close"></ion-icon>
        Remove Filter
    </ion-chip>
</wf-scrollable-list>
```

![ScrollableList](https://github.com/webfactor/ionic-lib/blob/master/screenshots/scrollable-list.png)