패도 문파 Android APK 자동 빌드 프로젝트

이 프로젝트는 제공된 Google Apps Script 웹페이지를 Android 앱(WebView)으로 표시합니다.

APK를 자동으로 만드는 가장 쉬운 방법
1. https://github.com 에 로그인하거나 계정을 만듭니다.
2. 오른쪽 위 + 버튼 > New repository를 누릅니다.
3. Repository name에 PaedoMunpa 를 입력하고 Public 또는 Private로 만든 뒤 Create repository를 누릅니다.
4. 이 ZIP을 PC에서 압축 해제합니다.
5. 저장소 화면에서 Add file > Upload files를 누릅니다.
6. 압축 해제한 폴더 안의 파일과 폴더 전체를 업로드합니다. .github 폴더도 반드시 포함합니다.
7. Commit changes를 누릅니다.
8. 저장소의 Actions 탭에서 Build Android APK 작업이 완료될 때까지 기다립니다.
9. 완료된 작업을 누르고 아래 Artifacts에서 PaedoMunpa-APK를 다운로드합니다.
10. 다운로드한 ZIP을 풀면 app-debug.apk가 있습니다. 이 파일을 안드로이드 휴대폰으로 보내 설치합니다.

참고
- GitHub Actions는 저장소에 코드를 올린 뒤 자동으로 APK를 빌드합니다.
- APK 빌드에는 인터넷 연결이 필요합니다.
- 최초 설치 시 Android가 알 수 없는 앱 설치 허용을 요청할 수 있습니다.
- 앱은 웹사이트를 표시하는 방식이므로 원본 Google Apps Script 사이트의 서비스 상태와 접근 권한에 영향을 받습니다.
- 디버그 APK는 테스트/개인 설치용입니다. Play 스토어 배포용 서명 APK가 아닙니다.
