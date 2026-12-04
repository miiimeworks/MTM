# MIIIME Tools Manager (MTM™)

MIIIMEManager · 미메매니저 · ミメマネージャー<br>

![OS](https://img.shields.io/badge/Platform-Windows-0078D4?logo=windows&style=flat-square)
[![Language](https://img.shields.io/badge/Language-AutoIt-orange?logo=autoit&style=flat-square)](https://www.autoitscript.com/site/)
![License](https://img.shields.io/badge/License-Freeware-lightgrey?style=flat-square)

<br>
<img width="559" height="136" alt="001" src="https://github.com/miiimeworks/M4T/blob/main/4bit_Enhanced/Id/Neon/4b_136_1_G.png?raw=true" style="margin-top: 20px; margin-bottom: 20px;">
<br>

It is an auxiliary management tool for MIIIME Hybrid Launcher.  
It monitors active launcher processes and their host-side traces, and lets you terminate or clean them.
It is particularly useful in development and testing environments, or wherever the launcher is used intensively.

미메런처의 보조 관리 도구입니다.  
활성 런처 프로세스와 호스트 흔적을 모니터링하고, 필요시 종료하거나 정리합니다.  
개발 · 테스트 환경 또는 런처를 집중적으로 사용하는 환경에서 유용합니다.

<br>
<img width="482" height="604" alt="001" src="https://github.com/miiimeworks/MTM/blob/main/Preview/001.png?raw=true" style="margin-top: 20px; margin-bottom: 20px;">    
<br>
<img width="402" height="197" alt="003" src="https://github.com/miiimeworks/MTM/blob/main/Preview/003.png?raw=true" />
<br>

---

## Features

### Process Monitor (Processes pane)

- Lists active launcher processes (`*_M.exe`) and MIIIME tool processes in real time.  
- Displays process name, PID, type (Launcher / Tool), and executable path per entry.  
- Force-terminates selected processes.  
- Visibility of MTM itself in the list is configurable via INI.  

**[프로세스 모니터]**

- 실행 중인 런처(`*_M.exe`) 및 MIIIME 계열 도구 프로세스를 실시간 나열.
- 각 항목에 프로세스명, PID, 유형(Launcher / Tool), 실행 경로 표시.
- 선택 항목 강제 종료 (Terminate).
- 자신(MTM)을 목록에 포함할지 여부를 INI로 제어 가능.

### Trace Monitor (Traces pane)

- Automatically detects four types of traces left by the launcher on the host.  
  - **BAKK** : `*_bakk` backup folders under AppData and user profile paths (including nested ones such as `Local\Temp\App_bakk`).  
  - **TEMP** : Temporary session folders matching `%TEMP%\MIIIME_*`.  
  - **SNAP** : `%TEMP%\MIIIMESnap_*` host-value snapshot folders (`[SharedClean]` crash remnants).  
  - **ENV**  : `_MIIIMEEnv` environment directory.  
- Distinguishes each trace's ownership status as **Active** or **Orphan**.  
- Cleans selected trace items — includes retry logic for locked resources.  

**[트레이스 모니터]**

- 런처가 호스트에 남긴 4가지 유형의 흔적을 자동 탐지.
  - **BAKK** : AppData 및 사용자 프로파일 경로의 `*_bakk` 백업 폴더 (`Local\Temp\App_bakk` 같은 중첩 폴더 포함).
  - **TEMP** : `%TEMP%\MIIIME_*` 임시 세션 폴더.
  - **SNAP** : `%TEMP%\MIIIMESnap_*` 호스트 값 스냅샷 폴더 (`[SharedClean]` 크래시 잔재).
  - **ENV**  : `_MIIIMEEnv` 환경 디렉토리.
- 각 흔적의 소유 프로세스 상태를 **Active / Orphan** 으로 구분 표시.
- 선택 항목 정리 (Clean) — 재시도 로직 포함.

---

## Artifact Types Detected

| Type   | Description                          | Scan Root                                                    |
| ------ | ------------------------------------ | ------------------------------------------------------------ |
| `BAKK` | `*_bakk` backup folders (nested included) | `%AppData%`, `%LocalAppData%`, `%LocalLow%` (up to 8 levels), `%UserProfile%` (direct children only) |
| `TEMP` | `MIIIME_*` temporary session folders | `%TEMP%`                                                     |
| `SNAP` | `MIIIMESnap_*` host-value snapshot folders | `%TEMP%`                                               |
| `ENV`  | `_MIIIMEEnv` environment directory   | Relative to launcher path                                    |

> Ownership is determined by matching trace identifiers against the running process list.  
> For `TEMP` and `SNAP`, the launcher PID / path in `RegBakk\Session.lst` and `SharedSnap.lst` takes priority.  
> `SNAP` Clean deletes the folder only; leftover registry values are handled by MLS, which needs the snapshot as its baseline.  
> 현재 실행 중인 런처 프로세스 이름과 흔적의 연관성을 실제 프로세스 목록 기반으로 판단함.  
> `TEMP` 와 `SNAP` 은 `RegBakk\Session.lst` / `SharedSnap.lst` 헤더의 런처 PID · 경로를 우선 사용.  
> `SNAP` 정리는 폴더 삭제만 수행. 레지스트리 잔재 값은 스냅샷을 기준으로 삼는 MLS 가 처리. 

---

## Configuration (`MIIIMEToolsManager.ini`)

### [Options]

| Key        | Type   | Default | Description                                                |
| ---------- | ------ | ------- | ---------------------------------------------------------- |
| `LogLevel` | Int    | `2`     | 0=Off, 1=All(no DEBUG), 2=DEBUG, 3=INFO+, 4=WARN+, 5=ERROR |
| `Local`    | String | ``      | `Kr` = Korean. Leave empty for English                     |

### [MTM]

| Key                      | Type | Default | Description                                                |
| ------------------------ | ---- | ------- | ---------------------------------------------------------- |
| `ShowSelf`               | Bool | `1`     | Show MTM itself in the process list                        |
| `TerminateAllOnLauncher` | Bool | `0`     | Terminate the entire process tree when the launcher closes |
| `CloseToTray`            | Bool | `1`     | Minimize to system tray instead of closing                 |

### [Advanced]

| Key                | Default                        | Description                                                          |
| ------------------ | ------------------------------ | -------------------------------------------------------------------- |
| `LogRotationSize`  | `5242880`                      | Maximum log file size in bytes. Rotates to `.log.old` when exceeded  |
| `LauncherSuffixes` | `_M`                           | Launcher identifier suffix. Multiple values separated by pipe (`\|`) |
| `ToolPrefix`       | `MIIIME`                       | MIIIME tool process identifier prefix                                |
| `BakkMarker`       | `_bakk`                        | Backup folder identifier marker                                      |
| `TempPrefix`       | `MIIIME_`                      | Temporary session folder identifier prefix                           |
| `LockFiles`        | `Cleanup.lock\|SysInject.lock` | Lock file name list                                                  |
| `StateFile`        | `State.ini`                    | Launcher state file name                                             |
| `EnvDir`           | `_MIIIMEEnv`                   | Environment directory name                                           |

---

## Directory Structure

```text
MIIIMEToolsManager/
  ├─ MIIIMEToolsManager.exe      # Executable / 실행 파일
  ├─ MIIIMEToolsManager.ini      # Configuration file / 설정 파일
  ├─ MIIIMEToolsManager.log      # Runtime log / 로그 파일 (활성 시 생성)
  └─ Loc/
      └─ Kr.ini                  # Korean language file (optional) / 한국어 언어 파일 (선택)
```

---

## 🛡️ Security & Anti-virus Info

### [✅ VirusTotal Analysis Report](https://www.virustotal.com/gui/file/9861a7a3c24b96fcc460faccf6274b858d360982ae9918b9f8317dace82dc7dc?nocache=1)

| Status             | Details                                                                        |
|:------------------ |:------------------------------------------------------------------------------ |
| **Major Vendors**  | **Clean** (Passed by AhnLab V3, Kaspersky, Microsoft, Avast, ESET, etc.)       |
| **Detection Rate** | **8 / 72** (Mostly Heuristic/Generic/Trojan-type flags)                        |
| **Integrity**      | Private project; verified via hashes and VT results. 						  |

> This Program was created with AutoIt. Some antivirus programs may incorrectly detect it as a virus.  
> 본 프로그램은 AutoIt으로 제작되었습니다. 일부 백신이 바이러스로 오진 할 수 있습니다. 

**File Checksum (SHA-256) :** `9861a7a3c24b96fcc460faccf6274b858d360982ae9918b9f8317dace82dc7dc`  
**Archive Password (False-positive prevention) :** `miiime.com`  

---

## Disclaimer

Provided **“AS IS”**, without warranty.  
This is a **private project**. No technical support is provided.

본 프로그램은 **“있는 그대로”** 제공되며, 사용 중 발생하는 문제에 대해 제작자는 책임을 지지 않습니다.  
기술 지원은 제공되지 않습니다.

---

## Project Information

**Developer** : MIIIME  
**Website** : https://www.miiime.com  
**GitHub** : [@miiimeworks](https://github.com/miiimeworks)  
**Last Update** : 2026-11-06   

<br>
<img width="64" height="64" alt="002" src="https://github.com/miiimeworks/M4T/blob/main/4bit_Brutal/Logo/Neon/4b_Mium_64_0_G.png?raw=true">  
<br>
<br>
<br>