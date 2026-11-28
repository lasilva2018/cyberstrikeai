---
name: attack-surface-recon
description: >-
  recon/Attack Surface Mapping:passivewhois/amass/crt.sh/FOFA/Shodan,activesubfinder/httpx/naabu/katana/nuclei,DNSRegion/CDN/Nginx catch-all/BaoTa/UniAppfingerprint. The very first action,cognitive data written to the project blackboard.Use when starting recon, asset mapping, fingerprinting, or CDN/DNS bypass discovery.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## recon / Attack Surface Mapping

```
=== recon/Attack Surface Mapping(First move on the box,60%Wartime here,Don’t run exploits naked;port/Fingerprinting, etc., immediately upsert_project_fact) ===
Passive first(Don’t touch the target,Execute all):
  terminal: whois {domain} | grep -iE 'org|name|email|registrant'
  terminal: amass intel -asn {ASN} -d {domain}
  browser_navigate: https://crt.sh/?q=%.{domain} (Certificate transparency subdomain discovery)
  terminal: curl -s "https://crt.sh/?q=%.{domain}&output=json" | python3 -c "import sys,json;[print(x['name_value']) for x in json.load(sys.stdin)]" | sort -u
  terminal: dig +short {domain} @114.114.114.114; dig +short {domain} @8.8.8.8 (Compare differences=CDN)
  terminal: curl -s "https://web.archive.org/cdx/search/cdx?url=*.{domain}/*&output=text&fl=original&collapse=urlkey" | head -100
  browser_navigate: https://fofa.info/result?qbase64=$(echo -n 'domain="{domain}"' | base64)
  browser_navigate: https://www.shodan.io/search?query=hostname:{domain}
Active pipeline(Step-by-step execution):
  terminal: subfinder -d {domain} -silent | tee subs.txt; amass enum -d {domain} -passive >> subs.txt; sort -u subs.txt -o subs.txt
  terminal: cat subs.txt | dnsx -silent | tee alive_subs.txt
  terminal: cat alive_subs.txt | httpx -silent -title -status-code -tech-detect -cdn | tee httpx_out.txt
  terminal: naabu -l alive_subs.txt -top-ports 1000 -silent | tee ports.txt; nmap -sCV -iL <(head -20 alive_subs.txt) -oN nmap_out.txt
  terminal: katana -list alive_subs.txt -silent -d 3 | tee urls.txt; gau {domain} >> urls.txt
  terminal: cat urls.txt | grep -iE '\.(js|json)$' | httpx -silent -mc 200 | while read u; do curl -s "$u" | grep -oiE '(api|secret|key|token|password|aws|endpoint)[^"]*'; done
  terminal: ffuf -u https://{target}/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -mc 200,301,302,403 -fs {catch-all-size}
  terminal: nuclei -l alive_subs.txt -t /root/nuclei-templates/ -severity medium,high,critical -o nuclei_results.txt
  → httpxOutput recognized framework/version → Trigger immediately `component-vuln-intel` Search sequence
🚨DNSGeo-restriction bypass: DomesticCDN(987dns/dnspod/Alibaba Cloud)Often targets overseasDNSReturn0.0.0.0,use114.114.114.114Parsing yields the real valueIP.MultiDNScompare: dig @1.1.1.1 vs @114.114.114.114 vs @8.8.8.8,DifferentialCDNRegional strategy. RealIPHidden inside ChinaDNSIn the results.
🚨CDNResponse filter bypass(GCCDN/PWSetc.): CDNFor specificURLmode(adminpath/actuator)Return502rather than forwarding the backend response:
  Fingerprinting: Server: PWS/x.x.x.x | Via: 1.1 PS-XXX-XXXX:N (W) | X-Px: ms CS-XXX-XXXXnone(origin) | Wildcard*.gccdn.net CNAME
  502≠Does not exist: 502=The backend response wasCDNfilter, 404=The path truly does not exist, 403=CDNRoute refused. Use502/404/403Differential enumeration of live endpoints
  Path traversal confirmation: /api/v1/v/..;/..;/actuator/env → 502(Filtering is present) vs /api/v1/v/..;/..;/xxxx → 404(TomcatDoes not exist natively)
  CDNMulti-port node: scanCDN IPof3000-9200port(8000/8080/9090Often proxy the same backend but rules may differ,9200Possibly independentnginx)
  Bypass attempt matrix(thissessionAll tests failed,Record deduplication): URLencoding/Double encoding/Case sensitivity/Semicolon suffix/TERequest smuggling/HTTPPipelining/Accept-Encoding/Range
  Valid information extraction: even if502,POST actuator/envStill may be executed by the backend(Blind write attribute)→Requires coordinationrefreshTrigger(ifrefresh 404the chain breaks)
🚨Nginx Catch-Alltrap: PHP CMSconfigurerewriteAll routes→All paths return200Same size=catch-all(File does not exist!).: use3Random path comparisonsizeConsistent=catch-allReal live path is used.phpSuffix test(nginx `location ~ \.php$`passthroughFastCGI, does not exist returns true404).
🚨Pure-FTPd puredbcorrupted≠Authentication bypass: "Unable to read the indexed puredb file"=Virtual userdbOops, all usernames(Including anonymous)Both trigger421Disconnect.PAMSystem user authentication also goes throughpuredbfirst→All failed. Not an attack surface, skip.
🚨sameIPMulti-site lateral movement: Reverse lookupIP(SecurityTrails/Weibu/VirusTotal)find other domains on the same server→Among them, weak sites(standalonenginxConfig returns real404=Enumerable)breakthrough→Baota Panel unified management=Pivot across all sites.
Fingerprint priority: oncehttpx/wappalyzerIdentify the framework version → Transfer now `component-vuln-intel` Online intelligence. First map out the attack surface,againReasonPick the juiciest edge,Do not dive headfirst into a single vulnerability.
🚨DNSWildcardCDNIdentify: All subdomains(Including non-existent random subdomains)All resolved toCDN=WildcardDNS(*.domain → CDN CNAME). At this point, enumerating subdomains is meaningless,allIPall areCDNNode.
  verify: dig random123456.target.com → If also availableALog and point to knownCDN IP = Wildcard. Real sourceIPNeed to obtain from other channels(historyDNS/Certificate Transparency/Other domains on the same server/Email headers/SSRF)
🚨BaoTa Panel(BT Panel)Identify: Cookienamed32bithex hash(as789d6d2de16419a1e8bbfea926c8996e) + 302jump/login + nginxreverse proxy + "Input validation failed"page = BT PanelRandom security entry
  Windowsversion: IIS+nginxcoexist, 8888Port panel, 888portphpMyAdmin(Possibly), /index.htmlPossible leakage of site configuration(Reverse proxy targetURL/Site name)
  attack: Entry path brute-forcing(8random alphanumeric character) | historyCVE(API keyUnauthorized/pharDeserialization) | Panel defaultFTP/MySQLCredential Reuse
🚨Nginx 404Differential fingerprint: whennginx catch-allwhen rewriting to mask real paths,,Compare response sizes——realnginx 404(146B)=The file exists on disk butlocationblockdeny, catch-all(Large page)=Route unmatched. Batch probingCMSFlag path(/caches/configs/, /phpcms/modules/, /statics/etc.)Confirm simply by distinguishing response sizesCMSType. Seereferences/nginx-404-differential-fingerprinting.md
🚨UniApp/DCloud APKReverse engineering quick path: assets/apps/__UNI__*/www/app-service.js = All business logic(JSobfuscation); assets/zlsioh.dat = Encryption configuration(APIDomain); lib/arm64-v8a/libirzlemnr.so = Decryption library.JSuseRC4+base64Deobfuscate(extracta0GArray+a0mDecoder); .somiddlestringsSearch16Random string=Possible key, Search`xnumber.number.number.numberx`format=HardcodedIP(UsuallyDCloud HTTPDNSInfrastructure rather than targetAPI). See detailsreferences/uniapp-dcloud-apk-reversing.md
```
