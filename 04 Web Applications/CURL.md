#webapplications #tools

Guide for every type of useful thing you can add to curl requests:

> Placeholders: `target.url` = host, `$T` = `http://target.url`. Quote URLs that contain `?`, `&`, `[]` or `{}` so the shell doesn't expand them. Related: [[HTTP Requests]], [[Headers]], [[Burp Suite]]

## Basics & output
| What | Command | Notes |
| --- | --- | --- |
| Simple GET | `curl $T` | Prints body only |
| Show response headers + body | `curl -i $T` | `-i` = include headers |
| Headers only (HEAD request) | `curl -I $T` | Fast fingerprint: Server, X-Powered-By, cookies |
| Full request + response (debug) | `curl -v $T` | `>` = sent, `<` = received, `*` = TLS/connection info |
| Trace exact bytes | `curl --trace-ascii - $T` | Shows the raw request, body included |
| Silent (no progress bar) | `curl -s $T` | Use in scripts / pipes |
| Silent but still show errors | `curl -sS $T` | |
| Fail on HTTP 4xx/5xx | `curl -f $T` | Exit code 22 instead of printing the error page |
| Save to file (your name) | `curl -o page.html $T` | |
| Save with remote filename | `curl -O $T/file.zip` | |
| Use filename from server | `curl -OJ $T/download?id=1` | Respects `Content-Disposition` |
| Dump response headers to file | `curl -D headers.txt $T` | `-D -` prints them to stdout |
| Resume a download | `curl -C - -O $T/big.iso` | |
| Limit transfer speed | `curl --limit-rate 100k $T` | |

## Request methods
| What | Command | Notes |
| --- | --- | --- |
| Any method | `curl -X PUT $T/api/user/1` | `-X` changes the verb text |
| POST (implicit) | `curl -d 'a=1' $T/login` | `-d` makes it a POST automatically |
| DELETE | `curl -X DELETE $T/api/user/1` | Test for missing authz. See [[Broken Access Control]] |
| PATCH with JSON | `curl -X PATCH -H 'Content-Type: application/json' -d '{"role":"admin"}' $T/api/user/1` | Mass-assignment testing |
| OPTIONS (allowed methods) | `curl -i -X OPTIONS $T` | Read the `Allow:` header |
| Custom/unknown verb | `curl -i -X FOOBAR $T/admin` | Verb tampering: some filters only match GET/POST |
| HEAD request | `curl -I $T` | Prefer `-I` over `-X HEAD` (the latter can hang) |
| Method override header | `curl -X POST -H 'X-HTTP-Method-Override: DELETE' $T/api/user/1` | Also `X-HTTP-Method`, `X-Method-Override` |
| Method override param | `curl -d '_method=PUT' $T/api/user/1` | Rails/Laravel style |

## Headers
| What | Command | Notes |
| --- | --- | --- |
| Add a header | `curl -H 'X-Custom: value' $T` | Repeat `-H` for more |
| Remove a default header | `curl -H 'Accept:' $T` | Header with no value = removed |
| Send an empty header | `curl -H 'X-Empty;' $T` | Semicolon = empty value |
| Headers from a file | `curl -H @headers.txt $T` | One header per line |
| Client-IP spoof headers | `curl -H 'X-Forwarded-For: 127.0.0.1' $T/admin` | Also `X-Real-IP`, `X-Client-IP`, `True-Client-IP`, `Forwarded: for=127.0.0.1` |
| Override path (proxies) | `curl -H 'X-Original-URL: /admin' $T/` | Also `X-Rewrite-URL` — can bypass front-end path ACLs |
| Referer | `curl -e 'https://target.url/admin' $T/secret` | Same as `-H 'Referer: ...'` |
| Host header | `curl -H 'Host: evil.com' $T/forgot-password` | Password-reset / cache poisoning testing |
| X-Forwarded-Host | `curl -H 'X-Forwarded-Host: evil.com' $T` | Same class of test |
| Origin (CORS test) | `curl -i -H 'Origin: https://evil.com' $T/api/me` | Reflected in `Access-Control-Allow-Origin` = misconfig. See [[CORS]] |
| Content-Type swap | `curl -H 'Content-Type: application/xml' -d @body.xml $T/api` | JSON → XML to probe for [[XXE Injection]] |
| Accept a format | `curl -H 'Accept: application/json' $T` | Some apps leak more in JSON |
| Ask for compressed + decode | `curl --compressed $T` | |
| Range request | `curl -H 'Range: bytes=0-99' $T/file` | |

## User agents
| What | Command | Notes |
| --- | --- | --- |
| Set user agent | `curl -A 'Mozilla/5.0' $T` | Same as `-H 'User-Agent: ...'` |
| Real Chrome UA | `curl -A 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Safari/537.36' $T` | Default `curl/x.y` UA is often blocked by WAFs |
| Mobile (iPhone) | `curl -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.0 Mobile/15E148 Safari/604.1' $T` | Mobile sites can run different code paths |
| Googlebot | `curl -A 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)' $T` | Some sites serve crawlers content hidden behind a login |
| No user agent | `curl -A '' $T` | Removes the header |
| UA as input field | `curl -A "test-marker-123" $T` | UA often lands in logs/admin panels unescaped — useful injection point to flag |

## Cookies & sessions
| What | Command | Notes |
| --- | --- | --- |
| Send a cookie | `curl -b 'session=abc123' $T/dashboard` | |
| Send several | `curl -b 'session=abc; role=user' $T` | Semicolon-separated |
| Save cookies to a jar | `curl -c jar.txt $T/login` | Netscape cookie-file format |
| Load + save (persist session) | `curl -b jar.txt -c jar.txt $T/next` | Carries Set-Cookie across requests |
| Login then reuse session | `curl -c jar.txt -d 'user=admin&pass=x' $T/login` then `curl -b jar.txt $T/admin` | Classic auth flow |
| Tamper a cookie value | `curl -b 'role=admin' $T/panel` | Test for trusting client-side state. See [[Session & Cookie Security]] |

## Sending data / bodies
| What | Command | Notes |
| --- | --- | --- |
| URL-encoded form (POST) | `curl -d 'user=admin&pass=secret' $T/login` | Default `Content-Type: application/x-www-form-urlencoded` |
| Auto URL-encode a field | `curl --data-urlencode 'q=a b&c' $T/search` | Encodes special chars for you |
| Body from a file | `curl -d @payload.txt $T/api` | `@-` reads from stdin |
| Keep file as-is (no newline strip) | `curl --data-binary @body.json $T/api` | Use for JSON/binary |
| Raw JSON | `curl -H 'Content-Type: application/json' -d '{"x":1}' $T/api` | |
| JSON shorthand (curl 7.82+) | `curl --json '{"x":1}' $T/api` | Sets Content-Type + Accept |
| GET with query string | `curl -G -d 'id=1' -d 'debug=1' $T/item` | `-G` moves `-d` data into the URL |
| Multipart form field | `curl -F 'name=value' $T/form` | Sets `multipart/form-data` |
| File upload | `curl -F 'file=@shell.php' $T/upload` | See [[File Upload Vulnerabilities]] |
| Upload with fake type/name | `curl -F 'file=@shell.php;type=image/png;filename=ok.png' $T/upload` | Bypass content-type / extension checks |
| PUT a file | `curl -T local.txt $T/uploads/local.txt` | WebDAV / misconfigured PUT |

## Authentication
| What | Command | Notes |
| --- | --- | --- |
| Basic auth | `curl -u admin:password $T` | Sends `Authorization: Basic ...` |
| Basic auth, prompt for pass | `curl -u admin $T` | Keeps password out of history |
| Bearer / API token | `curl -H 'Authorization: Bearer eyJ...' $T/api` | JWTs → see [[JWT]] |
| In-URL credentials | `curl 'http://admin:pass@target.url/'` | |
| Digest / NTLM / negotiate | `curl --digest -u u:p $T` · `--ntlm` · `--negotiate` | Pick the scheme the server asks for |
| Creds from .netrc | `curl --netrc $T` | Avoids creds on the command line |

## Connection, proxy & TLS
| What | Command | Notes |
| --- | --- | --- |
| Through Burp/proxy | `curl -x http://127.0.0.1:8080 -k $T` | Route traffic into [[Burp Suite]] |
| Through SOCKS proxy | `curl --socks5 127.0.0.1:9050 $T` | e.g. via a pivot/tunnel |
| Ignore TLS cert errors | `curl -k $T` | For self-signed lab certs |
| Force HTTP version | `curl --http1.1 $T` · `--http2` | Downgrade to probe smuggling. See [[Request Smuggling]] |
| Pin to a specific IP (keep Host) | `curl --resolve target.url:443:10.0.0.5 https://target.url/` | Hit one backend / vhost directly |
| Add a custom host mapping | `curl --connect-to target.url:80:10.0.0.5:80 $T` | vhost fuzzing |
| Follow redirects | `curl -L $T` | `--max-redirs N` to cap |
| Don't follow redirects | `curl $T` (default) | Inspect the 3xx + `Location` yourself |
| Set timeouts | `curl --connect-timeout 5 --max-time 20 $T` | |
| Keep trying | `curl --retry 3 --retry-delay 2 $T` | |
| Show only status code | `curl -s -o /dev/null -w '%{http_code}\n' $T` | Great for scripted enum |
| Timing breakdown | `curl -s -o /dev/null -w 'dns:%{time_namelookup} conn:%{time_connect} ttfb:%{time_starttransfer} total:%{time_total}\n' $T` | Spot slow/blind-injection timing diffs |

## Handy `-w` variables
Use with `-w '...'` to print metadata after the response:

| Variable | Meaning |
| --- | --- |
| `%{http_code}` | Response status code |
| `%{size_download}` | Bytes received (spot length-based differences) |
| `%{time_total}` | Total request time |
| `%{url_effective}` | Final URL after redirects |
| `%{redirect_url}` | Where a 3xx points |
| `%{num_redirects}` | Redirects followed |
| `%{content_type}` | Response Content-Type |
| `%{remote_ip}` | Server IP actually hit |
| `%{ssl_verify_result}` | 0 = cert valid |

## Looping & fuzzing with curl
| What | Command | Notes |
| --- | --- | --- |
| Built-in number range | `curl "$T/user/[1-50]"` | curl expands the range itself |
| Built-in list | `curl "$T/{admin,login,backup}.php"` | |
| Range with step | `curl "$T/page/[0-100:10]"` | Every 10th |
| Loop in bash | `for i in $(seq 1 100); do curl -s -o /dev/null -w "%{http_code} $i\n" "$T/id/$i"; done` | IDOR hunting. See [[Broken Access Control]] |
| From a wordlist | `while read p; do echo -n "$p "; curl -s -o /dev/null -w '%{http_code}\n' "$T/$p"; done < wordlist.txt` | Quick content discovery (prefer [[ffuf]] for real fuzzing) |

> For heavy fuzzing reach for [[ffuf]] / [[Burp Suite]]; curl is best for crafting and verifying one exact request.
