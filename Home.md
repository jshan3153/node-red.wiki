Welcome to the node-red wiki!
# node-red 설치
## [ 로컬 설치 단계 ]
### 1.https://nodered.org/docs/getting-started/local 에서  prerequisites에 나와 있는 supported version of Node.js (https://nodered.org/docs/faq/node-versions) 해당 링크로 따라 가서 설치하고자 하는 버전을 확인한다. 
### 2. Installing Node.js 에서 provides guides 링크로 가면 설치하는 명령어가 나와 있는데, 윈도우 파워셀에서 순대대로 입력한다.

![image](https://github.com/user-attachments/assets/2609d881-d46c-40d8-b9da-638c292d292c)

설치 과정에서 npm -v을 실행해서 아래와 같이 에러가 나타나면, 권한 설정이 차단되어 있는 것임.

![image](https://github.com/user-attachments/assets/a0751c7f-41b5-478b-8407-1f6066aedaf0)

제한된 권한을 풀어주기 위해 아래 명령어처럼 입력하고 'y'를 선택한다.

![image](https://github.com/user-attachments/assets/30aad1fb-5613-4438-9c5a-eb5279fe9a95)

### 3. 다시 https://nodered.org/docs/getting-started/local 페이지로 돌아와서 Installing with npm 설치 명령어 실행

![image](https://github.com/user-attachments/assets/7e97b9e1-40d4-4ff2-880d-344d5d02d023)

### 4. node-red 입력하면 실행된다. 
## [시리얼포트 및 대시보드 설치]
### 1. 메뉴->팔렛트 관리 -> 설치가능 노드 에서 node-red-serialport 와 node-red-dashboard를 선택하여 설치
