# Specification: googleapiclient.http Module

**Version**: Based on google-api-python-client v2.188.0
**Module**: `googleapiclient/http.py`
**Size**: 1,962 lines, 68,241 bytes
**Purpose**: HTTP request handling with media upload/download support for Google APIs

---

## 1. Module Overview

This module implements HTTP request execution with:
- Resumable media uploads (Google's Resumable Upload Protocol)
- Chunked media downloads (HTTP Range Requests - RFC 7233)
- Automatic retry with exponential backoff
- Batch request execution (multiple requests in single HTTP call)
- Mock infrastructure for testing

**Design Pattern**: Command pattern - all request objects support `execute()` method

**Key Dependencies**:
- `httplib2`: HTTP transport
- `googleapiclient.errors`: HttpError, BatchError, ResumableUploadError, InvalidChunkSizeError
- `googleapiclient.model`: JsonModel for response processing
- `googleapiclient._auth`: Credential management

---

## 2. Constants and Configuration

```python
DEFAULT_CHUNK_SIZE = 100 * 1024 * 1024  # 100 MB
MAX_URI_LENGTH = 2048
MAX_BATCH_LIMIT = 1000
_TOO_MANY_REQUESTS = 429
DEFAULT_HTTP_TIMEOUT_SEC = 60
_LEGACY_BATCH_URI = "https://www.googleapis.com/batch"
```

---

## 3. Retry Logic and Error Handling

### 3.1 Retry Decision: `_should_retry_response(resp_status, content)`

**Retry on**: 5xx errors, 429 (Too Many Requests), 403 with specific rate limit reasons

**403 Handling**: Parse JSON response to extract error reason. Search in order: `data["error"]["errors"]`, `data["error"]["status"]`, `data["error"]["message"]`. If reason is list, take first element's `["reason"]`. Only retry if reason is `"userRateLimitExceeded"` or `"rateLimitExceeded"`. Return False on JSON parse failure or empty content.

### 3.2 Retry Execution: `_retry_request(...)`

**Backoff**: `sleep_time = rand() * 2^retry_num` seconds before each retry

**Retry on exceptions**: ssl.SSLError, socket.timeout, ConnectionError, OSError with errno in {WSAETIMEDOUT, ETIMEDOUT, EPIPE, ECONNABORTED, ECONNREFUSED, ECONNRESET}, httplib2.ServerNotFoundError

**Behavior**: Execute request up to `num_retries + 1` times. If all retries fail with exception, raise the exception. If response received, check `_should_retry_response()`. Return (resp, content) even if final status is 5xx (caller must check).

---

## 4. Progress Tracking

### MediaUploadProgress / MediaDownloadProgress

Identical classes tracking bytes transferred. Store `resumable_progress` and `total_size`.

**progress() method**: Returns `float(resumable_progress) / float(total_size)` as 0.0-1.0. Returns 0.0 if total_size is None or zero.

---

## 5. MediaUpload Class Hierarchy

### 5.1 MediaUpload (Abstract Base)

**Interface**: Subclasses must implement `chunksize()`, `getbytes(begin, end)`, `stream()`. Default implementations return: mimetype="application/octet-stream", size=None, resumable=False, has_stream=False.

**Serialization**: `to_json()` serializes `__dict__` plus `_class` and `_module` fields. `new_from_json()` deserializes by importing class and calling its `from_json()` method. Optional `strip` parameter in `_to_json()` excludes specified fields.

### 5.2 MediaIoBaseUpload

Wraps io.Base stream. Constructor seeks to end to determine size. Validates chunksize is -1 or > 0 (raise InvalidChunkSizeError). Implements getbytes() via seek+read. Returns True for has_stream(), returns wrapped fd for stream(). Not serializable (raises NotImplementedError).

### 5.3 MediaFileUpload

Extends MediaIoBaseUpload, opens file from path. Auto-detects mimetype using `mimetypes.guess_type()`, defaults to "application/octet-stream". Closes file descriptor in `__del__()`. Serializable: strips `_fd` field, reconstructs by reopening file.

### 5.4 MediaInMemoryUpload

Wraps bytes in BytesIO and passes to MediaIoBaseUpload. Deprecated in favor of direct MediaIoBaseUpload usage.

---

## 6. Media Download

### MediaIoBaseDownload

Downloads in chunks using HTTP Range Requests. Initializes with output fd, HttpRequest, and chunksize. Copies request headers excluding "accept", "accept-encoding", "user-agent" (case-insensitive).

**next_chunk() algorithm**:
1. Set Range header: `"bytes={progress}-{progress+chunksize-1}"`
2. Execute request via `_retry_request()`
3. On 200/206: Update progress, write content to fd, parse total_size from content-range or content-length, set done=True if complete, return (MediaDownloadProgress, done)
4. On 416 (zero-byte file): Parse content-range for total_size, set done=True if size==0, return progress
5. Update URI if content-location header differs
6. Raise HttpError for other status codes

---

## 7. HttpRequest Class

### 7.1 State

Stores http, postproc, uri, method, body, headers, methodId, resumable (MediaUpload or None). Tracks resumable upload state: resumable_uri, resumable_progress, _in_error_state. Maintains response_callbacks list and retry stubs (_rand, _sleep).

### 7.2 execute()

**Resumable path**: Loop calling next_chunk() until body returned.

**Non-resumable path**:
1. Set content-length if missing
2. If URI length > MAX_URI_LENGTH and method==GET: Convert to POST with x-http-method-override header, move query to body
3. Call `_retry_request()`
4. Invoke response_callbacks
5. Raise HttpError if status >= 300
6. Return postproc(resp, content)

### 7.3 next_chunk() - Resumable Upload

**Initial request** (resumable_uri==None): Send request with X-Upload-Content-Type and X-Upload-Content-Length headers. Extract resumable_uri from Location header in 200 response. Raise ResumableUploadError on failure.

**Error recovery** (_in_error_state==True): Send empty PUT with Content-Range: "bytes */size" to query upload status.

**Chunk upload**:
1. Get data via resumable.stream() or resumable.getbytes()
2. For streams: Use _StreamSlice wrapper for chunking, or seek+read for single chunk (chunksize==-1)
3. For getbytes: Short read implies EOF, update size
4. Set Content-Length and Content-Range headers (skip Content-Range if chunk_end==-1 for empty files)
5. Retry upload with custom loop: sleep on retry, catch all exceptions to set _in_error_state
6. Call _process_response()

**_process_response()**: On 200/201 return (None, postproc(resp, content)). On 308 parse Range header to update resumable_progress, return (MediaUploadProgress, None). Otherwise set _in_error_state and raise HttpError.

### 7.4 Serialization

Serialize all fields except http, postproc, _rand, _sleep. Serialize resumable via its to_json(). Deserialize by reconstructing HttpRequest with fields from JSON.

---

## 8. Batch Request Execution

### BatchHttpRequest

**Purpose**: Combine multiple HttpRequest objects into single multipart/mixed HTTP request.

### 8.1 State Management

Maintains mappings: _requests (id→HttpRequest), _callbacks (id→callback), _responses (id→(resp,content)). Tracks insertion order in _order list. Auto-generates request IDs starting from 1, skipping conflicts. Generates UUID-based _base_id for Content-ID headers on first use. Tracks refreshed credentials by id(creds) to avoid duplicate refreshes.

### 8.2 add()

Validates batch size < MAX_BATCH_LIMIT. Rejects resumable uploads (raise BatchError). Generates request_id if None. Checks uniqueness (raise KeyError). Stores request, callback, and appends to _order.

### 8.3 execute()

**Main flow**:
1. Find http object from requests if not provided
2. Refresh credentials if invalid
3. Call _execute() to send batch
4. Collect 401 responses, refresh their credentials, re-execute in second batch
5. Process all responses: call postproc, handle HttpError, invoke per-request and global callbacks

**_execute() serialization**:
- Create MIMEMultipart("mixed") with suppressed headers
- For each request: serialize to application/http MIME part with Content-ID header
- Send POST to _batch_uri with multipart body
- Parse multipart response
- Deserialize each part to (resp, content) and store in _responses

### 8.4 Request Serialization

Construct HTTP/1.1 status line with path+query. Create MIMENonMultipart with content-type. Apply credentials. Copy headers (exclude content-type). Add Host header. Set payload and content-length. Serialize with Generator (maxheaderlen=0).

### 8.5 Response Deserialization

Parse status line for protocol, status, reason. Use FeedParser to parse headers and body. Create httplib2.Response with headers plus status field. Set resp.reason and resp.version. Extract content after "\r\n\r\n".

### 8.6 Content-ID Format

Encode: `"<{uuid} + {urllib.parse.quote(id_)}>"` with whitespace around '+' for RFC2822 line folding.
Decode: Validate '<' and '>' brackets and '+' separator, extract and unquote id.

### 8.7 Credential Refresh

Extract credentials from request.http or global http. Refresh once per credential object (track by id). Apply to request headers only if using global http (otherwise applied during serialization).

---

## 9. Utility Classes and Functions

### _StreamSlice

Wraps stream to limit reads to chunk boundary. Seeks to begin on init. On read(n), calculates max readable as `end - current_position`, caps n at this value.

### set_user_agent(http, user_agent)

Wraps http.request to prepend user_agent to existing user-agent header or set if absent.

### tunnel_patch(http)

Wraps http.request to convert PATCH to POST with x-http-method-override header. Warns if OAuth 1.0 detected in authorization header.

### build_http()

Creates httplib2.Http with timeout from socket.getdefaulttimeout() or DEFAULT_HTTP_TIMEOUT_SEC. Excludes 308 from redirect_codes (Google uses for resumable uploads). Handles AttributeError for old httplib2 versions.

---

## 10. Mock/Testing Infrastructure

### HttpRequestMock

Minimal mock implementing execute() which calls postproc(resp, content). Creates default 200 OK response if resp is None.

### RequestMockBuilder

Callable mapping methodId to (resp, content, optional_expected_body). Validates body against expected_body if provided (both as dicts after JSON parsing). Returns HttpRequestMock for matched methodId. On mismatch: raise UnexpectedMethodError if check_unexpected==True, else return mock with empty JSON.

### HttpMock

Stores response data from file (if provided) and headers. On request(), saves request parameters and returns (httplib2.Response(headers), data).

### HttpMockSequence

Pops (headers, body) tuples from iterable on each request(). Records all requests in request_sequence. Handles special content values: "echo_request_headers", "echo_request_headers_as_json", "echo_request_body", "echo_request_uri".

---

## 11. Protocol Details

### Content-Range Headers

**Upload**: `"bytes {start}-{end}/{total}"` or `"bytes */{total}"` (query status) or `"bytes {start}-{end}/*"` (unknown size)

**Download request**: `"bytes={start}-{end}"`

**Download response**: `"bytes {start}-{end}/{total}"` or `"bytes */{total}"` (416 for zero-byte file)

### Resumable Upload State Machine

1. **Initial**: Send request with X-Upload-Content-Type/Length → receive 200 + Location → transition to Uploading
2. **Uploading**: Send chunk with Content-Range → 308 + Range (continue) or 200/201 (done) or error → Error Recovery
3. **Error Recovery**: Send empty PUT with Content-Range: "bytes */size" → receive Range to resume or 200/201 if already complete

### Batch Request Format

Multipart/mixed with application/http parts. Each part has Content-ID header with UUID + request_id. Status line format: "{method} {path}?{query} HTTP/1.1".

### Long GET Conversion

URIs > 2048 chars converted to POST: set method=POST, add x-http-method-override=GET and content-type=application/x-www-form-urlencoded, move query to body.

---

## 12. Edge Cases and Limitations

1. **Batch requests**: Cannot contain resumable uploads
2. **MediaIoBaseUpload**: Not serializable (file descriptors)
3. **308 status**: Excluded from httplib2 redirects (used by Google for resumable uploads)
4. **Legacy batch endpoint**: Deprecated (logs warning)
5. **OAuth 1.0 + tunnel_patch**: Incompatible (signature invalidated by method change)
6. **Platform-specific errno**: Socket error codes differ Windows/Unix
7. **Empty file upload**: chunk_end=-1, Content-Range header omitted
8. **Unknown upload size**: Use size="*" in Content-Range
9. **Retry returns 5xx**: Final 5xx response returned after retry exhaustion (not exception)
10. **Zero-byte download**: Returns 416 with content-range "bytes */0"

---

## 13. Testing Requirements

**Core scenarios**: Retry logic (5xx, 429, 403 rate limits), exception handling (SSL, socket, connection), exponential backoff timing, 403 with non-rate-limit reasons.

**Resumable upload**: State transitions, error recovery, empty PUT status query, empty file (chunk_end=-1), unknown size, progress tracking.

**Download**: Range requests, Content-Location redirects, zero-byte files (416), content-range parsing.

**Batch**: Multipart serialization/deserialization, Content-ID encoding/decoding, credential refresh, 401 retry, mixed success/failure.

**Edge cases**: Long GET→POST conversion, MediaFileUpload serialization, mock body validation.

---

## 14. Dependencies

**googleapiclient.errors**: HttpError, BatchError, ResumableUploadError, InvalidChunkSizeError, UnexpectedBodyError, UnexpectedMethodError

**googleapiclient._auth**: get_credentials_from_http(), apply_credentials(), refresh_credentials(), is_valid()

**googleapiclient.model**: JsonModel

**googleapiclient._helpers**: positional() decorator

---

## 15. Protocol References

- HTTP/1.1: RFC 7230-7235
- HTTP Range Requests: RFC 7233
- Google Resumable Upload: https://developers.google.com/drive/api/guides/manage-uploads#resumable
- MIME Multipart: RFC 2046
- Content-ID Headers: RFC 2822

---

## Compression Analysis

**Original Implementation**: 1,962 lines, 68,241 bytes
**This Specification**: 324 lines, 14,223 bytes
**Compression Ratio**: 4.8x (bytes), 6.1x (lines)

This specification provides complete behavioral description sufficient for faithful reimplementation while eliminating code duplication and obvious details. Focus is on non-trivial algorithms, edge cases, and protocol requirements.

---

**End of Specification**
