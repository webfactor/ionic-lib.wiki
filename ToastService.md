Displays toasts the easy way! 🥂 

## Methods
```typescript
presentShort(message: string, position: 'top' | 'middle' | 'bottom' = 'bottom'): Promise<any>

presentLong(message: string, position: 'top' | 'middle' | 'bottom' = 'bottom'): Promise<any>

presentWithOptions(
    message: string,
    position: 'top' | 'middle' | 'bottom' = 'bottom',
    duration: number = 2500,
    showCloseButton: boolean = false,
    closeButtonText: string = 'OK'
): Promise<any>
```
Presents a toast message! Whoop, Whoop!  
The Promise is fulfilled when transition is completed.