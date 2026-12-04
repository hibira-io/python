# Changelog

## Unreleased

- Live Chat's widget script now loads from `https://api.hibira.io/live-chat/w/v1.js`, Live Chat's new address. The old `https://chat.hibira.io/w/v1.js` keeps working; sites with a Content Security Policy should allow `https://api.hibira.io`.

## 0.3.0

- `WaitingRoom(fail_open=True)`: let visitors without a pass through when the waiting page doesn't answer within `fail_open_timeout` (default 1.5 s; a timeout, network error or 5xx) instead of sending them to a page that won't load. One check per room, kept 15 seconds (`WaitingRoom.reachable()`); `Decision.fail_open`, `request.state.hibira_fail_open` / `environ["hibira.fail_open"]` and `on_fail_open` report it. The ASGI middleware runs the check off the event loop.

## 0.2.0

- Chat API on `Client` and `AsyncClient`: `put_conversation`, `get_conversation`, `delete_conversation`, `add_members`, `remove_member`, `send_message`, `list_messages`, `mark_read`, `system_message`, `user_conversations`, and `chat_request` for any other call.
- `hibira.waiting_room`: `verify_pass`, `sign_user`, `waiting_room_url`, and `ASGIMiddleware` (FastAPI, Starlette) / `WSGIMiddleware` (Flask) with the same behaviour as the other Hibira waiting room packages. Tested against the shared server-signed pass.
- `hibira.livechat.user_hash` for Live Chat verified visitors.

## 0.1.0

First release.

- `Client` and `AsyncClient`: `trigger`, `trigger_batch`, `channels`, `channel_info`, `users`, `terminate_user_connections`, settings from `HIBIRA_*` environment variables.
- Channel and user auth (`authenticate_channel`, `authenticate_user`) and webhook verification (`verify_webhook`).
- Hibira Push: `push_to_interests`, `push_to_users`, `push_token`, `delete_push_user`.
- Approvals: `request_approval`, `get_approval`, `wait_for_approval`.
- `stream_to_channel` / `astream_to_channel`: stream LLM output to `useStream()` in `@hibira-io/react` and `@hibira-io/vue`, with `text_of` for OpenAI, Anthropic, OpenAI Agents SDK, LangChain / LangGraph and Gemini chunks.
- Errors: `HibiraError` base; `HTTPError` with `AuthenticationError`, `NotFound`, `PayloadTooLarge`, `RateLimited`; `ConnectionError` for network failures; `InvalidWebhook`, `ConfigError`.
- `hibira.fastapi`: channel / user auth router and webhook dependency.
