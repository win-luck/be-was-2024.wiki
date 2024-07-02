# 웹서버 만들기 1주차

## 1단계 - index.html 응답

- HTTP 기본 학습
    - HyperText Transfer Protocol의 약자로, **이미지/동영상 등 HyperText 기반 데이터(대표적으로 html)를 주고 받는 OSI 7계층의 주요 프로토콜**입니다.
    - 응용 SW들이 주로 사용하는 프로토콜이며, 기본적으로 TCP/IP 프로토콜 위에서 동작합니다.
    - 클라이언트의 요청과 서버의 응답으로 구성된 Client-Server 아키텍쳐입니다.
    - 주로 URL을 통해 네트워크 상 위치를 파악하고, URI를 통해 특정 자원의 식별자를 얻습니다.
        - URL: Uniform Resource Locator, 자원의 정확한 위치 정보를 표현
        - URI: Uniform Resource Identifier, 자원의 위치뿐만 아니라 고유 식별자까지 포함
    - **주요 HTTP 요청 Message Format**
        - Request Line: [Request Method] [Request URI] HTTP/[HTTP version]
            - ex: GET /index.html HTTP/1.1
        - Request Header Files: 요청 헤더 필드
            - ex: Connection: Keep-Alive
        - Optional Message Body: 요청 시 추가로 포함할 데이터
    - **주요 HTTP 응답 Message Format**
        - Status Line : HTTP/[HTTP version] [status code] [reason message]
            - ex: HTTP/1.1 200 OK
        - Response Header Files: 응답 헤더 필드
            - ex: Cache-Control: max-age=1234
        - Optional Message Body: 응답 시 추가로 포함할 데이터
    - **주요 Request Method: GET/PUT/POST/DELETE**
        - GET: 자원을 조회할 때 사용
        - POST: 새로운 자원을 생성할 때 사용
        - PUT: 기존 자원을 업데이트할 때 사용하며, POST과 달리 **멱등성**을 갖습니다.
            - 멱등성: 동일한 연산을 여러 번 가했을 때 결과가 달라지지 않는 성질
        - DELETE: 자원을 삭제할 때 사용
- Thread 기본 학습
    - Process란 메모리에서 실행 중인 프로그램을 의미하며, Thread는 프로세스가 할당받은 자원을 활용해 실질적으로 작업을 실행하는 단위입니다. Process는 적어도 하나의 Thread를 갖습니다.
    - Thread는 Java에서 여러 가지 작업을 병렬적으로 처리하기 위해 사용합니다.
    - Java에서는 JVM을 통해 Thread를 관리하며, Main 스레드에서 스레드를 추가적으로 생성하면 멀티스레드 환경으로 전환됩니다.
    - 이를 통해 스레드를 생성하여 프로세스 내에서 여러 작업을 수행할 수 있는 동시성을 보장합니다.
    - 다만 **밑도 끝도 없이 스레드가 계속 생성된다면 메모리가 점점 포화될 것이고, 당연히 성능저하가 발생**합니다.
    - 이를 극복하기 위해 **스레드를 미리 생성해두고 적절한 작업에 배치 및 회수하는 Thread Pool**이라는 개념이 등장했습니다.
    - Springboot는 Thread Pool 기능을 갖고 있는 Apache Tomcat을 내장서버로 활용하고 있습니다.
- 기존의 Thread 대신 Concurrent 패키지의 함수를 활용하여 스레드를 관리하도록 개편했습니다.
    - 이를 통해 매 **요청마다 별도로 스레드를 생성하는 수고 없이 ExecutorService가 구축한 Thread Pool에서 스레드를 할당받아 사용하고 반환**할 수 있게 되었습니다.
    - 구체적으로 고정된 크기의 스레드 풀을 만드는 **FixedThreadPool과, 일정 시간이 지나면 생성한 스레드를 소멸시키는 CachedThreadPool 등이 존재합니다.**
    - **FixedThreadPool**은 말 그대로 고정된 수의 스레드를 운용하며, 모든 스레드가 바쁘면 작업은 큐에서 대기하게 됩니다. 가용할 스레드 수가 고정되어 있다는 점에서 스레드 생성이 폭주하는 일을 피할 수 있습니다.
    - **CachedThreadPool**은 생성한 스레드를 짧은 시간 동안 소멸시키지 않고 캐싱하며, 적당한 수의 짧은 작업을 지속적으로 수행해야 할 때 유리합니다. 그러나 입출력과 같은 실행 시간을 예측하기 어려운 작업에는 사용을 지양해야 합니다.
    - 서비스마다 스레드 소비를 최적으로 관리하기 위해서 관련 옵션을 커스터마이징할 수 있는 **ThreadPoolExecutor**를 사용하는 경우가 많습니다.
- Header의 각 구성요소를 라인별로 출력하기 위해 BufferedReader와 while문을 활용했습니다.
- Header의 첫 번째 라인인 RequestLine을 파싱하는 메서드는 HttpRequestParser 클래스에 별도로 작성했고, 기능 검증을 위해 JUnit 라이브러리 기반 **단위테스트를 추가**했습니다.
- 한편, 과제 하단에 제시된 Files.readAllBytes() 메서드의 경우 nio 라이브러리이기 때문에, FileInputStream과 BufferInputStream을 함께 사용하여 해당 기능을 구현했습니다.
    - FileInputStream만으로도 해당 기능을 구현할 수는 있지만, **BufferedInputStream을 결합한다면 File과 Memory 사이의 임시 저장소인 Buffer가 File을 한 번에 받은 후 메모리에 전달하기에 성능을 개선**할 수 있습니다.
    - 반면 FileInputStream만을 사용한다면 File은 OS와 JVM을 거쳐서 메모리에 1Byte씩 전달됩니다.
    - 실제로 Java BufferedInputStream의 Default Buffer Size는 8192Bytes이기에, 전송할 데이터의 크기가 8192Bytes를 넘지 않으면 사용하는 것이 바람직합니다.

## 2단계 - 다양한 컨텐츠 타입 지원


## 3단계 - GET으로 회원가입

