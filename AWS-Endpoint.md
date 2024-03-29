## 클라이언트 VPN 엔드포인트 생성

1. **우측 상단에 `클라이언트 VPN 엔드포인트 생성` 클릭**

    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/a47f4f35-ad8f-43ca-a081-6d2ac52abb09)
    
<br><br>

1. **세부정보 및 인증 정보 입력**

    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/d5ca0d1d-8981-47f5-a5b6-b13d334b5783)

     - 이름, 설명은 `선택사항`이다. 생략가능.  
       - `name`을 입력하면 엔드포인트 리스트에서 확인 가능하다.  
        ![image](https://github.com/wglee-github/develop-issue/assets/102303114/6443ddeb-7740-41b9-a232-b2cf0bdb0549)

     - `클라이언트 IPv4` CIDR 입력
       - CIDR(Classless Inter-Domain Routing)
            ```
            Classless Inter-Domain Routing(CIDR)은 인터넷상의 데이터 라우팅 효율성을 향상시키는 IP 주소 할당 방법입니다.
            인터넷에 연결되는 모든 컴퓨터, 서버 및 최종 사용자 디바이스에는 IP 주소라는 고유한 번호가 연결되어 있습니다.  
            디바이스는 이러한 IP 주소를 사용하여 서로 찾고 통신합니다. 조직에서는 CIDR을 사용하여 네트워크에 유연하고  
            효율적으로 IP 주소를 할당합니다.
            ```

     - `서버 인증서 ARN` 항목에서 업로드한 서버 인증서를 선택해 주자.   
     - `상호 인증 사용`을 체크하면 `클라이언트 인증서 ARN` 선택 항목이 나온다.
       - 업로드한 클라이언트 인증서를 선택해 주자.

<br><br>

3. **기타 파라미터 정보 입력**

    ![image](https://github.com/wglee-github/develop-issue/assets/102303114/c204625b-9171-473e-821c-7759fa456b22)  

    - 상황에 따라 입력해야 하는 부분이 다를 것이다. 각자 상황에 맞는 정보를 입력하자.
    - 필요한 정보만 셋팅해야 하는 경우 : 기타 파라미터의 `DNS 서버 1 IP 주소`와 `VPC ID` 입력
    - VPC ID를 선택하면 `대상 네트워크 대상`이 자동 연결된다.

<br><br>

4. **엔드포인트 생성 완료**
   - 엔드포인트 생성 직후 상태는 `Pending-associate`이다. `Available`이 될 때까지 기다려 주자. (내 경우 약 40분 정도 소요 되었음)
   - 이때는 아직 `대상 네트워크 대상`이 연결되기 전이다. 당황하지 말자.  
  
        ![image](https://github.com/wglee-github/develop-issue/assets/102303114/701f3295-064d-4e12-a19d-b7b238dfea3f)

<br><br>

5. **상세 정보 확인**
   - 대상 네트워크 연결
  
        ![image](https://github.com/wglee-github/develop-issue/assets/102303114/4b69a237-684c-4c09-8400-d3ad6c69d7e4)

   - 보안 그룹

        ![image](https://github.com/wglee-github/develop-issue/assets/102303114/55c332ff-4e0e-4221-866b-cf896202b370)

   - 라우팅 테이블

        ![image](https://github.com/wglee-github/develop-issue/assets/102303114/33d53b84-c5a2-4986-8795-6cd62f4787f6)
