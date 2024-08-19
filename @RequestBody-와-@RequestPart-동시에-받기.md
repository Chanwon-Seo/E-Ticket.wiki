### 정의  
@RequestBody와 @RequestPart를 사용하여 여러 개의 MultipartFile을 동시에 받지 못하는 문제가 발생하였습니다.

### 원인 추론  
헤더에 포함된 Content-Type이 서로 달라 Spring이 요청을 적절히 매핑하지 못한 것이 문제의 원인으로 추정되었습니다.

### 조사 및 방법 결정  
헤더가 달라도 Spring이 요청을 올바르게 이해할 수 있는 방법을 탐색했습니다.

### 조사 및 방법 구현  
1. **이미지와 DTO를 나누어 받는 방법:**  
   이미지와 DTO를 함께 받지 않고, 각각의 API로 나누어 받는 방법을 고려했습니다.
   
2. **혼합 사용:**  
   multipart/form-data와 application/json을 @ModelAttribute와 @RequestBody로 혼합하여 사용하는 방법을 시도했습니다.
   
3. **DTO를 @RequestPart로 수신:**  
   DTO도 @RequestPart로 수신하는 방법을 시도했습니다.

### 결과 관찰  
3안을 채택하여 @RequestPart("dto") 형태로 @RequestBody 대신 RequestDto를 수신하였고, 요청 시 DTO의 Content-Type을 application/json으로 직접 지정하여 문제를 해결하였습니다.