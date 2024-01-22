# Member

```ts
/**
 * Type of member-related timestamps.
 */
interface MemberTimestamps {
    /**
     * The timestamp when the member is created.
     */
    created: number;
    /**
     * The timestamp when the member entered current room.
     */
    entered: number;
    /**
     * The latest timestamp when any content is sent to the member.
     */
    lastSent: number;
}

/**
 * Type of options of {@link Member}.
 */
interface MemberOptions<IdentityType, ResponseType, SSEControllerType extends SSEController<BackendAdaptorWithResponses<ResponseType>>> {
    /**
     * Unique identity.
     */
    identity: IdentityType;
    /**
     * Corresponding response object.
     * @default null
     */
    response?: ResponseType | null;
    /**
     * The SSE controller to use.
     * @default new SSEController()
     */
    sseController?: SSEControllerType;
    /**
     * Timer function.
     * @default Date.now
     */
    timer?: Timer;
}

/**
 * Class of room members.
 * @event enter Emits right after the member enters a room.
 * The entered room will be provided as the only argument.
 * @event leave Emits right before the member leaves a room.
 * The left room will be provided as the only argument.
 */
class Member<IdentityType = unknown, ResponseType = any, SSEControllerType extends SSEController<BackendAdaptorWithResponses<ResponseType>> = SSEController<BackendAdaptorWithResponses<ResponseType>>> extends EventEmitter {

    /**
     * Constructor of {@link Member}.
     */
    constructor(options: MemberOptions<IdentityType, ResponseType, SSEControllerType>);

    /**
     * Unique identity.
     */
    identity: IdentityType;

    /**
     * Timer function.
     */
    timer: Timer;

    /**
     * Server-sent event controller.
     */
    sseController: SSEControllerType;

    /**
     * Member-related timestamps.
     */
    timestamps: MemberTimestamps;

    /**
     * Corresponding response object.
     */
    protected _response: ResponseType | null;

    /**
     * Corresponding response object.
     */
    get response(): ResponseType | null;

    /**
     * Update response object.
     */
    setResponse(newResponse: ResponseType | null): void;

    /**
     * Send specific content as-is.
     */
    sendVerbatim(content: string): void;

    /**
     * Send an event with optional data.
     */
    sendEvent(name: string, data?: string): void;
}
```
