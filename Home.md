`Welcome to CKMC_SERVER wiki!`

## nginx로 Express 앱 위에 React 얹어서 배포하기

`/etc/nginx/sites-available/default`

```
server {
   server_name ckmc2022.com www.ckmc2022.com
   
   location / {
      root /home/ubuntu/CKMC_CLIENT/build;
      index index.html;
      try_files $uri $uri/ /index.html;
   }

   location /api {
      proxy_pass http://localhost:8000;
   }
}
```
server_name에는 도메인을 적어주고, 

/에서는 리액트 빌드 파일을 띄워줍니다.

이 때, 리액트 라우터 돔을 이용했기 때문에 모든 경로에서 index.html을 띄워줍니다.

/api로 온 요청들은 8000번 포트로 넘겨줍니다.

8000번 포트에서는 pm2가 돌리는 express 서버가 돌아가고 있으므로, 

/api로 온 요청들은 서버에서 받을 수 있습니다. 


## Certbot으로 HTTPS 배포하기

AWS에서 도메인을 구입하면 따로 HTTPS 인증서를 받을 필요가 없습니다..

저의 경우 가비아에서 도메인을 구입했기 때문에 Certbot을 사용했습니다

https://velog.io/@mminjg/express-https-nginx-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0

제가 밥먹듯이 참고하는 글입니다..

## 데이터 스키마 모델링에 관한 고민

해당 프로젝트에서는 NoSQL인 몽고디비를 사용했습니다. 

학생들이 데이터를 모두 업로드한 이후에는 수정, 삭제보다는 조회가 훨씬 빈번하게 일어날 것이고, 그럴 경우 Join이 빈번하게 일어날 것이기에 MongoDB가 좋은 성능을 낼 것이라 생각했기 때문입니다. 

따라서 아래와 같은 구조로 스키마를 구성했습니다. 
![image](https://user-images.githubusercontent.com/48249505/151356034-60d29aa6-3673-46ff-a4cd-81c491c48a94.png)

User와 Author을 분리한 이유는, User가 갖고 있는 중요한 정보(아이디, 비밀번호)가 Author을 조회하는 상황에서 탈취당할 일을 방지하기 위함이었습니다.

User에 대한 조회는 학생 본인이 접속했을 때, Author에 대한 조회는 외부인들이 접속했을 때 일어나도록 구성해둔 것이죠

그러나, 생각보다 추가, 수정, 삭제 기능이 처음 요구사항에서보다 많이 추가되었고, SQL을 선택하지 않은 것을 후회하게 되었습니다.

특정 상황을 예시로 들자면, Episode를 추가/수정/삭제할 때마다 Work, Author, User 모두에게 수정 사항이 반영되어야 했기 때문입니다.

데이터 일관성을 일부 포기해야 NoSQL의 성능과 장점을 살릴 수 있는 것인지, 포기해도 되는 상황이 있을지 고민하였고,

마지막에 댓글 기능을 추가할 때엔 결국 Episode의 하위 항목으로 넣는 방법보다는 SQL처럼 독립된 테이블에서 저장하는 방식을 선택했습니다.