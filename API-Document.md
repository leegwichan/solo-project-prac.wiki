<body class="article toc2 toc-left " style=""><div id="MathJax_Message" style="display: none;"></div><div id="header"></div><div id="content">
<h1>solo-project-prac</h1>
<div id="toc" class="toc2" style="">

<div id="toctitle">Table of Contents</div>
<ul class="sectlevel1">
<li><a href="#_다수_회원_정보_조회">1. 다수 회원 정보 조회</a>
<ul class="sectlevel2">
<li><a href="#_200_ok">1.1. 200 OK</a></li>
<li><a href="#_400_miss_query_parameter">1.2. 400 MISS QUERY PARAMETER</a></li>
<li><a href="#_404_not_found">1.3. 404 NOT FOUND</a></li>
</ul>
</li>
<li><a href="#_다수_회원_정보_검색_조회">2. 다수 회원 정보 검색 조회</a>
<ul class="sectlevel2">
<li><a href="#_200_ok_2">2.1. 200 OK</a></li>
<li><a href="#_400_error">2.2. 400 ERROR</a></li>
<li><a href="#_404_not_found_2">2.3. 404 NOT FOUND</a></li>
</ul>
</li>
</ul>
</div>
<div id="preamble">
<div class="sectionbody">
<div class="paragraph">
<p>이충안</p>
</div>
<div class="paragraph">
<p>v1.0.0, 2022.08.16 ~ 17</p>
</div>
<hr>
</div>
</div>
<div class="sect1">
<h2 id="_다수_회원_정보_조회">1. 다수 회원 정보 조회</h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_200_ok">1.1. 200 OK</h3>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/users?page=1&amp;size=10 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 1. request-parameters</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">필수값</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>page</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">page 번호</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">true</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>size</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">page 크기</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">true</p></td>
</tr>
</tbody>
</table>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Content-Length: 478

{
  "data" : [ {
    "userId" : 1,
    "name" : "이충안",
    "companyLocation" : "Korea, 서울시 성북구",
    "companyName" : "안회사",
    "companyType" : "교육계"
  }, {
    "userId" : 2,
    "name" : "삼충안",
    "companyLocation" : "Korea, 서울시 성북구",
    "companyName" : "삼회사",
    "companyType" : "교육계"
  } ],
  "pageInfo" : {
    "page" : 1,
    "size" : 10,
    "totalElements" : 2,
    "totalPages" : 1
  }
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 2. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].userId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 위치</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 타입</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.page</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">현재 페이지</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.size</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">현재 페이지 크기</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.totalElements</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">총 User 수</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.totalPages</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">총 페이지 수</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_400_miss_query_parameter">1.2. 400 MISS QUERY PARAMETER</h3>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/users?page=1 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 400 Bad Request
Content-Type: application/json;charset=UTF-8
Content-Length: 119

{
  "status" : 400,
  "message" : "Required request parameter 'size' for method parameter type int is not present"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 3. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>status</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상태 코드</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>message</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">에러 메세지</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_404_not_found">1.3. 404 NOT FOUND</h3>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/users?page=1&amp;size=10 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 404 Not Found
Content-Type: application/json;charset=UTF-8
Content-Length: 55

{
  "status" : 404,
  "message" : "USER_NOT_FOUND"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 4. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>status</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상태 코드</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>message</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">에러 메세지</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_다수_회원_정보_검색_조회">2. 다수 회원 정보 검색 조회</h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_200_ok_2">2.1. 200 OK</h3>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/users/search?page=1&amp;size=10&amp;class1=%EC%84%9C%EC%9A%B8%EC%8B%9C&amp;type=%EA%B5%90%EC%9C%A1%EA%B3%84 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 5. request-parameters</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">필수값</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>page</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">page 번호</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">true</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>size</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">page 크기</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">true</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>country</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 위치 : 나라</p></td>
<td class="tableblock halign-left valign-top"></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>class1</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 위치 : 소분류1</p></td>
<td class="tableblock halign-left valign-top"></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>class2</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 위치 : 소분류2</p></td>
<td class="tableblock halign-left valign-top"></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 타입</p></td>
<td class="tableblock halign-left valign-top"></td>
</tr>
</tbody>
</table>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Content-Length: 478

{
  "data" : [ {
    "userId" : 1,
    "name" : "이충안",
    "companyLocation" : "Korea, 서울시 성북구",
    "companyName" : "안회사",
    "companyType" : "교육계"
  }, {
    "userId" : 2,
    "name" : "삼충안",
    "companyLocation" : "Korea, 서울시 성북구",
    "companyName" : "삼회사",
    "companyType" : "교육계"
  } ],
  "pageInfo" : {
    "page" : 1,
    "size" : 10,
    "totalElements" : 2,
    "totalPages" : 1
  }
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 6. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].userId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 위치</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회사 타입</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.page</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">현재 페이지</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.size</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">현재 페이지 크기</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.totalElements</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">총 User 수</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>pageInfo.totalPages</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">총 페이지 수</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_400_error">2.2. 400 ERROR</h3>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/users/search?size=10&amp;class1=%EC%84%9C%EC%9A%B8%EC%8B%9C&amp;type=%EA%B5%90%EC%9C%A1%EA%B3%84 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 400 Bad Request
Content-Type: application/json;charset=UTF-8
Content-Length: 119

{
  "status" : 400,
  "message" : "Required request parameter 'page' for method parameter type int is not present"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 7. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>status</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상태 코드</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>message</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">에러 메세지</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_404_not_found_2">2.3. 404 NOT FOUND</h3>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/users/search?page=1&amp;size=10&amp;class1=%EC%84%9C%EC%9A%B8%EC%8B%9C&amp;type=%EA%B5%90%EC%9C%A1%EA%B3%84 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 404 Not Found
Content-Type: application/json;charset=UTF-8
Content-Length: 55

{
  "status" : 404,
  "message" : "USER_NOT_FOUND"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 8. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>status</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상태 코드</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>message</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">에러 메세지</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
</body>