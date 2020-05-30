*** 
apt를 통해 설치된 패키지 저장소 : /var/cache/apt/archive/ 
***

## 일괄 관리 


### 1) sudo apt-get update :: 리눅스 패키지 리스트 최신화 
 
* 리눅스는 인터넷에 있는 프로그램 리스트를  /etc/pat/source.list에 관리한다 <br>
 그리고 다운로드할때 source.list를 참조해서 다운로드한다.


### 2) sudo apt-get upgrade :: 설치된 패키지 최신버전으로 설치  

* 현재 설치되어있는 프로그램(패키지)를 모두 새버전으로 업그레이드 한다 

 
### 3) sudo apt-get dist-upgrade :: 설치된 패키지 최신버전으로 설치 ( 의존성 검사 )

 * 의존성 검사란? <br>
=> 내가 사용하는 코드들과 호환될수있는지 검사해서, <br>
   호환될수있는것중에 최신버전으로 교체한다 


***

## 설치, 제거 


### 4) sudo apt-get install 패키지이름 :: 패키지(프로그램) 설치

### 5) sudo apt-get --reinstall install 패키지이름 :: 패키지 재설치

### 6) sudo apt-get remove 패키지이름 :: 패키지 삭제


*  설정파일까지 모두 지움 
sudo apt-get --purge remove 패키지이름 

### 7) sudo apt-get source 패키지이름 :: 소스코드 다운로드 

* 받은 소스코드를 의존성있게 빌드 
sudo apt-get build-dep 패키지이름


***

## 검색 

### 8) sudo apt-cache search 패키지이름 :: 패키지 검색 

### 9) sudo apt-cache show 패키지이름 :: 패키지 정보보기 