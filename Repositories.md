The Flow repository system is similar to the Spring repository system.
For now, Flow has three different repository type: MongoDB, Redis and InMemory.

The way you create a repository for your datas is as follow:

```java
public User{
  @Id
  private UUID id;
}

public interface UserRepository extends MongoRepository<User, UUID>{

}
```

You can either choose to extends ``fr.omny.flow.api.data.MongoRepository``, ``fr.omny.flow.api.data.RedisRepository``, ``fr.omny.flow.api.data.JavaRepository`` (for in memory data). For now, Flow doesn't support custom Repository, but I'm working on it