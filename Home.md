Welcome to the java_network_calculator wiki!

# Java 소켓 계산기 프로젝트

## 1. 애플리케이션 계층 프로토콜 정의

### 1-1. 클라이언트 요청 (Client → Server)
* 형식: [명령어] [숫자1] [숫자2] (공백 구분)
* 명령어: ADD, SUB, MUL, DIV
* 특수 명령: bye (연결 종료)
* 예시: ADD 10 20

### 1-2. 서버 응답 (Server → Client)
 형식: [상태코드]:[값 또는 오류 메시지] (콜론 구분)
성공 응답 (OK)
    * 예시: `OK:30`
실패 응답 (ERROR)
    * 예시: ERROR:divided by zero
    * 예시: ERROR:Invalid operands. Must be numbers.

## 2. 서버 아키텍처
서버는 동시에 여러 클라이언트의 요청을 처리하기 위해 ThreadPool을 사용합니다.
 main 스레드는 ServerSocket.accept()를 통해 클라이언트의 연결만 받고, 실제 통신 처리는 ClientHandler (Runnable) 클래스에 위임하여 스레드 풀에서 실행합니다.