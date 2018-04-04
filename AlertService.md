Displays alerts and confirmation dialogs the easy way! 🚨 

Depends on `@ngx-translate/core', which should be installed and implemented.  
The dialogs expect the following translations. If not present, "Ok" and "Abbrechen" are used.
```json
{
    "global": {
        "ok": "Yep!",
        "confirm": "Nope!"
    }
}
```

## Methods
```typescript
show(message: string, title: string = null, subTitle: string = null): Promise<any>
```
Presents an alert. The Promise is fulfilled when closing the dialog.

```typescript
confirm(message: string, title: string = null, subTitle: string = null): Promise<any>
```
Presents an confirmation dialog. The Promise is fulfilled on accept, rejected on decline.

## Example
```typescript
constructor(private alertService: AlertService) {}

confirmPizzaOrder(): void {
    this.alertService.confirm('Do you really want to order a triple cheese pizza?')
        .then(() => {
            // Pizza order confirmed.
        }, err => {
            // Pizza order cancelled.
        });
}
```