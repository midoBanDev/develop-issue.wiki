## AWS Client VPN 상호인증 3번 ~ 8번

#### 3번. 다음 명령을 실행하면 EasyRSA 3 Shell이 열린다. 이후 단계는 특별한 설명을 생략한다. 그냥 실행해 주자.
```shell
.\EasyRSA-Start.bat
```
![image](https://github.com/wglee-github/develop-issue/assets/102303114/c59bd224-c134-40a2-9886-9eb90ea25046)

<br>

#### 4번. 다음 명령을 실행
```shell
./easyrsa init-pki
```
![image](https://github.com/wglee-github/develop-issue/assets/102303114/51f50bb3-9cda-4b21-ba60-be6a5b60db84)

<br>

#### 5번. 다음 명령을 실행하면 중간에 'Common Name..'입력 메세지가 나온다. 그냥 '아무입력 없이 엔터'로 넘어가자.
```shell
./easyrsa build-ca nopass
```
![image](https://github.com/wglee-github/develop-issue/assets/102303114/db30b1dd-bff8-4f8e-b020-7dbe4cece927)
![image](https://github.com/wglee-github/develop-issue/assets/102303114/1f7d57fa-9492-45bc-9a86-1554f2f7e43e)

<br>

#### 6번. 다음 명령을 실행하면 중간에 'Confirm request detail' 입력 메세지가 나온다. 'yes' 입력 후 넘어가자
```shell
./easyrsa build-server-full server nopass
```
![image](https://github.com/wglee-github/develop-issue/assets/102303114/b40e3881-27e1-43a5-bb59-c4eb0e505a5f)

<br>

#### 7번.다음 명령을 실행하면 중간에 'Confirm request detail' 입력 메세지가 나온다. 'yes' 입력 후 넘어가자
```shell
# ./easyrsa build-client-full client1.domain.tld nopass
```
![image](https://github.com/wglee-github/develop-issue/assets/102303114/60521020-15a6-4ce3-be64-3d2137bff9fc)

<br>

#### 8번. 다음 명령을 실행하여 EasyRSA 3 Shell을 빠져나오자. 
```shell
# exit
```

<br>

#### 8번까지 진행하면 PKI 폴더가 생성된다,
![image](https://github.com/wglee-github/develop-issue/assets/102303114/aadff6f0-7a9f-417b-9240-eadcccd63706)
![image](https://github.com/wglee-github/develop-issue/assets/102303114/af231471-c818-4218-8791-2dd41a21fb2f)