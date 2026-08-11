[English](Getting-Started) · **한국어**

---

# 시작하기

## 브루잉 뷰 열기

명령어 팔레트를 열고 **Open Brewing View**를 실행하세요. 오른쪽 사이드바에 브루잉 패널이 열립니다. 리본이 표시되어 있다면 커피 아이콘을 선택해 같은 뷰를 열 수 있습니다.

## 저울 연결

1. Acaia Pearl S의 전원을 켜세요. Pearl S는 한 번에 하나의 연결만 허용하므로 Acaia 모바일 앱과 저울을 사용 중인 다른 앱을 모두 종료하세요.

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-view-connect.png" alt="연결 끊김 상태와 저울 연결 버튼이 보이는 브루잉 사이드바" width="720">

*Pearl S의 전원을 켠 뒤 연결 끊김 상태의 브루잉 뷰에서 시작하세요.*

2. **저울 연결**을 선택하세요. 상태가 **연결됨**으로 바뀔 때까지 기다린 뒤 실시간 무게가 반응하는지 확인하세요.

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-view-connected.png" alt="연결됨 상태와 실시간 무게가 보이는 Pearl S 브루잉 사이드바" width="720">

*연결됨 상태는 플러그인이 저울의 실시간 무게를 수신하고 있다는 뜻입니다.*

브루잉 도중 연결이 끊기면 플러그인이 자동으로 최대 세 번 재연결을 시도합니다. **Connect / Disconnect Scale** 명령으로 직접 연결을 전환할 수도 있습니다.

## 브루 플로우

위에서 아래로 다섯 단계의 아코디언을 차례로 진행하세요.

### 1. 추출 방식 선택

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-flow-method.png" alt="필터와 에스프레소 선택지가 보이는 추출 방식 단계" width="720">

*필터 또는 에스프레소를 선택해 단계별 브루 플로우를 시작하세요.*

**필터** 또는 **에스프레소**를 선택하세요. 이후 단계에는 선택한 방식에 필요한 항목이 표시됩니다.

### 2. 원두 선택

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-flow-bean.png" alt="로스팅 경과일과 남은 무게가 함께 보이는 원두 선택 단계" width="720">

*현재 보유 원두를 고르세요. 원두마다 로스팅 경과일과 남은 무게가 표시됩니다.*

현재 보유 원두 중 하나를 선택하세요. 원두마다 로스팅 경과일과 남은 무게가 함께 표시됩니다.

### 3. 추출 변수 설정

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-flow-variables.png" alt="그라인더 RPM, 도징량, 물 온도, 드리퍼 항목이 보이는 추출 변수 설정 단계" width="720">

*저울을 사용하기 전에 그라인더와 레시피 변수를 설정하세요.*

상단의 **이전 기록** 줄에서 마지막으로 저장한 같은 조건의 브루잉을 참고할 수 있습니다. **그라인더**, **분쇄도**, **도징량(g)**, **물 온도(°C)**, 장비를 선택하세요. 필터 브루잉에는 **드리퍼**와 **필터** 항목이, 에스프레소에는 **바스켓**과 **음료** 항목이 표시됩니다. 현재 저울 값을 도징량에 넣으려면 **저울 무게 가져오기**를 선택하세요.

### 4. 브루잉

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-flow-brewing.png" alt="타이머, 실시간 무게, 무게-시간 차트가 보이는 브루잉 단계" width="720">

*브루잉하는 동안 실시간 타이머, 무게, 프로파일 차트를 확인하세요.*

**브루잉 시작**을 선택하고 추출을 시작하세요. 실시간 차트에 시간에 따른 무게가 기록됩니다. 에스프레소는 샷이 끝나면 **완료**를 선택하세요.

### 5. 메모 작성 및 저장

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-flow-memo.png" alt="메모 입력란과 저장 버튼이 보이는 메모 단계" width="720">

*마지막 테이스팅 메모를 남긴 뒤 브루잉 기록을 저장하세요.*

짧은 **메모**를 작성하고 **저장**을 선택하세요. 플러그인이 기록을 저장하고 원두의 남은 무게에서 도징량을 차감합니다.

## 명령어

| 명령 | 동작 |
|---------|--------------|
| Open Brewing View | 사이드바 패널을 엽니다 |
| Connect / Disconnect Scale | BLE 연결을 전환합니다 |
| Tare Scale | 저울의 영점을 맞춥니다 |
| Auto-fill Weight | 현재 저울 무게를 도징량 필드에 입력합니다 |
| Proceed / Start / Stop / Save | 브루 플로우를 진행합니다. 단축키로 등록하면 추출 중 마우스를 사용하지 않아도 됩니다 |
| Power Off Scale | 저울 전원을 끕니다 |

다음: [기록 관리](Record-Keeping-(Korean))
