# 프로젝트 상황
Rentaldream 프로젝트의 html 템플릿 및 정적 자원들은 모두 유료 구매한것이기 때문에 Rentaldream-resource 라는 별도의 private repository에서 관리하며, submodule로 등록하여 사용중임

# 문제 상황
![image](https://user-images.githubusercontent.com/65841596/139245718-472cd288-390f-4fed-a821-207a07719ba8.png)

travis CI의 빌드 과정에서 정적 리소스를 업데이트 하는데 Rentaldream-resource 레포지토리에 대하여 접근이 거절됨 

# 해결 과정
 우선 현재 문제의 근본적인 원인은 private repository에 대한 접근 권한을 얻기 전에 git submodule update 명령어가 실행되는 것임.
 travis CI는 submodule이 존재하는 프로젝트에 대해 자동으로 git submodule update 명령을 실행하는데, 이 시점에는 접근 권한이 없기 때문에 permission denied 에러가 발생했던것.
문제 해결을 위해서는 git submodule update 자동 실행을 막고, private repository에 대한 접근 권한을 획득 한 후 직접 git submodule update 명령을 실행해야함.

우선 submodule update 자동 실행을 막기 위해 .travis.yml 파일에 submodule false 옵션 추가

![image](https://user-images.githubusercontent.com/65841596/139248183-4cff4654-2cda-4716-a7db-47a34d6722b1.png)

다음으로 private repository에 대한 접근 권한을 획득 해야하는데, travis에서 공식적으로 4가지의 방법을 지원함

[travis CI 공식 문서](https://docs.travis-ci.com/user/private-dependencies/#dedicated-user-account)
1. deploy key
   - 현재 public repository에 pass phrase로 암호화된 개인키를 포함시키고 접근하고자 하는 private repository에 공개키를 등록하는 방식
   - private repository에서 다른 private repository에 접근하는 경우는 travis client를 통하여 개인키 노출 없이 접근 가능하다.
   - 하지만 깃허브 정책상 하나의 private rpository마다 각각의 개인키와 공개키를 가져야 하므로 여러 private repository에 접근하기 위해서는 그 수만큼 개인키를 등록해줘야한다.
   - 만약 private repository에서 다른 private repository를 참조해야 한다면 아래의 user key를 이용하는게 좋다.
   - [deploy key 설정 방법](https://mlocati.github.io/articles/deploy-to-github-in-travisci-jobs.html)

1. user key(private repository에서만 사용 가능)
   - travis ci에 private repository에 접근할 수 있는 개인키를 등록하는 방식
   - private to private일 경우 가장 효율적인 방법. 공식 홈페이지에 자세하게 나와있다.

1. github password
   - 깃허브 id와 비밀번호를 통해 권한을 얻는 방법. 깃허브에서 현재 password를 이용한 접근은 지원하지 않는 것으로 보인다
   ![스크린샷 2021-10-28 오후 9 38 02](https://user-images.githubusercontent.com/65841596/139256639-58b791cb-2baf-40d8-93d8-5ed3d8dccd9a.png)

1. github access token
   - 공식 홈페이지의 방법을 따라해봤지만, github password와 마찬가지로 deprecated 되었다고 나온다 (혹시 성공하신 분 계신다면 댓글 바랍니다..)

임시 방편으로 나는 deploy key를 통하여 문제를 해결하였다. user key와 github password를 이용한 방식은 사용 불가능하기 때문에 제외했고, github access token 방식도 계속 실패했기 때문에 남은 방법인 deploy key를 사용하였다. 