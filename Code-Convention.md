- 기본적으로 SwiftLint
- 코드가 길어지면 ,뒤에 개행을 한다.
```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    guard let _ = (scene as? UIWindowScene) else { return }
}
```

```swift
func scene(_ scene: UIScene,
               willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions) {
        guard let _ = (scene as? UIWindowScene) else { return }
    }
```
- 추후 개발을 진행하면서 필요할 경우 추가 한다.