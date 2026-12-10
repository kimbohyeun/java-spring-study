
제어:객체를 생성하고, 연결하고, 실행하는 흐름을 누가 결정하느냐
IoC(Inversion of Control):제어 권한을 외부의 주체에게 넘기는 것

기존:개발자가 직접 제어
객체 생성 · 의존관계 연결 · 관리
Main → StudentService → StudentRepository

IoC 방식
Spring Container
객체 생성 · 의존관계 연결 · 관리
StudentService ↔ StudentRepository

중요한 점은 스프링을 사용한다고 개발자가 모든 제어권을 잃는다는 뜻은 아님

객체의 생성과 의존관계 연결 같은 일부 제어를 스프링 컨테이너에 맡김

- IoC: 객체의 생성과 연결 등 제어 권한이 외부로 넘어가는 개념.
- DI: 객체가 필요로 하는 의존 객체를 외부에서 전달받는 구체적인 방법 중 하나.
즉, DI는 IoC를 구현하는 대표적인 방법
