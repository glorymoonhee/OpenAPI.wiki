## clone 받아서 소스코드를 기존으로 되돌림.

**SearchServlet.java**
```java
    /* encoding을 벗겨내고 검색어를 별도의 keyword 로 저장했던 부분을 주석처리함. */
    SearchResult result = service.search(q, display);
    // request.setAttribute("keyword", q);
    request.setAttribute("results", result);
```

**search.jsp**
```jsp
<!-- ${keyword}를 제거하고 ${results.query}로 대체함.-->
<div class="page-header">
<h1><small>검색어</small>${results.query}</h1>
</div>
```

## 결과
잘 나옴
![http://i.imgur.com/ikP2ps6.png](http://i.imgur.com/ikP2ps6.png)

## 원인
이클립스에서 서버를 시작시킬때 로그 메세지에서 아래와 같이 UTF-8 인코딩으로 설정되었는지 확인합니다.
```
11월 17, 2015 6:32:16 오후 org.apache.tomcat.util.digester.SetPropertiesRule begin
경고: [SetPropertiesRule]{Server/Service/Engine/Host/Context} Setting property 'source' to 'org.eclipse.jst.jee.server:open-api' did not find a matching property.
11월 17, 2015 6:32:16 오후 org.apache.catalina.startup.VersionLoggerListener log
정보: Server version:        Apache Tomcat/7.0.64
.....
11월 17, 2015 6:32:16 오후 org.apache.catalina.startup.VersionLoggerListener log
정보: CATALINA_BASE:         D:\ws-sts\.metadata\.plugins\org.eclipse.wst.server.core\tmp0
.....
11월 17, 2015 6:32:16 오후 org.apache.catalina.startup.VersionLoggerListener log
정보: Command line argument: -Dfile.encoding=UTF-8 
....
```
> 정보: Command line argument: -Dfile.encoding=UTF-8

만일 ms949로 되어있다면 아래와 같이 eclipse encoding을 utf-8로 지정해줍니다.

1. 이클립스 메뉴에서 `Window > Preference` 클릭 후 팝업창 왼쪽 tree 메뉴에서 `General > Workspace` 클릭
1. 아래쪽 `Text file encoding`에서 Other 클릭 후 `utf-8`선택

![http://i.imgur.com/rDkcecu.png](http://i.imgur.com/rDkcecu.png)