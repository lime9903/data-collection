# 🔌 통합 데이터 수집 시스템 (Shelly + SmartThings)

스마트 플러그 / 모션·도어 센서 / 스틱 청소기 / 카메라의 데이터를 한 프로세스에서 수집하고 데스크톱 대시보드로 보여주는 도구입니다.

| 디바이스 | 수집 경로 | 주기 |
|---|---|---|
| Shelly 플러그 (`SMP01`~`SMP12`) | 로컬 HTTP (Gen2 RPC / Gen1 /status) | 1 초 |
| SmartThings 플러그 (`SMP13`~`SMP19`) | SmartThings REST `/devices/{id}/status` + `/history/devices` | 60 초 + 이벤트 history |
| Motion (`MS*`) | SmartThings `/history/devices` | 60 초 |
| Door (`DS*`) | SmartThings `/history/devices` | 60 초 |
| Stick Vacuum | SmartThings `/devices/{id}/status` (powerConsumptionReport) | 60 초 |
| Camera | SmartThings `/history/devices` (motion/sound 이벤트) | 60 초 |

---

## 📋 목차

1. [시작하기](#-시작하기)
2. [실행 방법](#%EF%B8%8F-실행-방법)
3. [데이터 저장 구조](#-데이터-저장-구조)
4. [모니터링](#-모니터링)
5. [데이터 분석 예시](#-데이터-분석-예시)
6. [문제 해결](#-문제-해결)

---

## 🚀 시작하기

### 1. 필요한 패키지 설치

```bash
pip install -r requirements.txt
```

또는 직접 설치하려면:

```bash
pip install requests pandas matplotlib aiohttp
```

### 2. 파일 구조

```
프로젝트 폴더/
├── main.py                # ★ 통합 진입점 (Shelly + SmartThings + 대시보드)
├── shelly_collector.py    # Shelly 수집 (SMP01~12)
├── smartthings_worker.py  # SmartThings 수집 (SMP13~19 / MS / DS / Vacuum / Camera)
├── dashboard.py           # tkinter 대시보드
├── smartthings_auth.py    # SmartThings 최초 OAuth (1회 실행)
├── config.json            # 템플릿 (placeholder 값, GitHub 에 커밋됨)
├── config.local.json      # 실제 값 (git-ignored, 사용자가 직접 생성)
├── run_collector.sh       # 자동 재시작 스크립트 (선택)
├── requirements.txt
└── (데이터 저장 위치는 config.json 의 CSV_BASE_DIR 등으로 지정)
```

### 3. 설정 파일 준비

레포지토리의 `config.json` 은 placeholder 값이 들어있는 **템플릿**입니다. 실제 값은 `config.local.json` 에 저장하며, 이 파일은 `.gitignore` 로 제외되어 GitHub 에 올라가지 않습니다.

```bash
# Windows PowerShell
Copy-Item config.json config.local.json

# Linux / macOS / Git Bash
cp config.json config.local.json
```

복사한 뒤 `config.local.json` 을 열어 `CLIENT_ID`, `CLIENT_SECRET`, `PAT_TOKEN`, 각 경로(`LOG_FILE`, `CSV_BASE_DIR`, ...) 를 실제 값으로 채우세요. 코드는 `config.local.json` 이 존재하면 그 파일을, 없으면 `config.json` 을 로드합니다.

### 4. SmartThings 토큰 발급 (최초 1회)

`config.local.json` 에 `CLIENT_ID`, `CLIENT_SECRET` 을 채운 뒤:

```bash
python smartthings_auth.py
```

이 명령은 OAuth 토큰을 발급하여 `config.json` 의 `TOKEN_FILE` 경로에 저장합니다. `refresh_token` 만료 (29 일 무활동) 전까지 자동 갱신되므로 평소에는 다시 실행할 필요가 없습니다.

---

## ▶️ 실행 방법

### 방법 1 — 통합 실행 (권장)

```bash
# 대시보드 포함 (tkinter)
python main.py

# UI 없이 백그라운드 수집만
python main.py --headless
```

- Shelly · SmartThings 두 워커가 한 프로세스 안의 데몬 스레드로 동시 동작
- `Ctrl+C` 로 안전 종료 (두 워커 모두 cleanup 후 종료)

### 방법 2 — Shelly 단독 실행

대시보드/SmartThings 없이 Shelly 만 따로 돌리고 싶을 때:

```bash
python shelly_collector.py
```

### 방법 3 — 자동 재시작 (장기 수집)

```bash
# Linux/Mac
chmod +x run_collector.sh
./run_collector.sh

# Windows (Git Bash)
bash run_collector.sh
```

내부적으로 `python main.py --headless` 를 반복 실행하므로 프로세스가 죽어도 즉시 재기동됩니다.

### 방법 4 — systemd 서비스 (Linux)

`/etc/systemd/system/plug-collector.service`:

```ini
[Unit]
Description=Plug collection (Shelly + SmartThings)
After=network.target

[Service]
Type=simple
User=your_username
WorkingDirectory=/path/to/project
ExecStart=/usr/bin/python3 /path/to/project/main.py --headless
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now plug-collector
sudo journalctl -u plug-collector -f
```

---

## 💾 데이터 저장 구조

`config.json` 의 `CSV_BASE_DIR` 아래에 **일자별 폴더 + 디바이스별 CSV** 가 저장됩니다 (합본 CSV 는 없음).

```
D:\smartthings_data\csv_data\
├── 20260511\
│   ├── SMP01_9070694ae97c_20260511.csv           # Shelly plug (1s)
│   ├── SMP02_907069496a08_20260511.csv
│   ├── ...
│   ├── SMP13_<deviceId>_20260511.csv             # SmartThings plug (60s + history)
│   ├── SMP14_<deviceId>_20260511.csv
│   ├── ...
│   ├── MS1_<deviceId>_20260511.csv               # Motion sensor (event-driven)
│   ├── DS1_<deviceId>_20260511.csv               # Door sensor (event-driven)
│   ├── Stick vacuum_<deviceId>_20260511.csv      # Vacuum (60s)
│   ├── Stick vacuum_<deviceId>_20260511_dustbin_events.csv   # 먼지통 비움 이벤트만
│   └── Camera_20260511.csv                       # 모든 카메라 motion/sound 이벤트 합본
├── logs\
│   ├── collector_YYYYMMDD.log                    # Shelly 워커 로그
│   └── smartthings.log                           # SmartThings 워커 로그 (config.json LOG_FILE)
└── 20260512\
    └── ...
```

### CSV 헤더 (대표)

| 종류 | 헤더 |
|---|---|
| SMP01~12 (Shelly) | `Timestamp, Power (W), Energy (Wh), Energy Inc (Wh), Voltage (V), Current (A), Temp (C)` |
| SMP13~19 (SmartThings) | `Timestamp, Label, Location, Room, Switch, Power (W), Energy (Wh)` |
| MS* (Motion) | `Timestamp, Label, Location, Room, Motion, Temperature (°C)` |
| DS* (Door) | `Timestamp, Label, Location, Room, Contact, Temperature (°C), Battery (%)` |
| Vacuum | `Timestamp, Label, Location, Room, Power (W), Energy (Wh), Cleaner State, Dustbin State, Dustbin Last Emptied (UTC)` |
| Camera | `Timestamp, Camera, Motion, Sound` |

> SMP13~19 CSV 한 파일에는 60 초 status polling 라인(초 단위 타임스탬프) 과 history API 이벤트(ms 단위 타임스탬프) 가 함께 쌓입니다. 분석 시 그대로 정렬해서 쓰면 됩니다.

---

## 📊 모니터링

### 1. 데스크톱 대시보드

```bash
python main.py
```

- 상단 카드: **SMP (live)** / **SMP OK** / **SMP Fail** (Shelly + SmartThings 합산)
- 표: 라벨 / Source (Shelly·SmartThings) / Type (Plug·Motion·Door·Vacuum·Camera) / Detail (실시간 값) / Status / Last Updated
- 더블클릭: 디바이스별 그래프 (Today / 3 Days / 7 Days)

### 2. 로그 파일

```bash
# Shelly 워커 (1초 수집)
tail -f D:\smartthings_data\csv_data\logs\collector_YYYYMMDD.log

# SmartThings 워커 (60초 수집 + history)
tail -f D:\smartthings_data\logs\smartthings.log   # config.json 의 LOG_FILE 경로

# 에러만 찾기
grep ERROR D:\smartthings_data\csv_data\logs\collector_*.log
grep ERROR D:\smartthings_data\logs\smartthings.log
```

> Windows PowerShell 에서는 `Get-Content <path> -Tail 20 -Wait` 가 `tail -f` 와 유사합니다.

### 3. 프로세스 확인

```bash
# Linux/Mac
ps aux | grep main.py

# Windows PowerShell
Get-Process python | Where-Object { $_.MainWindowTitle -match "main.py" }
```

---

## 📈 데이터 분석 예시

디바이스별 CSV 를 pandas 로 합쳐 분석하는 패턴입니다.

### 1. 특정 SMP 의 일자 전체 로드

```python
import pandas as pd
from pathlib import Path

BASE = Path(r"D:\smartthings_data\csv_data")
# 며칠치 모으기 (예: 2026-05-09 ~ 2026-05-11)
days = ["20260509", "20260510", "20260511"]
label = "SMP05"

frames = []
for d in days:
    for p in BASE.joinpath(d).glob(f"{label}_*.csv"):
        df = pd.read_csv(p)
        df["Timestamp"] = pd.to_datetime(df["Timestamp"])
        frames.append(df)
smp05 = pd.concat(frames).sort_values("Timestamp").reset_index(drop=True)

# 시간별 평균 전력
hourly = smp05.set_index("Timestamp")["Power (W)"].resample("1H").mean()
print(hourly.tail())
```

### 2. SMP 전체를 한 데이터프레임으로 합치기

```python
import pandas as pd
from pathlib import Path

BASE = Path(r"D:\smartthings_data\csv_data")
day = "20260511"
plug_files = sorted(BASE.joinpath(day).glob("SMP*_*.csv"))

per_plug = {}
for p in plug_files:
    label = p.stem.split("_")[0]      # SMP01 / SMP13 ...
    df = pd.read_csv(p)
    df["Timestamp"] = pd.to_datetime(df["Timestamp"])
    per_plug[label] = df.set_index("Timestamp")["Power (W)"]

power_all = pd.concat(per_plug, axis=1).sort_index()   # columns: SMP01..SMP19
power_all["total"] = power_all.sum(axis=1)
print(power_all.resample("1min").mean().tail())
```

### 3. Motion / Door 이벤트 카운트

```python
import pandas as pd
from pathlib import Path

BASE = Path(r"D:\smartthings_data\csv_data\20260511")

ms = pd.read_csv(next(BASE.glob("MS1_*.csv")))
ms["Timestamp"] = pd.to_datetime(ms["Timestamp"])
active_count = (ms["Motion"] == "active").sum()
print(f"MS1 active events today: {active_count}")
```

---

## 🔧 문제 해결

### 1) 대시보드에 motion / door / vacuum / camera 가 사라짐

- 보통 같은 `iid` 가 두 번 insert 되어 `_refresh` 가 예외를 던지는 경우입니다.
- 최근 코드에는 라벨 단위 추가 dedupe + `_safe_insert` 가드가 들어가 있어 다시 발생하지 않지만, 발생 시 `D:\smartthings_data\logs\smartthings.log` 의 `[ERROR] Dashboard refresh error: ...` 로그를 확인하세요.

### 2) Shelly 플러그 "Connection timeout"

```bash
# 1. 플러그 IP 핑
ping 192.168.0.172

# 2. HTTP 직접 호출
curl http://192.168.0.172/rpc/Switch.GetStatus?id=0

# 3. WiFi 신호 점검 / 공유기 가까이로 이동 / 중계기 사용
```

### 3) SmartThings 토큰 만료

로그에 `refresh_token has expired ...` 가 보이면:

```bash
python smartthings_auth.py
```

`refresh_token` 은 29 일 동안 사용하지 않으면 만료됩니다.

### 4) SmartThings 401 / 403 반복

`config.json` 의 `CLIENT_ID`, `CLIENT_SECRET` 이 올바른지 확인하고, SmartThings Developer Workspace 에서 앱의 scope 에 `r:devices:*`, `r:locations:*` 가 포함되어 있는지 점검하세요.

### 5) 디스크 용량 부족

```bash
# 오래된 일자 폴더 압축
Compress-Archive D:\smartthings_data\csv_data\20260301 D:\backup\20260301.zip

# 또는 삭제
Remove-Item -Recurse D:\smartthings_data\csv_data\20260301
```

플러그 한 개 (Shelly, 1초 수집) 의 하루 CSV 는 약 0.5 MB 정도, SmartThings 플러그/센서들은 그보다 훨씬 작습니다.

### 6) 프로그램이 자꾸 멈춤

```bash
# Shelly 로그에서 에러 검색
grep ERROR D:\smartthings_data\csv_data\logs\collector_*.log

# SmartThings 로그에서 에러 검색
grep ERROR D:\smartthings_data\logs\smartthings.log
```

- 자동 재시작이 필요하면 `run_collector.sh` 또는 systemd 서비스를 사용하세요.

---

## 📝 일일 체크 (예시)

```bash
# 1. 대시보드 열어 SMP OK / Fail / SmartThings 행 확인 (수동)
python main.py

# 2. 디스크 용량 (Windows)
Get-PSDrive D | Select-Object Used,Free

# 3. 최근 SmartThings 로그
Get-Content D:\smartthings_data\logs\smartthings.log -Tail 30
```

---

## 🎯 수집 종료 / 데이터 보관

```bash
# 1. 종료
# - 대시보드 창 닫기 또는 콘솔에서 Ctrl+C

# 2. 백업 (PowerShell, 일자 폴더 통째)
Compress-Archive D:\smartthings_data\csv_data\* D:\backup\csv_data_$(Get-Date -Format yyyyMMdd).zip
```

---

**행운을 빕니다! 🍀**
