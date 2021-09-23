# Docker CLI 명령어
> 참고: [VS Code 사용자를 위한 Docker 소개](https://docs.microsoft.com/ko-kr/visualstudio/docker/tutorials/update-your-app)

## 실행중인 컨테이너 ID 확인
* `docker ps`

## 컨테이너 중지
* `docker stop {container-id}`

## 컨테이너 제거
* `docker rm {container-id}`

<br>

# Docker w. DynamoDB

## 포트 8000에 로컬 DynamoDB 띄우기
```bash
docker pull amazon/dynamodb-local
docker run -p 8000:8000 amazon/dynamodb-local -jar DynamoDBLocal.jar -inMemory -sharedDb
```
* -p: 포트
* -inMemory: DB를 종료할 때 DB의 모든 데이터가 사라짐
* -sharedDb: request region 달라도 같은 공간 사용, 없으면 connection마다 database를 가지게 되어 다른 client인 경우 database를 공유하지 않음

## 쉘 확인
* `http://localhost:8000/shell/`
