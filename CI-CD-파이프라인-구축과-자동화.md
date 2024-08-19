<aside>
💡 도입 배경

> **배포 자동화 및 Auto Scaling된 인스턴스에 배포 적용**
>

생성한 EC2에 직접 git clone을 받아서 애플리케이션을 실행시켜보면서 수동 배포의 불편함을 느끼고 자동화 배포에 대한 내용을 찾아보았습니다.

> **GitHub Actions를 사용한 이유**

`Jenkins`와 `GitHub Actions`이라는 자동화 배포 기술을 찾게되었고, `GitHub`를 활용한 애플리케이션 버전 관리를 함으로 `GitHub Actions`가 더 접근성이 높아보여 사용하게 되었습니다.

> **Docker를 사용한 이유**
> 

`Docker`를 사용하면서 애플리케이션을 서로 다른 환경에서도 일관되게 실행시킬 수 있고, 개발 환경과 운영환경의 차이로 인한 문제를 줄일 수 있다는 점에서 `Docker`를 사용한 배포방식을 사용했스빈다.

> **AWS CodeDeploy를 사용한 이유**
> 

`AWS`를 활용한 인프라를 구축함으로 `AWS`에서 제공하는 `CodeDeploy`라는 기능이 접근성과 호환성이 좋고, `Auto Scaling` 그룹에 대한 배포를 적용해주기 때문에 사용하게 되었습니다.

> **AWS ECR, S3를 사용한 이유**
> 

`ECR`은 `CodeDeploy`를 활용해 `Docker`이미지를 배포하기 위해서 Private Repository의 필요성을 느꼈고, 인터넷을 찾아보니 DockerHub와 AWS ECR을 찾게 되었습니다. `DockerHub`보다 `AWS ECR`이 접근성과 호환성이 좋아 사용하게 되었습니다,

`S3`도 마찬가지로 `CodeDeploy`를 활용해 배포를 실행시키기 위한 appspec.yml 파일과 `Docker`이미지를 `EC2`에 pull받는 스크립트 파일 등을 zip파일로 저장해 업로드하기 위하여 사용했습니다.


✅ 효과

자동화 배포가 적용되어 EC2에 직접 git clone을 받거나 파일을 업로드하지 않고 배포되어 개발자의 불편함을 줄였습니다.