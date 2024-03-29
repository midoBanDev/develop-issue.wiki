## Client VPN 엔드포인트 구성 파일 다운로드

### 1. 엔드포인트 선택 후 우측 상단 `클라이언트 구성 다운로드` 클릭

![image](https://github.com/wglee-github/develop-issue/assets/102303114/38e5d8a6-e9ca-4fe6-b6f8-42f802983e38)


<br>

### 2. 팝업 열리면 `클라이언트 구성 다운로드` 클릭

![image](https://github.com/wglee-github/develop-issue/assets/102303114/5aa5d072-22f1-4b95-86f7-11a35ba85f64)

<br>

### 3. 구성 파일 수정
- 파일 다운로드 후 `client-config.ovpn` 파일 열어서 아래 내용 추가해줘야 함.  
- 클라이언트 인증서와 키 경로 맞게 지정한 후 넣을 것.
    ```
    --cert "C:\\Program Files\\OpenVPN\\easy-rsa\\pki\\issued\\client1.domain.tld.crt"
    --key "C:\\Program Files\\OpenVPN\\easy-rsa\\pki\\private\\client1.domain.tld.key"
    ```  
    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/60974da3-e6aa-4f98-9cb8-545f91695ab8)
