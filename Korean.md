SteamScreenshotRename 위키에 온 것을 환영합니다!

# 개요
SteamScreenshotRename은 스팀 스크린샷의 분류를 더욱 편리하게 해주는 도구입니다. 스팀 api를 통해 게임의 제목을 가져와 적절히 가공한 후, 스크린샷의 이름을 바꿔줍니다.

# 설명
본 프로젝트는 스팀 api를 이용해 게임id를 게임 제목으로 바꿉니다. 내부에 캐시용 딕셔너리를 사용해서 이미 받아온 게임 id는 딕셔너리에서 참조합니다. 사용자는 콘솔 출력을 통해 어떤 파일이 어떻게 제목이 바뀌었는지 확인 가능합니다.

실행을 위해서, 다음을 통해 `PyYAML`, `python-steam-api`를 `pip`로 설치해주세요.
```shell
$ pip install pyyaml python-steam-api
```
> 해당 명령은 `Windows x86_64` 환경에서 작동을 확인했습니다. 기타 다른 환경은 이 문서에 기여해서 알려주세요.

# 기여
먼저, 여러분이 코드를 모르는 일반 사용자라도 얼마든지 기여할 수 있습니다.
## 코딩을 할 줄 모를 경우
### 1. 버그 제보
현 프로그램은 보고되지 않은 버그를 품고있을 수 있습니다. 만약 여러분이 이런 버그를 찾았다면 언제든지 [이슈](https://github.com/jupiter1390/SteamScreenshotRename/issues)탭에 알려주세요! 완성도 있는 프로그램을 위해 아주 도움이 될겁니다!
### 2. 기능 건의
만약 여러분이 이 프로그램을 사용하며 불편하거나, 혹은 추가해줬으면 하는 기능이 있다면 역시 [이슈](https://github.com/jupiter1390/SteamScreenshotRename/issues)탭에 알려주세요! 다채롭고 새로운 아이디어는 언제나 환영입니다.
## 코딩 숙련자의 경우
만약 여러분이 파이썬을 능숙하게 다루는 숙련자라면, 여러분의 기여는 항상 환영합니다. 여러분의 멋진 손놀림은 언제나 이 프로젝트의 빛과 소금이 될 것입니다. 언제든지 [Pull Request](https://github.com/jupiter1390/SteamScreenshotRename/pulls)를 통해 개선할 부분을 알려주세요!