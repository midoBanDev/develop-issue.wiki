## OpenVPN 기반 클라이언트 애플리케이션

### 1. Openvpn 다운로드

- [Openvpn 다운로드 URL](https://openvpn.net/community-downloads/)
  
  ![image](https://github.com/wglee-github/develop-issue/assets/102303114/346d663f-933a-4942-93c9-1676df65be25)

<br>

### 2. Openvpn 설치

- Customize 선택  

    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/ef72f6a4-61d2-4cd8-b70c-11b4043b1c04)

<br>

- OpenSSL Utilites > EasyRSA 3 Certificate managerment Scripts
  - `Entire feature will be installed on local hard drive` 선택

    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/da848263-1e77-4303-9ea0-16524514b544)

<br>

### 3. Client 엔드포인트 구성 파일 설정

- 1단계에서 생성한 PKI 파일 복사해서 `C:\Program Files\OpenVPN\easy-rsa` 에 붙여넣기.
- 설치 한 Openvpn 실행.  
  - 실행하면 윈도우 우측 하단 빠른실행 메뉴 클릭하면 PC 모양 아이콘 있음.  
- AWS Client 엔드포인트 구성 파일(client-config.ovpn) Import  

    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/75a39ccd-ad4f-4125-a60b-d586da9055b3)

    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/eb4365fe-80a9-4d69-8271-bd0b72d32471)

 