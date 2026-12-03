# Double Command

![Double Command 데모: ⌘ 한 번 탭으로 한/영 전환, 두 번 탭으로 마지막 단어 고치기](docs/demo.gif)

오른쪽 ⌘(또는 선택한 수정키) 한 번 탭으로 한/영 입력 소스를 전환하고, 두 번 탭(⌘⌘)하면 방금 입력한 마지막 단어를 반대 자판으로 바로 고쳐 주는 macOS 메뉴 막대 앱.

## 설치

```sh
brew install --cask cgpathos/tap/double-command
```

또는 [Releases](https://github.com/cgpathos/double-command/releases)에서 `.dmg`를 받아 `Double Command.app`을 응용 프로그램 폴더로 옮긴다. macOS 13 이상, Apple Silicon·Intel 모두 지원.

## 사용법

| 입력 | 동작 |
|---|---|
| 오른쪽 ⌘ 한 번 탭 | 한/영 입력 소스 전환 |
| 오른쪽 ⌘ 두 번 탭(⌘⌘) | 마지막 단어를 반대 자판으로 고침. 예) `Rkdxhd` → `깡통`, `ㅗ디ㅣㅐ` → `hello` |
| 오른쪽 ⌘ + 문자 키(단축키가 아닌 조합) | 한/영 입력 소스 전환 |

- 탭은 300ms 안에 눌렀다 떼야 한다. 길게 누르면 아무 동작도 하지 않는다.
- `⌘C`처럼 앱 메뉴나 시스템에 있는 단축키는 그대로 단축키로 동작한다.
- 텍스트를 선택한 뒤 서비스 메뉴의 "한/영 변환"으로도 바꿀 수 있다.

메뉴 막대 아이콘에서 바꿀 수 있는 것:

- **사용**: 끄면 동작을 멈춘다.
- **로그인 시 실행**
- **트리거 키**: 오른쪽 ⌘(기본), 왼쪽 ⌘, 좌우 ⌥·⌃·⇧ 중 하나.
- **더블 탭 간격**: 150–500ms(기본 250ms).

## 권한

키 입력을 읽고(탭 판정) 치환할 글자를 입력하기 위해 **손쉬운 사용** 권한이 필요하다. 첫 실행 때 안내 창이 열리며, 시스템 설정 › 개인정보 보호 및 보안 › 손쉬운 사용(macOS 27은 "Device Control and Data Access")에서 Double Command를 켠다. 켜면 재실행 없이 바로 동작한다.

목록에 켜져 있는데 동작하지 않으면 목록에서 Double Command를 지운 뒤(`−` 버튼) 다시 켠다.

입력 내용은 메모리의 마지막 단어 버퍼에만 머물고 디스크·로그·네트워크로 나가지 않는다. 암호 입력(보안 입력) 중에는 기록하지 않는다.

## 업데이트

brew로 설치했다면:

```sh
brew upgrade --cask double-command
```

DMG로 설치했다면 [Releases](https://github.com/cgpathos/double-command/releases)에서 새 `.dmg`를 받아 앱을 덮어쓴다. 설정은 유지된다.

## 삭제

```sh
brew uninstall --cask double-command
```

DMG로 설치했다면 메뉴에서 종료한 뒤 응용 프로그램 폴더의 `Double Command.app`을 지운다.

이 저장소는 배포 전용이다(Releases). 소스는 비공개.
