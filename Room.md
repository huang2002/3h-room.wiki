# Room

```ts
/**
 * Type of room-related timestamps.
 */
interface RoomTimestamps {
    /**
     * The timestamp when the room is created.
     */
    created: number;
    /**
     * The latest timestamp when any broadcast content is sent.
     */
    lastSent: number;
}

/**
 * Type of options of {@link Room}.
 */
interface RoomOptions<ResponseType, SSEControllerType extends SSEController<BackendAdaptorWithResponses<ResponseType>>> {
    /**
     * Max member count.
     */
    maxMemberCount: number;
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
 * Class of SSE rooms.
 */
class Room<IdentityType = any, ResponseType = any, MemberType extends Member<IdentityType, ResponseType> = Member<IdentityType, ResponseType>, SSEControllerType extends SSEController<BackendAdaptorWithResponses<ResponseType>> = SSEController<BackendAdaptorWithResponses<ResponseType>>> {

    /**
     * Constructor of {@link Room}.
     */
    constructor(options: RoomOptions<ResponseType, SSEControllerType>);

    /**
     * Max member count.
     */
    maxMemberCount: number;

    /**
     * Server-sent event controller.
     */
    sseController: SSEControllerType;

    /**
     * Timer function.
     */
    readonly timer: Timer;

    /**
     * Room-related timestamps.
     */
    timestamps: RoomTimestamps;

    /**
     * Members in current room.
     */
    members: Map<IdentityType, MemberType>;

    /**
     * Add a member to the room.
     */
    addMember(member: MemberType): void;

    /**
     * Remove a member from the room.
     */
    removeMember(member: MemberType): void;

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
