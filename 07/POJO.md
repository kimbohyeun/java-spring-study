## POJO: Plain Old Java Object(특별한 기술이나 프레임워크에 종속되지 않은 일반적인 자바 객체)

특정 프레임 워크가 구현을 강제하게 하는 인터페이스 같은 코드의 구조를 종속시키지 않고 그냥 기존의 썡 자바 코드 짜듯이 짜도 된다는것

장점

- 특정 기술에 대한 의존성 감소
- 코드 재사용성 향상
- 테스트하기 쉬운 구조
- 유지보수하기 쉬운 구조
즉, 개발자가 비즈니스 로직 자체에 집중할 수 있게 해줌

        public class Student {

        private String name;
        private int age;

        public Student(String name, int age) {
            this.name = name;
            this.age = age;
        }

        public String getName() {
            return name;
        }

        public int getAge() {
            return age;
        }

        public void introduce() {
            System.out.println(
                "안녕하세요. 저는 " + name + "이고 " + age + "살입니다."
            );
        }
      }
  
이런 코드가 POJO임
