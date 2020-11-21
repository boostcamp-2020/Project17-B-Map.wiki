## Github Actions에서 CI를 실행하는데 문제가 생겼다.
- NaverMap을 pod install 하기 위해 git-lfs가 필요하다. 하지만 Actions에서 정해준 git-lfs 무료 버전은 2GB이다. 지금은 저장소를 구입할 수 없는 상황이기에 다른 방법을 택하기로 했다. NCloud 저장소에 Pods를 미리 저장해두고 Actions에서 NCloud로 접근해 다운 받고 Xcode를 빌드하고 테스트하자는 것이다! 생각대로 진행했을 때 무사히 잘 작동했고 NCloud의 시크릿을 사용하긴 하지만 무료 시크릿이기에 돈이 들어갈 걱정없이 자동 CI를 진행할 수 있었다.

### 참고
- https://docs.github.com/en/free-pro-team@latest/github/managing-large-files/about-git-large-file-storage
- https://docs.github.com/en/free-pro-team@latest/github/managing-large-files/about-storage-and-bandwidth-usage

## 두번째