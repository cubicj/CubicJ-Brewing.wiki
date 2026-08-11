[English](Record-Keeping) · **한국어**

---

# 기록 관리

노트에 실시간 커피 위젯을 추가하고 모든 브루잉 기록을 볼트의 다른 자료와 함께 관리하세요.

## `beans` 블록으로 원두 관리

대시보드 노트에 다음 블록을 추가하세요. 보통 볼트 하나에 원두 재고 블록 하나면 충분합니다.

````markdown
```beans
```
````

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-beans-block.png" alt="현재 보유 원두와 소진된 원두, 새 원두 버튼이 보이는 원두 재고 표" width="720">

*beans 블록에서 로스팅 경과일, 남은 무게, 상태를 확인하고 새 원두를 추가할 수 있습니다.*

**+ 새 원두**를 선택하면 설정한 **원두 폴더**에 원두 노트가 생성됩니다. 원두의 남은 무게를 클릭하면 그 자리에서 바로 수정할 수 있어 무게를 채우거나 고칠 때 편리합니다. 소진된 원두는 **과거 원두** 목록으로 이동합니다. **재구매**를 선택해 새 봉지를 시작하면, 새 로스팅 날짜와 무게를 입력하기 전까지 남은 무게가 **N/A**로 표시됩니다.

## `brews` 블록으로 원두 기록 보기

원두 노트에 다음 블록을 추가하면 해당 원두로 저장한 모든 브루잉 기록이 표시됩니다.

````markdown
```brews
```
````

노트 frontmatter에 `type: bean`이 있어야 합니다. 새 원두 노트에는 이 블록이 자동으로 추가됩니다.

```yaml
---
type: bean
roaster: My Roaster
status: active
roast_date: 2026-03-01
weight: 200
---
```

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-brews-block.png" alt="최근 기록이 포함된 브루잉 기록 표가 보이는 원두 노트" width="720">

*brews 블록은 원두별로 저장된 브루잉 기록을 해당 원두 노트 안에 모아 보여줍니다.*

기록의 메모에 있는 연필 아이콘을 선택하면 표 안에서 바로 인라인 편집이 가능합니다.

## `brew-day` 블록으로 하루 돌아보기

파일명이 정확히 `YYYY-MM-DD.md`인 일일노트에 다음 블록을 추가하세요.

````markdown
```brew-day
```
````

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-brew-day.png" alt="brew-day 블록에 두 건의 브루잉 기록이 표시된 일일노트" width="720">

*brew-day 블록은 노트 파일명의 날짜에 저장된 모든 브루잉 기록을 모아 보여줍니다.*

## 추출 상세 열기

기록 표나 일일 기록 표에서 저장된 브루잉을 선택하면 상세 정보가 열립니다.

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/ko-brew-detail.png" alt="추출 변수와 무게-시간 차트가 보이는 추출 상세 모달" width="720">

*추출 상세 모달에서 레시피, 메모, 기록된 프로파일 차트를 한눈에 확인할 수 있습니다.*

## 데이터 저장 위치

모든 데이터는 볼트 안에 일반 파일로 저장되므로 Obsidian Sync와 백업에 포함할 수 있습니다.

| 데이터 | 위치 |
|------|----------|
| 원두 노트 | 설정한 **원두 폴더** |
| 브루잉 기록 | `cubicj-brewing/brew-records.json` |
| 브루잉 프로파일(무게 곡선) | `cubicj-brewing/brew-profiles/*.json` |
| 장비 | `cubicj-brewing/equipment.json` |
| 플러그인 설정 | `.obsidian/plugins/cubicj-brewing/data.json` |

다음: [설정과 장비](Settings-and-Equipment-(Korean))
