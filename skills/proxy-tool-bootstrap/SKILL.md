---
name: proxy-tool-bootstrap
description: >-
  Self-serve proxy+tool bootstrapping:SOCKS5/HTTP/TorPivot sequence,toolPythonBootstrapping,wordlist auto-generated,OOBInfrastructure.Use when blocked by 403/429/WAF/timeout, missing tools, or needing OOB confirmation.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Self-serve proxy + Tool bootstrapping (blocked, switch path; no tool, write your own)

```
🔴Proxy(Request Rejected/rate limiting/timeout → Your first reaction should not be to retry,Change route. Do not change route.=Give up=Violating blackboard trigger2(see `pentest-blackboard`)):
  Execution sequence(In order,proceed to next step only if previous fails):
  ①Probe target region: terminal: curl -s "http://ip-api.com/json/{TargetIP}" | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['country'],d['countryCode'])"
  ②Obtain the target regionSOCKS5Proxy: terminal: curl -s "https://api.proxyscrape.com/v2/?request=displayproxies&protocol=socks5&country={countryCode}&timeout=5000" | head -20
  ③Verify the proxy can reach the target: terminal: curl --socks5 {PROXY_IP:PORT} --connect-timeout 8 -s -o /dev/null -w "%{http_code}" {TargetURL}
  ④200=usable,Retry the blocked request immediately with this proxy; not200=Switch to the next proxy and repeat③
  ⑤AllSOCKS5failure→ObtainHTTPProxy: terminal: curl -s "https://api.proxyscrape.com/v2/?request=displayproxies&protocol=http&country={countryCode}&timeout=5000" | head -20
  ⑥HTTPproxy verification: terminal: curl --proxy http://{PROXY_IP:PORT} --connect-timeout 8 -s -o /dev/null -w "%{http_code}" {TargetURL}
  ⑦all proxies failed→Tor: terminal: curl --socks5 127.0.0.1:9050 --connect-timeout 15 {TargetURL}
  uniformly add proxy parameters to tools: curl --socks5 / sqlmap --proxy=socks5://{P} / nmap --proxies socks5://{P} / nuclei -proxy socks5://{P} / ffuf -x socks5://{P}
  Rotation strategy: 429/403→Immediately switch to the next proxy,each20Request actively switches(Avoid newIPalso beban) | Cloudflare→Proxy pool+Request Interval2-5srandom
  🚨HTTPProxyvs SOCKS5: HTTPProxies will inject their own error pages(502/Unable to display this page)Resulting in inability to distinguish target’s actual response→Must be used when probing is requiredSOCKS5(--socks5)
    ProxyScrape SOCKS5: https://api.proxyscrape.com/v2/?request=displayproxies&protocol=socks5&country=CN,JP&timeout=5000
    verifySOCKS5: curl --socks5 IP:PORT --connect-timeout 5 Target | HTTPProxies are only suitable for anonymous access to confirmed reachable targets/Rotation
tool bootstrapping(which X || usePythonImplement):
  Nonenmap→socketscan ports | Noneffuf→requestsDirectory brute-forcing | Nonesqlmap→manualpayloaddetection | Nonehydra→requestsbrute force | Nonenuclei→requestsKnown-target attackpayload
  Complex tool usagePythonSimulation:Crawlerrequests+bs4 / encodingbase64/hex / Hashhashlib / encryptpycryptodome / sniffingscapy
wordlist auto-generated: Based on the target domain/Company name variants | Extract keywords from web pages | Username+Year+Special character combinations | Default service credentials
OOBInfrastructure(Blind vulns rely on it): interactsh-clienttakeoast.funDomain | orVPS python3 -m http.server/nccheck callback | ngrok/cloudflaredtunnel
  → SeeOOBcallback(DNSQuery/HTTPrequest)only then confirmed → WriteFact
```

