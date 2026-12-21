# API Client Configuration Guide

This guide documents how the StellarSend frontend HTTP client is configured, including request/response interceptors, error normalization, and retry logic.

## Base Configuration

Defined in [`src/lib/api.ts`](../src/lib/api.ts):

- **Base URL:** `import.meta.env.VITE_API_URL || 'http://localhost:8080'`
- **Timeout:** `30_000` ms (30 seconds)
- **Default Headers:**
  - `Content-Type: application/json`
  - `Accept: application/json`

The shared `AxiosInstance` is created via `createApiClient()` and exported as `apiClient`. All typed API modules (`accountApi`, payment, subscription, batch, and escrow endpoints) route through the internal `request<T>(config)` helper, which unwraps both `{ data: T }` and plain `T` response shapes.

## Interceptors

### Request Interceptor (Auth Token Injection)

Before each outgoing request, the request interceptor reads `stellarsend_token` from `localStorage`:

```ts
const token = localStorage.getItem('stellarsend_token')
if (token && config.headers) {
  config.headers.Authorization = `Bearer ${token}`
}
```

If a token is present, it is attached as a `Bearer` token in the `Authorization` header.

### Response Interceptor (Error Normalization)

Successful responses pass through unchanged. Rejected responses are normalized by `normalizeApiError(error)` into an `ApiRequestError` instance (a subclass of `Error` implementing `ApiError`):

- **`message`:** Prefers `error.response?.data?.message`, falling back to `error.message`, then `'An unexpected error occurred'`.
- **`code`:** Prefers `error.response?.data?.code`. If absent and HTTP status is `404`, normalizes to `'NOT_FOUND'`; otherwise defaults to `'UNKNOWN_ERROR'`.
- **`details`:** Preserves `error.response?.data?.details` (field-level validation errors) when provided.

Returning a real `Error` subclass ensures `error instanceof Error` and `error instanceof ApiRequestError` behave reliably in React Query hooks and error boundaries.

## Retry Logic

### React Query Global Retry Predicate

Defined in [`src/lib/queryRetry.ts`](../src/lib/queryRetry.ts) (`shouldRetryQuery(failureCount, error)`):

- **No retry on 404 / Not Found:** Returns `false` if `error instanceof ApiRequestError` and either `error.code === 'NOT_FOUND'` or `error.message.includes('not found')`.
- **Retry budget:** For all other errors, retries while `failureCount < 2` (up to 2 retries after the initial failure).

### Component-Level Hook Retry (`useRetry`)

For imperative actions outside React Query, `src/hooks/useRetry.ts` provides a reusable retry helper with configurable retry attempts and backoff.
