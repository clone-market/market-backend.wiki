# HOST: 123.123.123.123
<br><br>

바로가기
- [로그인](#로그인)
- [회원가입](#회원가입)
- [아이디, 이메일 중복확인](#아이디-이메일-중복확인)
- [이메일 인증요청](#이메일-인증요청)
- [이메일 인증](#이메일-인증)
- [아이디 찾기](#아이디-찾기)
- [비밀번호 찾기](#비밀번호-찾기)
- [비밀번호 변경](#비밀번호-변경)
- [상품 목록 조회](#상품-목록-조회)


# 로그인
JWT토근을 발급 받습니다.
## REQUEST
### URL
```
GET /api/v2/user/signIn
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|username|String|아이디|O|
|password|String|비밀번호|O|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|토근 발급 성공|
|400|잘못된 요청|

Documents
|Name|Type|Description|
|------|---|---|
|-|String|JWT 토근|
<br>

# 회원가입
## REQUEST
### URL
```
POST /api/v2/user/signUp
```

### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|username|String|아이디|O|
|password|String|비밀번호|O|
|passwordChk|String|비밀번호확인|O|
|name|String|이름|O|
|email|String|이메일|O|
|name|String|이름|O|
|phoneNumber|String|핸드폰번호|O|
|zipCode|String|우편번호|O|
|streetNameAddress|String|도로명주소|O|
|lotNumberAddress|String|지번주소|O|
|detailedAddress|String|상세주소|O|
|birthday|ISO DATATIME|생일 <br>'2021-06-24T05:32:42.406Z'|O|
|gender|'M' or 'F' or 'N'|성별|O|
|agreeYn|'Y' or 'N'|필수동의|O|
|consentReqYn|'Y' or 'N'|개인정보수집 필수|O|
|consentOptYn|'Y' or 'N'|개인정보수집 선택|X|
|smsYn|'Y' or 'N'|광고문자수신|X|
|mailYn|'Y' or 'N'|광고메일 수신|X|
|fourteenYn|'Y' or 'N'|14세이상여부|O|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|회원가입 성공|
|400|잘못된 요청|

ERROR
|Name|Description|
|---|---|
|message|응답 메시지|
|errors|상세 내용|
```
{
    "message": "입력값이 유효하지 않습니다.",
    "errors": {
        "email": "이미 사용중인 이메일입니다.",
        "username": "이미 사용중인 아이디입니다."
    }
}
```
<br>

# 아이디, 이메일 중복확인
해당 메일로 인증코드를 전송합니다.

## REQUEST
### URL
```
GET /api/v2/user/signUp/chk
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|mode|'USERNAME' or 'EMAIL'|모드 선택|O|
|username|String|아이디|X (모드에 맞게 값 입력)|
|email|String|이메일|X (모드에 맞게 값 입력)|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|사용가능한 아이디 또는 이메일|
|400|잘못된 요청, 사용불가|
<br>

# 이메일 인증요청
해당 메일로 인증코드를 전송합니다.
<br>

## REQUEST
### URL
```
GET /api/v2/user/mailAuth
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|email|String|이메일|O|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|이메일 전송 성공|
|400|잘못된 요청|
<br>

# 이메일 인증
메일로 발급된 코드로 이메일을 인증합니다.
<br>

## REQUEST
### URL
```
POST /api/v2/user/mailAuth
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|email|String|이메일|O|
|authCode|String|인증코드|O|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|이메일 인증 성공|
|400|잘못된 요청, 인증실패|
<br>

# 아이디 찾기
## REQUEST
### URL
```
GET /api/v2/user/findId
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|name|String|이름|O|
|email|String|이메일|O|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|정상 응답|
|400|잘못된 요청, 존재하지 않는 계정|
<br>

Documents
|Name|Type|Description|
|------|---|---|
|username|String|조회된 아이디(일부만 공개)|
<br>

# 비밀번호 찾기
## REQUEST
### URL
```
GET /api/v2/user/findPwd
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|name|String|이름|O|
|username|String|아이디|O|
|email|String|이메일|O|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|정상 응답|
|400|잘못된 요청, 존재하지 않는 계정|
<br>

# 비밀번호 변경
## REQUEST
### URL
```
POST /api/v2/user/changePwd
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|email|String|이메일|O|
|password|String|비밀번호|O|
|passwordChk|String|비밀번호확인|O|
<br>

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|비밀번호 변경 성공|
|400|잘못된 요청, 존재하지 않는 계정|

# 상품 목록 조회
## REQUEST
### URL 
```
GET /api/v2/products
```
### Parameter
|Name|Type|Description|Required|
|------|---|---|---|
|orderKeyword|String|정렬조건|X|

## RESPONSE
HTTP STATUS
|Status|Description|
|------|---|
|200|[{"productName":"계란", "price":"1300", "discountRate":"10", "shortDescription":"계란입니다"}, ...]|