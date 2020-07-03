## Best 게시글 노출 (메인 페이지)
* Controller
```java
public String main(Model model) {
	mainCommand = new MainListCommand();
	mainCommand.execute(sqlSession, model);
	return "main";
}
```
* Command
```java
```