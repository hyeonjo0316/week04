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

3장.

SOLID 5대 설계 원칙
- S — SRP: 단일 책임 원칙
- O — OCP: 개방-폐쇄 원칙
- L — LSP: 리스코프 치환 원칙
- I — ISP: 인터페이스 분리 원칙
- D — DIP: 의존성 역전 원칙


클래스 · 객체 · 메시지
- 클래스: 데이터와 행동을 정의하는 설계
- 객체 : 클래스를 바탕으로 실제로 사용하는 대상
- 메세지 : 객체에 특정 책임이나 행동의 
             수행을 요청하는 것


KISS · DRY · YAGNI
- KISS: 불필요하게 복잡하게 만들지 않는다.
- DRY: 같은 지식이나 규칙을 
         여러 곳에 중복해서 관리하지 않는다.
- YAGNI: 지금 필요하지 않은 기능은 미리 만들지 않는다


요구사항의 3요소 
- WHY: 사용자가 해결하려는 문제와 목표는 무엇인가?
- WHAT: 구현할 기능과 범위는 무엇인가?
- PROOF: 완료를 어떻게 관찰하고 확인할 것인가?


수용조건
- Given : 목표 입력란이 비어 있을 때
- When : 사용자가 추가 버튼을 누르면
- Then : 목록은 바뀌지 않고 "목표를 입력하세요"
           가 표시된다
- Evidence : 입력란과 오류 문구가 함께 보이는 실행 화면
4장. 

Flutter의 위젯 개념

보이는것
- Text
- Icon
- Image

배치하는 것
- Row
- Column
- Padding

반응하는 것
- Button
- TextField 
- Navigator


디자인 패턴 3종 
- 생성 패턴
- 구조 패턴
- 행동 패턴
 
싱글턴
- 특정 클래스의 인스턴스를 하나만 생성하고 
  공유하도록 관리한다.

팩토리 메서드 
- 객체 생성 과정을 분리해 
  구체적인 생성 방식에 대한 결합을 줄인다.

데코레이터
- 기존 객체를 감싸 새로운 기능이나 동작을 추가한다.

싱글턴 = 하나만 유지
팩토리 메서드 = 생성 방식 분리
데코레이터 = 기능 추가