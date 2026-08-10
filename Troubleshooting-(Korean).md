[English](Troubleshooting) · **한국어**

---

# 문제 해결

## 저울 연결

### 스캔해도 저울이 안 잡혀요

- 저울이 **켜져 있고** 절전 상태가 아닌지 확인하세요
- 휴대폰의 Acaia 앱 등 저울에 연결된 다른 앱을 종료하세요 — Pearl S는 **한 번에 하나의 연결**만 받습니다
- Windows에서 블루투스가 켜져 있고 어댑터가 Bluetooth LE를 지원하는지 확인하세요
- 저울을 컴퓨터 가까이로 옮겨보세요

### 저울 연결 버튼이 없거나 BLE가 아예 동작하지 않아요

릴리즈 zip의 `noble/` 폴더가 누락됐을 가능성이 큽니다. `<볼트>/.obsidian/plugins/cubicj-brewing/`을 열어 `main.js` 옆에 `noble/` 폴더가 있는지 확인하세요. 없다면 릴리즈 zip을 다시 풀어 **모든** 내용을 복사하세요 — [설치](Installation-(Korean)) 참고.

참고: BLE는 **Windows 데스크톱 전용**입니다. 모바일에서는 브루잉 사이드바가 의도적으로 비활성화됩니다.

### 추출 중에 연결이 끊겨요

플러그인이 자동으로 재연결을 시도합니다 (백오프와 함께 최대 3회). 재시도가 모두 실패하면 **재연결** 버튼을 누르거나 **Connect / Disconnect Scale** 명령을 실행하세요. Pearl S는 배터리 절약을 위해 자동 절전에 들어가므로, 잠든 저울은 깨운 뒤에 재연결해야 합니다.

## 데이터

### 브루 기록이 사라졌어요

`cubicj-brewing/brew-records.json`을 읽을 수 없게 되면, 플러그인은 원본 파일을 `cubicj-brewing/brew-records.<타임스탬프>.bak`으로 백업하고 빈 목록으로 시작합니다 — 데이터가 삭제되는 것은 아닙니다. `.bak` 파일을 열어 기록을 수동으로 복구할 수 있고, 해당 파일을 첨부해 이슈로 제보해 주시면 좋습니다.

### 원두가 인벤토리에 안 보여요

`beans` 블록은 frontmatter로 노트를 찾습니다. 노트 frontmatter에 `type: bean`이 있는지, frontmatter가 올바른 YAML인지 확인하세요.

### `brews` / `brew-day` 블록에 오류가 표시돼요

- `brews`는 `type: bean` frontmatter가 있는 노트에서만 동작합니다
- `brew-day`는 정확히 `YYYY-MM-DD.md` 형식의 일일노트에서만 동작합니다

## 디버그 로그

버그 제보 시 **설정 → 디버그 로그**를 켜세요. 플러그인 폴더(`.obsidian/plugins/cubicj-brewing/`) 안의 `plugin-debug.log`에 로그가 기록됩니다. 관련 부분을 [GitHub 이슈](https://github.com/cubicj/CubicJ-Brewing/issues)에 첨부해 주세요.
