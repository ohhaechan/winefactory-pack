# 와인공장: 팩 업데이트

Minecraft 1.21.8 Fabric 모드팩 '와인공장'의 업데이트 배포용 저장소입니다.

- 전용 런처(WineFactoryLauncher)가 켤 때 [최신 릴리스](../../releases/latest)의 `latest.json` 을 읽어 새 버전을 알려 주고, '업데이트' 를 누르면 `.mrpack` 을 받습니다(sha512 확인). 런처 업데이트도 같은 `latest.json` 으로 알립니다.
- 처음 받는 사람은 [릴리스 목록](../../releases)에서 가장 최근의 `WineFactoryLauncher-<버전>.zip` 을 받아 압축을 풀고 `WineFactoryLauncher.exe` 를 켭니다.
- `.mrpack` 에는 설정 파일과 모드 다운로드 주소(Modrinth, CurseForge)가 들어 있습니다. 모드 파일은 각 배포처에서 받습니다.
  이 팩 전용으로 만든 모드 cleanui 와 winemotion 만 `.mrpack` 안에 들어 있습니다(All Rights Reserved).
- 글꼴은 Noto Sans KR 과 Noto Serif KR 을 바탕으로 줄인 것이고 SIL OFL 1.1 을 따릅니다. 사용권 글은 cleanui jar 의 `assets/cleanui/web/common/fonts/ofl.txt` 와 런처의 `_internal/assets/fonts` 에 있습니다. 몸동작은 [Quaternius](https://quaternius.com) 의 Universal Animation Library(CC0 1.0)를 바탕으로 만들었습니다.
- 게임 안 웹 화면 부품(Chromium, java-cef)은 이 저장소에 없습니다. 런처가 Rinku 제작자의 GitHub 미러에서, 안 되면 cinemamod 에서 받아 해시를 확인합니다.
- 소스 코드는 이 저장소에 없습니다.
