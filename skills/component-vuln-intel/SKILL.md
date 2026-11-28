---
name: component-vuln-intel
description: >-
  Online Intelligence Gathering:Always do after identifying componentsCVE/Search engine/Chinese community/GitHub PoC/Asset engine/Real-time intelligence/Dependency extensions+Switch paths when blocked.Use when a framework/component/version is identified and must search before exploit.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Online intelligence gathering (identifying components→Search the entire web immediately; results=lead/tentative, not before verification confirmed Fact)

```
🔴Identify the framework/Component/version → Must stop local scanning and immediately connect to the internet(exploit without searching=Blind injection=Violating the iron law).
🔴Execute the following sequence in full(Not optional),use{C}=Component name {V}=version replacement. Use for every stepbrowser_navigateorterminalActual access:

1.CVEVulnerability database(Must-do,Find known vulnerabilities):
  terminal: searchsploit {C} {V}
  terminal: curl -s "https://cve.circl.lu/api/search/{C}/{V}" | python3 -c "import sys,json;[print(x['id'],x.get('summary','')[:80]) for x in json.load(sys.stdin)[:10]]"
  browser_navigate: https://github.com/advisories?query={C}+{V}
  browser_navigate: https://www.cvedetails.com/google-search-results.php?q={C}+{V}&sa=Search

2.Search engine(At least execute3piece,Vulnerability Analysis+PoC):
  browser_navigate: https://www.google.com/search?q={C}+{V}+exploit+PoC+RCE+site:github.com
  browser_navigate: https://www.google.com/search?q={C}+{V}+vulnerability+exploit+Reproduce
  browser_navigate: https://www.baidu.com/s?wd={C}+{V}+vulnerability+exploit+poc+getshell
  browser_navigate: https://www.bing.com/search?q={C}+{V}+CVE+exploit+poc
  browser_navigate: https://duckduckgo.com/?q={C}+{V}+vulnerability+exploit

3.Chinese Security Community(Must-do,Many Chinese first-releases with deep analysis):
  browser_navigate: https://xz.aliyun.com/search?keyword={C}+vulnerability
  browser_navigate: https://www.seebug.org/search/?keywords={C}
  browser_navigate: https://paper.seebug.org/search/?keyword={C}
  browser_navigate: https://www.freebuf.com/search?search={C}+{V}
  browser_navigate: https://ti.qianxin.com/vulnerability?keyword={C}
  browser_navigate: https://www.anquanke.com/search?s={C}

4.GitHubSearchPoC/exploitcode(Must-do,Fetch exploit code directly):
  terminal: curl -s "https://api.github.com/search/repositories?q={C}+{V}+exploit+OR+poc+OR+CVE&sort=updated&per_page=10" | python3 -c "import sys,json;d=json.load(sys.stdin);[print(x['full_name'],x['html_url'],x.get('description','')[:60]) for x in d.get('items',[])]"
  terminal: curl -s "https://api.github.com/search/code?q={C}+RCE+OR+shell+OR+exploit+language:python&per_page=5" | python3 -c "import sys,json;d=json.load(sys.stdin);[print(x['html_url']) for x in d.get('items',[])]"
  terminal: curl -s "https://api.github.com/search/repositories?q={C}+CVE&sort=stars&per_page=5" | python3 -c "import sys,json;d=json.load(sys.stdin);[print(x['full_name'],x['stargazers_count'],'★',x.get('description','')[:50]) for x in d.get('items',[])]"
  After finding the repository: curl -s "https://api.github.com/repos/{owner}/{repo}/readme" | python3 -c "import sys,json,base64;print(base64.b64decode(json.load(sys.stdin)['content']).decode())"

5.Asset engine(find similar targets/attack surface):
  browser_navigate: https://fofa.info/result?qbase64=$(echo -n 'app="{C}"' | base64)
  browser_navigate: https://www.shodan.io/search?query={C}+{V}
  browser_navigate: https://www.zoomeye.org/searchResult?q={C}
  browser_navigate: https://search.censys.io/search?resource=hosts&q=services.software.product:{C}

6.Real-time intelligence(Latest0day/In the wild):
  browser_navigate: https://x.com/search?q={C}+CVE+OR+0day+OR+exploit&f=live
  browser_navigate: https://www.reddit.com/r/netsec/search/?q={C}&sort=new&t=month
  browser_navigate: https://www.exploit-db.com/search?q={C}

7.Extension chain(Must-do): Search completed{C}After,Extract its dependency list(package.json/pom.xml/requirements.txt/go.mod)→Repeat for each dependency1-6

🔴Search blocked handling sequence(Encountered403/CAPTCHA/Empty result/timeout→Execute in order, never give up):
  ①SwitchUA: curl -H "User-Agent: Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" "{URL}"
  ②Jinareader: browser_navigate: https://r.jina.ai/{OriginalURL}
  ③GoogleCache: browser_navigate: https://webcache.googleusercontent.com/search?q=cache:{Domain}+{Keyword}
  ④Archive: browser_navigate: https://web.archive.org/web/{URL}
  ⑤GitHub APIAlternative(GitHubPage blocks butAPInot blocked): Use item No. above4Step by stepcurlCommand
  ⑥Switch engine: GoogleIntercept→ExecuteBing/DuckDuckGo/Baidu; Baidu block→ExecuteGoogle/Bing
  ⑦go through proxy: Press `proxy-tool-bootstrap` Sequence acquisitionSOCKS5Retry after proxy
  Still no results after all attempts blocked→Write negativeFact"Searched{C} {V}No public vulnerabilities across all channels"→Transfer `zero-day-discovery`
```

