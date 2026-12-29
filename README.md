# aichat

A chat client for OpenAI-compatible HTTP servers that serve local models
(llama-server, Ollama, LM Studio, vLLM). Written in Blood. Three front ends over
one client library: a terminal REPL, a windowed GUI, and a browser front end
served by a small proxy. A mock model server is included so the front ends can
be tested without a real model.

## Layout

Sources live in `src/` (the package root).

| File | What it holds |
| --- | --- |
| `api.blood` | client library: `Config`, `chat` (buffered and SSE streaming), request building, bearer key |
| `main.blood` | terminal REPL and one-shot prompt |
| `gui.blood` | windowed front end (worker task + shared slot, streaming into the transcript) |
| `web.blood` | HTTP proxy + single-page front end (key field, Enter-to-send) |
| `mock.blood` | stand-in model server for tests and smoke runs |
| `api_tests.blood`, `gui_tests.blood`, `web_tests.blood`, `server_tests.blood` | 29 tests |

## Toolchain

The GUI needs `wgpu-native` headers and library in the system search paths
(`/usr/local/include/webgpu/{webgpu,wgpu}.h`, `/usr/local/lib/libwgpu_native.so`).
Without them the build still succeeds but prints
`ui linux: built without the wgpu-native v29 renderer` and the window cannot
render. A prefix outside those paths is refused by Blood's package-root check,
so install into `/usr/local` (see `pkg/ui/README.md` in the Blood repo).

## Build

```sh
cd ~/Documents/Strata/Workspace/aichat/src
BLOOD_CC=clang-21 blood build aichat.main      -o /tmp/aichat-cli    --release
BLOOD_CC=clang-21 blood build aichat.gui.main  -o /tmp/aichat-gui    --release
BLOOD_CC=clang-21 blood build aichat.web.main  -o /tmp/aichat-web    --release
BLOOD_CC=clang-21 blood build aichat.mock.main -o /tmp/aichat-mock   --release
```

`blood check`, `blood lint`, `blood test` gate the same sources (29 tests).

## Run

Terminal, one turn:

```sh
/tmp/aichat-cli --url http://127.0.0.1:8080/v1 --model llama --no-stream "hello"
```

Terminal REPL (no prompt): `/help /reset /sys TEXT /model NAME /url /stream on|off
/temp X /tokens N /history /exit`. Flags: `--url` (`--base`), `--model`, `--key`,
`--system`, `--temp`, `--tokens`, `--stream`, `--no-stream`; each has an env
fallback (`OPENAI_BASE_URL`, `OPENAI_MODEL`, `OPENAI_API_KEY`, `OPENAI_SYSTEM`).

Window:

```sh
env -u WAYLAND_DISPLAY DISPLAY=:0 OPENAI_BASE_URL=http://127.0.0.1:8080/v1 /tmp/aichat-gui
```

The input box shows `Type a message, Enter to send` while empty, **Enter sends**
(the binding is attached to the field node), `Send`/`Clear` sit beside it, and
`Maximize` (fullscreen toggle) and `Close` (quit) sit in the header. The
transcript is drawn **newest first** (the streaming draft leads, then the newest
history row), so the newest reply is visible without scrolling. Window buttons
(minimize, maximize, close) come from the window manager: as an X11 client under
GNOME/mutter the titlebar has them. As a Wayland client, mutter does not offer
the `xdg-decoration` manager, so the window is undecorated. Minimize is not
available from inside the app: `ui` exposes only `Quit` and `Fullscreen`.
Pass `--demo` to open the window with prefilled transcript rows.

Browser:

```sh
env OPENAI_BASE_URL=http://127.0.0.1:8080/v1 OPENAI_MODEL=llama OPENAI_API_KEY=sk-... /tmp/aichat-web
# prints: open http://127.0.0.1:PORT/ in a browser
```

The page has a key field (saved in `localStorage`, `show` toggles it) and sends
it as the `X-Api-Key` header; the proxy types it into the bearer token for the
upstream request. Keys with spaces, control bytes, or non-ASCII are refused with
`400 bad_key` before any request leaves. The web front end takes env vars only,
not flags.

Mock server (for tests, demos, and key checks):

```sh
/tmp/aichat-mock            # prints mock model server at http://127.0.0.1:PORT/v1
```

It echoes `you said: <text>` and replies with the bearer token when the last
message is `key check?`.

## Smoke recipe

```sh
/tmp/aichat-mock                                  # note the printed port
/tmp/aichat-cli --url http://127.0.0.1:PORT/v1 --model mock --no-stream "hello"
env OPENAI_BASE_URL=http://127.0.0.1:PORT/v1 OPENAI_MODEL=mock /tmp/aichat-web
curl -X POST -H 'Content-Type: application/json' \
  -d '{"model":"mock","messages":[{"role":"user","content":"ping"}]}' http://127.0.0.1:WEBPORT/chat
# {"reply":"you said: ping","model":"mock"}
```

The browser body must include `model` (`ChatRequest` requires `model` and
`messages`), otherwise the proxy answers `400 bad_json`.

## Status and known limits

* Verified: 29/29 tests, `blood check` ok, `blood lint` clean (one pre-existing
  advisory on `aichat.serve_loopback`), all four binaries build, CLI buffered and
  streaming replies, web page + proxy + key forwarding + key rejection over real
  loopback sockets, GUI window rendering with placeholder, Enter-to-send, and the
  header buttons.
* The GUI shows status text (`thinking...`, server errors) but not token counts,
  `finish_reason == "length"` truncation, or `usage` from the reply.
* `max_tokens` is omitted when `--tokens 0`, letting the server choose.
