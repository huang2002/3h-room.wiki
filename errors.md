# errors

```ts
/**
 * Raised when duplicate identities occur.
 */
class DuplicateIdentityError extends Error {
    constructor(identity: unknown);
}

/**
 * Raised when specific member cannot be found.
 */
class MemberNotFoundError extends Error {
    constructor(identity: unknown);
}

/**
 * Raised when max member count exceeded.
 */
class MemberOverflowError extends Error {
    constructor(identity: unknown);
}
```
