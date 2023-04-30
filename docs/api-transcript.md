# Captured API transcript

Recorded on 2026-11-09 against the Docker Compose stack (`docker compose up
--build`: gunicorn 26.2, Django 5.2.19, PostgreSQL 16) on host port 8730,
after `createsuperuser` for a user `demo` and `createapplication` for
"GreetingApi Client". Every block is the literal output of the command above
it. The demo password lives in `$DEMO_PASSWORD` and the issued token in
`$TOKEN`; neither is written down here.

## 1. Health check, no token required

```console
$ curl -s -i http://127.0.0.1:8730/healthz
HTTP/1.1 200 OK
Server: gunicorn
Date: Mon, 09 Nov 2026 11:09:36 GMT
Connection: close
Content-Type: application/json
X-Frame-Options: DENY
Content-Length: 34
X-Content-Type-Options: nosniff
Referrer-Policy: same-origin
Cross-Origin-Opener-Policy: same-origin

{"status": "ok", "database": "ok"}
```

## 2. The greeting endpoint refuses a request without a token

```console
$ curl -s -X POST http://127.0.0.1:8730/greeting -H 'Content-Type: application/json' -d '{"greeting": "Hello"}'
{"error": "A valid bearer token is required"}
```

## 3. Sign in with the wrong password

```console
$ curl -s -X POST http://127.0.0.1:8730/signin -H 'Content-Type: application/json' -d '{"username": "demo", "password": "wrong"}'
{"error": "User did not authenticate"}
```

## 4. Sign in and keep the bearer token

```console
$ TOKEN=$(curl -s -X POST http://127.0.0.1:8730/signin -H 'Content-Type: application/json' -d "{\"username\": \"demo\", \"password\": \"$DEMO_PASSWORD\"}" | python3 -c 'import json, sys; print(json.load(sys.stdin)["access_token"])')
$ echo ${#TOKEN}
30
```

## 5. Greet with "Hello", the special case

```console
$ curl -s -X POST http://127.0.0.1:8730/greeting -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"greeting": "Hello"}'
{"message": "Goodbye!"}
```

## 6. Any other greeting

```console
$ curl -s -X POST http://127.0.0.1:8730/greeting -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"greeting": "good morning"}'
{"message": "Greeting received!"}
```

## 7. Matching ignores case and surrounding whitespace

```console
$ curl -s -X POST http://127.0.0.1:8730/greeting -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"greeting": "  HELLO  "}'
{"message": "Goodbye!"}
```

## 8. A JSON array is rejected, not a 500

```console
$ curl -s -X POST http://127.0.0.1:8730/greeting -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '[1, 2]'
{"error": "Invalid JSON data"}
```

## 9. A missing field is rejected

```console
$ curl -s -X POST http://127.0.0.1:8730/greeting -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{}'
{"error": "Field 'greeting' must be a non-empty string"}
```

## 10. Only POST is accepted

```console
$ curl -s http://127.0.0.1:8730/greeting -H "Authorization: Bearer $TOKEN"
{"error": "Only POST requests are allowed"}
```

## 11. What was persisted

```console
$ docker compose exec api python manage.py shell -c "from core.models import Greeting; [print(g.created_at.isoformat(timespec='seconds'), repr(g.greeting)) for g in Greeting.objects.all()]"
13 objects imported automatically (use -v 2 for details).

2026-11-09T11:09:36+00:00 '  HELLO  '
2026-11-09T11:09:36+00:00 'good morning'
2026-11-09T11:09:36+00:00 'Hello'
```
