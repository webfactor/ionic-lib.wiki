Makes communication with your API a bliss. 😌

## Methods

```typescript
setBaseUrl(baseUrl: string): void
```
Sets the base URL for all api requests.

```typescript
get(endpoint: string, params?: any, options?: any): Observable<any>
post(endpoint: string, body: any, options?: any): Observable<any>
put(endpoint: string, body: any, options?: any): Observable<any>
delete(endpoint: string, options?: any): Observable<any>
patch(endpoint: string, body: any, options?: any): Observable<any>
```
Sends requests to the given endpoint.