# 준비물
1. 대표자 생년월일
2. 개발용 회사 이메일 계정
3. 영문 사업자등록증(홈택스)
4. 카드정보(카드번호, 유효기간, 비밀번호 앞 두자리, 생년월일)

## [애플 아이디 등록하기](https://idmsa.apple.com/IDMSWebAuth/login?appIdKey=891bd3417a7776362562d2197f89480a8547b108fd934911bcbea0110d07f757&path=%2Fenroll%2Fduns-lookup%2F&rv=1, "apple login link")
 1. 애플 계정 없을 시
  - **Create Apple ID**를 클릭하여 계정 생성 페이지로 이동
  - 회사 공용 아이디로 사용할 시 이메일 입력란에 **회사 계정 이메일**로 등록  
    단, 이메일로 인증을 받을 때 반드시 애플 디바이스가 필요하므로 준비
  - 애플 디바이스에서 *이중인증*을 반드시 켜야 다음 단계로 진행
    > ##### <애플 아이디 이중인증 설정하기>
    > 1. 설정에서 이중인증 켜기
    > - 준비한 애플 디바이스에 생성한 회사 계정 이메일로 로그인
    > - **설정→[사용자 이름]→암호 및 보안**
    > - **이중인증 켜기** 탭→**계속** 탭

    > 2. 신뢰할 수 있는 전화번호 입력 및 확인하기
    > - 애플 사이트에 로그인 시 확인 코드를 받을 전화번호 입력
    > - 확인 코드 받을 방법 선택(문자메세지/음성메세지)
    > - **다음** 탭→입력한 전화번호로 확인 코드 전송
    > - 확인 코드 입력 후 이중인증 켜기 

    > - 위의 방법은 iOS 10.3 이전 버전에서 설정
    > - iOS 10.3 및 이후 버전에서 생성된 일부 애플 아이디는 기본적으로 이중인증으로 보호가 되며 
        이러한 경우에는 이중 인증이 이미 켜져 있음
    > - 주의사항 : 2단계확인 과 이중인증은 다름
## [던스 번호 받기](https://idmsa.apple.com/IDMSWebAuth/signin?appIdKey=891bd3417a7776362562d2197f89480a8547b108fd934911bcbea0110d07f757&path=%2Fenroll%2Fduns-lookup%2F&rv=1, 'duns number setting')
- **던스 번호**: D&B라는 회사에서 사업자 구분을 하기 위해 부여하는 일종의 인식번호, 던스 번호가 있어야만 애플 개발자 계정을 만들 수 있음
 1. 던스 번호 찾기
  - 양식은 모두 영어로 작성(영문사업자등록 증명서 참고)
  - **Country** : Korea, Republic of 선택
  - **Legal Entity Name** : 법인 회사의 영문명
  - **Street Address** : 영문사업자등록 증명서에 나와 있는 주소
  - **State/Province** : 회사가 서울일 경우, *N/A* 선택
  - **Phone Number** : 본인 확인을 위한 국제전화가 걸려오니 연락을 바로 받을 수 있는 핸드폰 번호 기입
  - **Work Email** : 반드시 *소속 회사의 이메일 주소* 입력
 2. 던스 번호 요청하기
  - 양식 작성을 완료한 후 **Continue** 클릭하면 던스 번호가 존재하지 않는다는 알림창이 나타남
  - 1)update your D&B profile 또는 2)체크박스 체크 후 Submit 버튼  클릭
  - 만약 **update your D&B profile** 페이지가 나타날 시 양식 입력
  - 정보가 D&B 측으로 전달이 되면서 던스 번호 생성이 요청됨
  - 1~2일 후 입력한 회사 계정 이메일로 요청을 승인하는 이메일이 수신됨
  - 본인 확인을 위한 070으로 시작되는 국제전화가 올 수 있음
 3. 던스 번호 확인하기
  - 승인이 완료되었다는 Completed 이메일에 D-U-N-S 번호를 확인
  - 애플 개발자 사이트에 접속하여 로그인 후 enroll을 진행
## [애플 개발자 계정 만들기](http://developer.apple.com/programs/enroll/, "start enrollment")
 1. 계정 유형 선택하기
  - 던스 번호를 발급 받고 정식 등록 후 진행
 2. 상세 정보 입력하기
  - **Personal information 입력 양식** : 담당자 이름/회사 연락처/회사 주소를 입력
  - **Romanized Contact Information** : 담당자 이름/회사 주소
 3. DUNS 정보 입력하기
  - **Legal Entity Name** : "던스 번호 찾기"의 양식에서 입력한 법인 회사의 영문명 입력
  - **D-U-N-S Number** : 이메일로 최종 전달 받은 던스번호 입력
  - 작성 후 **Entity Type** : *Company/Organization*(회사/조직) 선택
 4. 상세 정보 입력하기
  - **Website** : 회사 웹사이트 주소
  - **Tax Id/National Id** : 1111111111111 을 입력
  - **Your Work Email** : 대표 이메일
 5. 최종 입력 정보 확인 및 제출
  - Submit 전 최종 입력  된 정보 확인
 6. Enrollment ID 받기
  - 상세정보 입력 후 Enrollment ID 발급 가능
  - 1~2일 소요
  - 이메일 또는 회사 번호 또는 개인 번호로 전화가 걸려옴
## 애플 개발자 계정 결제하기
 - Enrollment ID 에 대한 확인 이메일 또는 전화 받았다면 애플 개발자 계정 - Account 화면이 '진행중'에서 
   **Review the license agreement** 화면으로 바뀜
 - **Purchase** 클릭 후 카드결제 진행
 - 애플 개발자 계정은 **1년 비용이 99USD로 매년 갱신해야 함**
 - 납부가 완료되면 등록 완료 메일이 도착
 - 활성화될 때까지 기다림
 - [앱스토어 커넥트 약관 동의 진행](https://appstoreconnect.apple.com/WebObjects/iTunesConnect.woa/ra/gettingstarted, "appstore connect")
<br/>

> **<참고 사이트>**  
>  - [애플 개발자 사이트](https://developer.apple.com/kr/support/app-account/)  
>  - [애플 개발자 계정: 회사 계정으로 가입하기 상세 가이드](https://app-dev.mytory.net/2021/03/22/register-apple-developer-program-as-organization/)  
>  - [제작 TIP: 애플 개발자 계정 만들기](https://support.guidebook.com/hc/ko/articles/360016100874-%EC%A0%9C%EC%9E%91-TIP-%EC%95%A0%ED%94%8C-%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B3%84%EC%A0%95-%EB%A7%8C%EB%93%A4%EA%B8%B0)  
