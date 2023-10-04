# common

```ts
/**
 * Type of timer function that returns current timestamp.
 */
type Timer = () => number;

/**
 * Backend adaptor with responses.
 */
interface BackendAdaptorWithResponses<ResponseType = unknown> extends BackendAdaptor {
    addResponse(response: ResponseType): void;
    removeResponse(response: ResponseType): void;
}
```
