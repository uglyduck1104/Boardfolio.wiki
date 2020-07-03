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
public class MainListCommand implements MainCommand {
	@Override
	public void execute(SqlSession sqlSession, Model model) {
		BoardDao bDao = sqlSession.getMapper(BoardDao.class);
		int nowPage = 1;
		int recordPerPage = 8;
		int begin = (nowPage - 1) * recordPerPage + 1;
		int end = begin + recordPerPage - 1;
		List<BoardDto> todayBestList = bDao.todayBestList(begin, end);
		List<BoardDto> weekBestList = bDao.weekBestList(begin, end);
		List<BoardDto> monthBestList = bDao.monthBestList(begin, end);
		List<BoardDto> yearBestList = bDao.yearBestList(begin, end);
		model.addAttribute("todayBestList", todayBestList);
		model.addAttribute("weekBestList", weekBestList);
		model.addAttribute("monthBestList", monthBestList);
		model.addAttribute("yearBestList", yearBestList);
	}
}
```
* Dao
```java
public List<BoardDto> todayBestList(int begin, int end); // 금일 인기글
public List<BoardDto> weekBestList(int begin, int end); // 주간 인기글
public List<BoardDto> monthBestList(int begin, int end); // 월간 인기글
public List<BoardDto> yearBestList(int begin, int end); // 연간 인기글
```
* Mapper
```xml
<!-- 금일 인기글 -->
<select id="todayBestList" resultType="boardDto">
	SELECT
		*
	FROM
		(SELECT 
			ROWNUM R_NUM, R.*
		FROM
			(SELECT 
				BOARD_NO, TITLE, CONTENTS, MEMBER_ID, BOARD_DT
			FROM 
				BOARD
			WHERE
				BOARD_DT BETWEEN SYSDATE-1 AND SYSDATE	
			ORDER BY
				GOOD_CNT DESC) R)
	WHERE 
		R_NUM BETWEEN #{param1} AND #{param2}
</select>

<!-- 주간 인기글 -->
<select id="weekBestList" resultType="boardDto">
	SELECT
		*
	FROM
		(SELECT 
			ROWNUM R_NUM, R.*
		FROM
			(SELECT 
				BOARD_NO, TITLE, CONTENTS, MEMBER_ID, BOARD_DT
			FROM 
				BOARD
			WHERE
				BOARD_DT BETWEEN SYSDATE-7 AND SYSDATE	
			ORDER BY
				GOOD_CNT DESC) R)
	WHERE 
		R_NUM BETWEEN #{param1} AND #{param2}
</select>

<!-- 월간 인기글 -->
<select id="monthBestList" resultType="boardDto">
	SELECT
		*
	FROM
		(SELECT 
			ROWNUM R_NUM, R.*
		FROM
			(SELECT 
				BOARD_NO, TITLE, CONTENTS, MEMBER_ID, BOARD_DT
			FROM 
				BOARD
			WHERE
				BOARD_DT BETWEEN SYSDATE-30 AND SYSDATE	
			ORDER BY
				GOOD_CNT DESC) R)
	WHERE 
		R_NUM BETWEEN #{param1} AND #{param2}
</select>

<!-- 연간 인기글 -->
<select id="yearBestList" resultType="boardDto">
	SELECT
		*
	FROM
		(SELECT 
			ROWNUM R_NUM, R.*
		FROM
			(SELECT 
				BOARD_NO, TITLE, CONTENTS, MEMBER_ID, BOARD_DT
			FROM 
				BOARD
			WHERE
				BOARD_DT BETWEEN SYSDATE-365 AND SYSDATE	
			ORDER BY
				GOOD_CNT DESC) R)
	WHERE 
		R_NUM BETWEEN #{param1} AND #{param2}
</select>
```