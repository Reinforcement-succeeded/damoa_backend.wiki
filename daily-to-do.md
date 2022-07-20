**[프로젝트 기간 내 한 일 업데이트 목록]**

***

### 0714 - 가현

* MySQL 데이터베이스 적용시 에러 해결<br>

<img width="400" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/4bd42539-2446-4661-9501-81097e82b7c1/image.png"><br>
settings.py, cutom+settings.py 생성 후<br>
mysql database 생성 -> migrate 에러발생 (db 테이블 생성 안됨!)<br>
<br>
-> 해결<br>
django 모든 앱 내에 migrations 폴더 없었음 (팀원 한 분이 만들고 공유해주실 때 이 폴더를 .gitignore에 두어서 문제 발생)<br>
article/migrations community/migrations noticeboard/migrations user/migrations 폴더 다시 생성하고<br>
<br>
migrations 폴더 내 __init__.py 파일 추가까지 하니 에러 해결!<br>
처음에는 migrations 폴더 내 각자 테스트한 데이터베이스 내용(0001_initial.py 등)이 섞일까봐 ignore 해두었지만<br>
.gitignore에 둔 migrations 폴더 내 __init__.py 파일 까지는 모든 팀원이 pull 받은 이후에 .gitignore 해야한다는 것을 알게되었음.<br>

### 0719 - 가현
ViewSet 사용해 맡은 파트 백엔드 부분을 구현해보았다.
### 0720 - 가현
ViewSet 사용해 구현한걸 APIView로 바꾸는 작업을 했다.
