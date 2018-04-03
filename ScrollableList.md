Shows horizontal scrollable list items.
Quite neat for toolbars. 👌

## I/O

`items: { title: string, imageUrl: string, icon: string}`  
Items to display. Can contain title, imageUrl and icon name.

`display?: 'card' | 'chip'`  
Default: 'card'. Show items as `ion-card` or `ion-chip`.  No icon is shown in Card Mode.

`color?: 'default' | 'primary' | 'secondary' | 'danger' | 'light' | 'dark'`
Default: 'light'. Shows chips in the corresponding color.

`(itemClick)`  
Event is thrown on clicking an item. Returns clicked item as `$event` param.

## Example
```
<wf-scrollable-list [items]="items" (itemClick)="onItemClick($event)" display="chip">
    <!-- Additional content is placed at the beginning of the list. Don't use <ion-label> in here. -->
    <ion-chip>
        <ion-icon name="close"></ion-icon>
        Remove Filter
    </ion-chip>
</wf-scrollable-list>
```

![ScrollableList](https://github.com/webfactor/ionic-lib/blob/master/screenshots/scrollable-list.png)