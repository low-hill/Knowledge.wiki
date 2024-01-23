## Singleton Pattern
싱글톤 디자인 패턴는 클래스가 하나의 인스턴스만 가지도록 하고 여러 번 호출이 되더라도 인스턴스를 새로 생성하지 않고 최초 호출 시에 만들어두었던 인스턴스를 재활용하는 패턴이다.
싱글톤 디자인 패턴는 어플리케이션에서 프로그램 전체에서 사용되는 구성 설정, 데이터베이스 커넥션 풀 또는 로거 관리와 같이 클래스의 인스턴스 수를 하나로 제한하려는 경우에 자주 사용된다.    

* 싱글톤 패턴을 사용하면 리소스를 효율적으로 관리할 수 있다. 
  * 예를 들어 데이터베이스 커넥션 풀을 하나의 인스턴스로 제한하여 많은 수의 데이터베이스 연결을 생성을 방지

* 싱글톤 패턴을 올바르게 구현하면 하나의 인스턴스만 생성되도록 함으로써 스레드 안전성을 제공할 수 있다.
  * 이는 멀티스레드 환경에서 경쟁을 방지하고 적절한 동기화를 보장하기 위해 매우 중요
```
public class ConfigurationManager {
    
    private static ConfigurationManager instance;

    private String databaseUrl;
    private int maxConnections;

    // Private constructor to prevent creating multiple instances
    private ConfigurationManager() {
        this.databaseUrl = "jdbc:mysql://localhost:3306/mydatabase";
        this.maxConnections = 10;
    }

    // Method to get the one and only instance of ConfigurationManager
    public static ConfigurationManager getInstance() {
        if (instance == null) {
            instance = new ConfigurationManager(); // Create the instance if it doesn't exist yet
        }
        return instance;
    }

    // Getter methods for configuration settings
    public String getDatabaseUrl() {
        return databaseUrl;
    }

    public int getMaxConnections() {
        return maxConnections;
    }

    public void setMaxConnections(int maxConnections) {
        this.maxConnections = maxConnections;
    }
}
```