# week2
- 설치
 flutter --version
- 진단
 flutter doctor -v
- 실행
 flutter run


Hot Reload · Hot Restart · Full Restart의 차이
- Hot Reload : 코드를 반영하고 
                기존상태를 보존한다
- Hot Restart : Dart 앱을 재시작하고 상태를 
                  초기화한다 
- Full Restart : 플랫폼까지 다시 빌드하며 
	     상태가 초기화된다.


Flutter 개발환경의 다섯 가지 도구와 역할 
- Dart : 프로그래밍 언어
- Flutter SDK : 위젯,엔진,빌드 도구 등 
                    Flutter 개발 기반
- VS Code: 코드 편집 및 디버깅
- Android SDK: Android 빌드 및 에뮬레이터 
                     관련 도구
- Git: 코드 변경 이력 관리


선언형 UI와 명령형 UI
- 명령형: 화면을 어떻게 바꿀지 단계별로 지시한다.
- 선언형: 현재 상태에서 화면이 어떤 모습이어야 
            하는지 표현한다.
- Flutter는 선언형 UI 방식을 중심으로 동작한다.


Widget · Element · RenderObject 트리
- Widget Tree: 화면 구성을 위한 위젯 설정
(무엇을 만들까)
- Element Tree: 위젯의 위치와 정체성, 상태를 연결
(무엇이 같은가)
- RenderObject Tree: 레이아웃과 실제 그리기를 담당
(어떻게 그릴까)

