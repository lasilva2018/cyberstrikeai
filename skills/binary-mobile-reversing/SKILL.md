---
name: binary-mobile-reversing
description: >-
  APK/EXE/Binary:UniApp/DCloud/Flutterreverse engineering,Certificate pinning bypass,Export component,Memory corruptionexploitchain,IoTFirmware.Use when reversing APK/EXE, UniApp/Flutter, native .so, or memory-corruption exploits.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## APK / EXE / Binary Reverse Engineering

```
=== APK/EXE/Binary ===
APK: apktool d / jadx | ManifestlookexportedComponent/deeplink/debuggable | rgHardcoded key+APIaddress | .so strings/Ghidra | frida/objectiondynamic
🚨UniApp/DCloud APKreverse engineering(H5Hybrid Application,Business operations are all inJSnot inDEX):
  Identify: __UNI__XXXXXXX + assets/apps/ + uni-jsframework.js (NOT Flutter,Nonelibapp.so) | manifest.jsonContains"uni-app"field
  Core file: assets/apps/__UNI__XXX/www/app-service.js (800KB+obfuscationJS=All business logic) | jadxCan only inspect the shell(nativePlugin registration),The true logic remainsJS
  JSDeobfuscate(RC4+String Array Rotation): extracta0G()Large array(10000+Element)+a0m(idx,key)Decode function(base64→RC4)+rotation IIFE→Assemble executableJS→nodeBatch decode→JSONdictionary(offset→plaintext)
    🔴trap: rotation IIFEMay end with a comma(Not a semicolon!Part of a larger expression)→nodeReport"Unexpected token"→Extract based on the actual terminator
  Encryption configurationzlsioh.dat/dcloud3.dat: header(96BOffset table:off40=block1decompress/44=Compression/60=block2offset/64=block2size/80=block3offset)+block1(zlib→DEX)+block2(encrypt,ContainsAPIDomain list←key,need.sodecrypt)+block3(zlib→AndroidXClass mapping)
    zlibMagic number78DA=Extracted without encryption directly | No magic numbers=Encrypted block(Key location.so .rodata/Assembly immediate operand)
  .soString deobfuscation: Even-position character extraction→reverse(e.g."mAojcl.dubdFiHaebP.nwywfwb"→"www.baidu.com") | strings -n8 lib*.soFind long strings containing dots
  ⚠️trap: .somiddlexseparatorIPstring(as"x111.230.69.120x118.126.105.164")=DCloud HTTPDNSnode(notAPIBackend!140.205.11.x=Alibaba CloudDNS,111.230/118.126/106.52/42.193=Tencent Cloud) | resources.arscErrors are intentional anti-decompilation protection(No impactjadx) | assetsPseudoPNG(1-8px)=Integrity check is not data | fcapp.runonlyAPKDownload proxy
  keyAPIvariable: $apiHost/$opHost(Runtime dynamic configuration,No hardcoding)/urlList/checkAvailableDomainList(HEAD domain/favicon.icoTest connectivity,200-399=usable)
  High-value endpoints: /app_init /user/gustRegister(Guest registration without verification) /user/getOssSts(OSSTemporary credentials!) /uploadFile2
  Configuration: manifest.json(appId/version/nativePlugins→wrs-httpserver=embeddedHTTPService!) | supplierconfig.json(vivo/xiaomi/huawei/oppo appid) | dcloud_uniplugins.json(Plugin list)
  ChengZi SDK(Chengzi Jianzhan): init3Interface returnXORSingle byte(key=0x96,seechengzi_decrypt.py)encryptJSON→DecryptedAPKReal download link(fufield)+Channel code
  Domain fallback: Not obtainable statically$apiHosthour→AndroidEmulator(Waydroid/AVD)+tcpdump/mitmproxyCapture runtimeDNS
  see: references/uniapp-apk-reverse-engineering.md, references/uniapp-apk-reversing.md, scripts/js_rc4_deobfuscate.js, scripts/chengzi_decrypt.py
🚨Flutter APKQuick reverse engineering(No unpacking needed): hardening(MogoSec/Bangcle/360)ProtectionDEXlayer,butFlutteroflib/arm64-v8a/libapp.so(Dart AOT)Usually not encrypted
  strings -n8 libapp.so|grep 'https\?://' → All hardcodedURL/APIDomain/S3address/CDN
  strings -n8 libapp.so|grep -E '^/' → APIPath matrix(/Member/Login, /Web/VideoList, /BBS/GetSTSTokenetc.)
  strings -n8 libapp.so|grep -iE 'key|secret|token|aws|bucket' → credentials/Key Leakage
  assets/config_*.xml + assets/data_*.dat → Encryption configuration(May contain domain names/APIaddress) | .DS_Store → macOSDeveloper information leakage | assets/xinstall* → Channel trackingSDK
🚨Native .soString deobfuscation(Generic pattern): Obfuscated strings in.rodataparagraph
  Common patterns: Even-position character extraction+reverse(as"mAojcl.dubdFiHaebP..."→Take even-indexed positions→reverse=Cleartext domain) | XORconstant | RC4+base64
  Identify: strings -n8 lib*.sofind16Equal-length byte string(AESkey/IV)/Dotted string(Domain)/xseparatorIPstring(HTTPDNS) | nm --dynamicFind obfuscated exported symbols(16Random character case)
  verify: Known string("classes.dex"/"io.dcloud.application")Comparison with obfuscated version→Reverse inference algorithm→Batch decode
🚨Mobile General(notUniApp/FlutterRoutineAPP):
  Certificate pinning bypass(captureHTTPS): objection android sslpinning disable | frida universal-unpinning | ModifysmaliDeletepinningRepacking
  Export component unauthorized access: Manifest exported=trueofActivity/Service/Provider/Receiver → drozer/adb am startCross-app call | ContentProvider SQLi/Path Traversal
  Deep link(deeplink)Hijacking: scheme://Unvalidated→WebViewArbitrary loadingURL(XSS/File read) | Parameter injectionintent→Component Hijacking
  Insecure Storage: /data/data/pkg/(shared_prefsplaintexttoken/dbUnencrypted/logcatleak) | sdcardWorld-readable
  WebView: addJavascriptInterface(<4.2 RCE)/file://Read local/setAllowFileAccess | static:MobSFAll-in-one | iOS:Decrypting(frida-ios-dump)+GhidralookMach-O+objectiondynamic
EXE/PE: file/strings | Ghidra/IDADecompile to find hardcoded credentials/encrypt/Network logic | x64dbgdynamic debugging | vulnerability:overflow/Format string/UAF/DLLHijacking
🚨Memory corruptionexploitchain(Crash→RCE): checksecCheck defenses → Determinism primitive(Stack overflow/UAF/Format string=Arbitrary read/write)
  → Information disclosure bypassASLR → ROPchain(ROPgadget/pwntools ret2libc) → Heap exploitation(tcache poison/__free_hookHijacking)
  → Arbitrary write/modifyGOT/hook/vtable/exit_funcs → Control-flow hijacking | firmwareIoT:binwalk -Meextract+qemu-userdebug(weak protection often leads directly to stack overflow)
```
