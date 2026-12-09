## DI(dependency Injection)의존성 주입

public class StudentRepository {

    public void save(String name) {
        System.out.println(name + " 학생 저장 완료!");
    }
}

public class StudentService {

    private StudentRepository repository;

    public StudentService() {
        this.repository = new StudentRepository();
    }

    public void register(String name) {
        repository.save(name);
    }
}

--> StudentService가 직접 StudentRepository생성 근데, 학생 정보를 저장하는 기능이 여러개가 된다면 StudentService가 어떤 기능을 이용할지 직접 결정해야함(코드를 수정해서)
여기서 문제는 StudentService가 자신의 핵심 업무인 학생 등록뿐만 아니라, 어떤 저장소 객체를 생성해서 사용할지도 책임지고 있다는 것(객체의 생성과 사용이 강하게 결합되어 있는 상태)

그럼? "StudentService가 직접 객체를 생성하지 말고, 외부에서 만들어서 전달해 주면 안 될까?"

public class StudentService {

    private StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    public void register(String name) {
        repository.save(name);
    }
}

기존에 new를 Service내부에서 썼던거와 달리 생성자를 통해서 외부에서 받음
이렇게 외부에서 필요한 객체를 만들어 전달하는 것을 **의존성 주입(DI, Dependency Injection)**이라고 함
정확히는 지금처럼 생성자를 통해 전달하는 방식을 생성자 주입이라고 부름.

결국 이 방식을 통해 역할의 구분이 명확해짐
근데?
우리는 StudentService가 사용할 객체를 외부에서 전달하도록 바꿨지만, 여전히 Main이 객체를 직접 생성하고 있으므로
Main에서도 외부로 넘길수 있지 않을까? --> IoC 
