<p align="center">
  <img src="images/icon.png" width="128" alt="Pointlight 아이콘">
</p>

<h1 align="center">Pointlight</h1>

<p align="center">마우스 커서가 있는 화면만 밝기를 바꾸는 맥 · 윈도우 앱</p>

<p align="center">
  <a href="https://github.com/G1G1M/pointlight/releases/latest/download/Pointlight.dmg"><img src="images/button-mac.png" width="400" alt="mac.ver 다운로드 (무료, macOS 26 이상)"></a>
  <a href="https://github.com/G1G1M/pointlight/releases/latest/download/Pointlight-Setup.exe"><img src="images/button-win.png" width="400" alt="win.ver 다운로드 (무료 베타, Windows 10 · 11)"></a>
</p>

<p align="center">
  <img src="images/demo.gif" width="760" alt="커서가 맥북에 있으면 맥북만, 외장 모니터에 있으면 그 모니터만 어두워졌다 밝아지는 모습">
</p>

## 하는 일

- 커서가 노트북 화면에 있으면 노트북 밝기가 바뀐다.
- 커서가 외장 모니터에 있으면 그 모니터만 16단계로 바뀐다.
- 밝기를 바꾸면 화면 위쪽에 해가 뜬다. 밝아질수록 커지고, 햇살 16개가 한 단계마다 하나씩 켜진다.

| | mac.ver | win.ver |
|---|---|---|
| 조절하는 키 | 밝기 키 | `Ctrl` + `Alt` + `↑` `↓`, 되는 노트북에서는 밝기 키도 |
| 설정이 있는 곳 | 메뉴 막대의 해 아이콘 | 작업 표시줄 오른쪽 끝의 해 아이콘 |

## 설치

### mac.ver

1. `Pointlight.dmg`를 열고 Pointlight를 Applications 폴더로 끌어다 놓는다.
2. Pointlight를 열고 설명 창의 안내에 따라 **시스템 설정 → 개인정보 보호 및 보안 → 손쉬운 사용**에서 켠다.

설명 창은 처음 한 번만 뜬다. 다음부터는 창 없이 바로 적용되고, 설정은 메뉴 막대의 해 아이콘에 있다.

macOS 26 이상이 필요하다.

### win.ver (베타)

1. `Pointlight-Setup.exe`를 열어 설치한다. 관리자 권한은 필요 없다.
2. 「Windows의 PC 보호」 창이 뜨면 **추가 정보 → 실행**을 누른다. 아직 코드 서명을 하지 않아 뜨는 창이다.
3. 밝기를 바꿀 화면에 커서를 두고 `Ctrl` + `Alt` + `↑` 또는 `↓`를 누른다.

Windows 10(2004 이상)이나 Windows 11이 필요하다. Windows 11의 스마트 앱 컨트롤이 켜져 있으면 설치가 막힐 수 있다.

## 알아 둘 것

- 외장 모니터는 백라이트를 바꾸지 않고 화면 위에 어두운 막을 덮어 조절한다. 모니터 자체 밝기보다 더 밝아지지 않으므로, 모니터 버튼으로 밝기를 넉넉히 올려 두고 쓴다.
- 맥의 손쉬운 사용 권한은 밝기 키를 받는 데만 쓴다. 다른 키 입력은 저장하지 않고, 인터넷으로 보내는 것도 없다.
- 앱을 종료하면 모니터 밝기가 바로 원래대로 돌아온다.
- Intel 맥용 코드도 담겨 있지만 Intel 맥에서 확인하지는 못했다.
- win.ver는 가상 컴퓨터에서 확인한 베타다. 노트북 밝기 키는 실제 노트북에서 확인하지 못했고, 되더라도 노트북 화면이 잠깐 깜빡일 수 있다. 이상하면 설정에서 끈다.
- 윈도우의 시작 메뉴와 알림은 막보다 위에 떠서 어두워지지 않는다.

## 지우기

- mac.ver: 메뉴 막대의 해 아이콘에서 **종료**를 누르고 Applications 폴더의 Pointlight를 휴지통에 버린다.
- win.ver: **설정 → 앱 → 설치된 앱**에서 Pointlight를 제거한다.

## 문의

문제가 있으면 [Issues](https://github.com/G1G1M/pointlight/issues)에 남긴다. 소스 코드는 공개하지 않는다.

## 사용 조건

© 2026 G1G1M. 개인이든 회사든 무료로 쓸 수 있다.
허락 없이 앱을 고치거나, 다시 배포하거나, 판매할 수 없다.
있는 그대로 제공하며, 사용하다 생긴 문제는 책임지지 않는다.
