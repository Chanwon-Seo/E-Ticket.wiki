### 정의  
Token Redis Entity의 구조를 Token:Email, Ttl 로 설정하여 Access, Refresh를 각각 분리하여 Redis에 저장하는 구조를 가져서, 해당 유저에 대한 토큰의 값이 2개로 저장이 되는 문제가 발생하였습니다.

### 원인 추론  
한 유저에 대한 Access, Refresh 두 토큰을 따로 관리를 하려다 보니, 자연스럽게 저장되는 데이터가 2배가 되버렸습니다.

### 조사 및 방법 결정  
Access, Refresh 토큰을 관리하는 방법과 장단점에 대해 찾아보았습니다.

### 조사 및 방법 구현  
1. **AccessToken:RefreshToken, Email, Ttl 구조**  
   Entity의 구조를 AccessToken:RefreshToken, Email, Ttl 구조로 변경하였습니다.
   
2. **AccessToken:RefreshToken, Ttl 구조**  
   Entity의 구조를 AccessToken:RefreshToken, Ttl 구조로 변경하였습니다.
   
3. **RefreshToken:AccessToken, Ttl 구조**  
   Entity의 구조를 RefreshToken:AccessToken, Ttl 구조로 변경하였습니다.

### 결과 관찰  
- **1안:** Entity가 유저의 Email까지 갖게 되는데, 토큰 자체에 유저에 대한 데이터가 포함되어 있어서 사실상 불필요한 데이터가 되어버렸습니다.
- **2안:** 유저가 로컬에서 갖고 있는 AccessToken과 RefreshToken 중 만료 기간이 짧은 AccessToken의 재 요청을 위해 RefreshToken을 서버로 전송하나, RefreshToken을 찾기 위해 Key 값으로 AccessToken이 필요해지는 구조가 됨. 만료 기간이 다 되어버린 Token이 Key로 존재하지 않는 문제가 발생합니다.
- **3안:** RefreshToken을 전달 받아 이를 Key값으로 활용해 Access와 Refresh 모두 정상적으로 가져올 수 있게 되었습니다.

### 결론  
3안을 채택하여 저장 값에 불필요한 데이터를 넣지 않고 기존에 발생했던 저장되는 데이터의 양도 줄일 수 있었습니다.