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
- MIME 기본 학습
    - **MIME**는 Multipurpose Internet Mail Extensions의 약자입니다.
        - ASCII 기반의 코드만 전송하던 전자우편에 이미지, 동영상 등 다양한 데이터를 주고받기 위해 개발된 포맷입니다.
        - 인터넷에서 전송되는 **다양한 종류의 데이터(이미지, 음성, 영상 등)를 식별하기 위한 형식**이며, 브라우저가 서버로부터 받은 데이터를 해석할 때 사용합니다.
    - 윈도우에서 사용하는 파일 확장자명과 동일한 역할을 수행하지만, **웹에서는 사실 파일의 확장자는 의미가 없기 때문에** 요청과 응답의 MIME 타입을 맞춰야 합니다.
    - 보통 Text File의 경우 ASCII 기반의 문자열이 저장되어 있다면 해당 규약에 맞게 문자열을 읽으면 됩니다.
    - 그러나 jpg, png 등은 인터넷 상에서 ASCII 형식으로 보낼 수 없는 Binary File입니다.
        - 특별한 가공 없이 그대로 값을 파일에 저장하기 때문에, 이를 해석하려면 해당 파일을 제대로 해석할 수 있는 프로그램이 별도로 필요합니다.
        - 웹 브라우저 상에서 **다양한 형식의 파일을 올바르게 해석하기 위해 서버는 클라이언트에게 자신이 전송하는 데이터의 형식을 지정**하며, 이것이 바로 HTTP Response Header의 **Content-Type**입니다.
        - 클라이언트 역시 **HTTP Request Header의 Accept**를 통해 본인이 받고 싶은 파일의 형식을 지정할 수 있습니다.
    - 보통 [type]/[subtype]의 형태로 Content-Type을 구성합니다.
        - 예를 들어 html 문서는 “text/html”이고, png 이미지는 “image/png”입니다.
        - 만약 일반적인 파일 타입이 아닌 경우(이 파일을 다루기 위한 프로그램이 따로 없는 경우) 기본값으로 application/octet-stream을 사용합니다.
    - 보안 측면에서, 웹 브라우저가 서버로부터 받은 데이터의 MIME 타입을 Content-Type 헤더를 통해 확인하지만, 내용을 직접 분석하여 자동으로 MIME를 추측하기도 합니다. 이를 MIME Sniffing이라고 합니다.
        - MIME 타입을 변조하여 브라우저가 리소스를 다른 형식으로 처리하도록 하면 XSS 공격 등에 악용할 수 있습니다.
        - 구체적으로, 서버가 Content-Type을 “application/javascript”로 설정하여 응답할 때, 악의적인 사용자가 MIME 타입을 html로 조작하여 브라우저가 html을 실행하도록 만들어 주요 정보를 탈취하는 등 공격이 발생할 수 있는 것입니다.
        - 이를 막기 위해 (X-Content-Type-Options: nosniff) 헤더를 설정하여 스니핑을 비활성화하고 서버에서 신뢰성 있게 제공하는 MIME 타입을 온전하게 활용할 수 있게 합니다.
- 과제에서 제시한 대로, 파싱한 파일확장자에 대응되는 형식을 보관하는 매핑 테이블을 만들고자 했으며, 재사용성 및 역할 분리를 위해 별도의 enum 클래스를 생성하여 해당 형식을 관리하였습니다.

## 3단계 - GET으로 회원가입

- 테스트코드 관련 AssertJ 학습
    - 테스트코드 작성을 위해서는 assertXXX로 시작되는 검증용 메서드가 필요합니다.
    - JUnit에서는 자체 라이브러리인 org.junit.jupiter를 통해 해당 메서드들을 작성할 수 있습니다.
        - assertEquals(): 두 값이 같은지 검사합니다.
        - assertTrue(): true인지 검사합니다.
        - assertThrows(): 예외를 던지는지 검사합니다.
    - 그러나, 서드파티 라이브러리인 org.assertj를 통해 더 편리한 테스트코드 작성이 가능합니다.
        1. assertThat을 통해 선형으로(→) 코드를 읽을 수 있기에 가독성에 유리합니다.
            - assertThat(a).isEqualTo(b): a와 b가 같은지 검사합니다.
        2. 테스트가 실패할 경우 더 구체적인 메시지를 제안하여 원인을 빠르게 확인할 수 있습니다.
        3. containsAll, containsExactly 등 편리한 메서드들을 다양하게 제공해주기에 테스트코드 작성 시 생산성을 높일 수 있습니다.
        4. 하나의 값을 상대로 여러 검증을 연속적으로(테스트 체이닝) 실행할 수 있기에 복잡한 테스트 역시 가독성을 크게 해치지 않고 수행할 수 있습니다.
- 싱글톤 패턴 및 동시성 이슈 학습
    - 싱글톤 패턴이란 불필요하게 여러 개의 객체를 메모리 상에 생성하지 않고 오직 하나의 객체만 생성하여 재활용하는 디자인 패턴입니다.
    - 보통 리소스를 많이 차지하는 무거운 클래스일 때 적합하며 메모리를 절약할 수 있다는 장점이 있습니다.
    - 그러나 너무 많은 곳에서 사용할 경우 결합도가 높아지며, 단위 테스트 시 매 테스트마다 인스턴스 상태를 초기화시켜야한다는 번거로움이 있습니다.
    - 또한 멀티스레드 언어인 자바 특성상 싱글톤 객체 생성 과정에 두 스레드가 동시에 진입할 경우 여러 개의 싱글톤 객체가 만들어지는 불상사가 발생하기도 합니다.
    - 이를 막기 위해 Thread-safe Init, Lazy Init,Lazy Holder 등 다양한 방식으로 싱글톤 객체를 생성하여 해당 단점을 보완합니다.
        - 다만 완벽한 방안은 없으며, 성능에 악영향을 끼칠 수 있습니다.
    - 실제로 Mock 모의 객체를 활용하는 다양한 테스트의 경우 싱글턴 코드를 온전하게 테스트하기 어렵습니다.
    - 이처럼 직접 구현할 때 발생할 다양한 단점들을 극복하기 위해 프레임워크의 도움을 받아 패턴의 단점을 보완하면서 그 이점을 얻기도 합니다.
    - Spring에서는 Bean와 Component 어노테이션 지정을 통해 특정 객체를 IoC 컨테이너 내에서 싱글톤으로 관리할 수 있습니다.
        - 둘다 “Bean”을 생성하는 전략이지만 @Bean은 개발자가 통제하기 어려운 외부 라이브러리 관련 메서드, @Component는 개발자가 직접 관리할 수 있는 클래스에 선언할 수 있습니다.
- Redirection 학습
    - 회원가입 후 메인 화면으로 돌아오는 것을 유도하기 위해 /user/create GET 요청을 처리한 후 응답을 index.html의 리소스로 제공하였으나, 실제 리소스 요청 시 /user/index.html과 같이 의도하지 않은 path로 GET 요청이 발생하며 리소스를 불러오는 데 실패하였습니다.
    - 이렇게 특정 동작 후 특정 페이지로 이동해야 할 경우 서버는 “302 Found” HTTP 응답 코드를 제공하여 클라이언트에게 “너 여기 말고 내가 준 링크로 가라”로 요구할 수 있습니다.
    - 이렇게 302 HTTP code를 활용한 Redirection은 로드 밸런싱과 사용자 인증 등에 활용할 수 있습니다.
    - 참고로 “301 Moved Permanently”의 경우 해당 링크가 영구적으로 다른 링크로 변경되었다는 의미입니다.
    - 302를 활용한 Redirection은 구글, 페이스북 등 다양한 빅테크 기업의 로그인에서 활용됩니다.

