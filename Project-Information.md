<img width="650" alt="1" src="https://user-images.githubusercontent.com/73993220/140742165-d0c2f596-281f-4bc4-8d4a-d30f2f76bc39.jpg">


## 💡EC2
👉웹서버를 구성하는 대표 서버입니다. 사양은 [t2.micro]로 프리티어를 사용해서 구성했습니다.  
추후 서버를 추가하여 로드밸런싱을 진행할 예정입니다.

## 💡ElastiCache[cache.t2.micro]

👉 Session이나 Cache 메모리등 In-memory DB를 위해 Redis를 사용하였고 EC2서버를 추가하여 Redis 서버를 구축할 수 있지만 AWS에서는 ElastiCache를 프리티어로 사용할 수 있어 사용하였습니다.  
👉 ElastiCache는 In-memory인 캐시를 간편하게 배포, 운영할 수 있도록 도와주는 서비스입니다.   
👉 일반적인 데이터베이스와 다르게 데이터를 메모리에 올려놓고 사용합니다.이런 형태는 디스크 기반의 데이터 베이스가 아닌 메모리 캐시에서 정보를 검색하고 분석하기 때문에 처리량을 개선할 수 있습니다.

## 💡AWS RDS
👉 MYSQL    
추후 master/slave 분리

## 💡Nginx
👉 무중단 배포를 위해 사용하였습니다. 추후 로드밸런싱도 Nginx 사용 예정. 
👉 Nginx는 전세계에서 가장 많이 사용하는 웹 서버중 하나이다.  

## 💡AWS CodeDeploy   
TravisCI로 Build 된 파일을 EC2 인스턴스로 전달하기 위해 사용하였습니다.  

## 💡s3
👉 프로젝트에 사용되는 이미지를 저장할때 사용하고 배포 자동화를 할때 CodeDeploy는 저장 기능이 없기 때문에 CodeDeploy가 가져갈수 있는 공간입니다.  

## 💡Travis CI
젠킨스는 인스턴스가 하나 더 필요해서 CI툴로는 Travis Ci를 선택하였습니다.   
Travis Ci는 깃헙에서 제공하는 무료 CI 서비스 입니다.  


## 💡서버 
https://console.aws.amazon.com/billing/home?region=ap-northeast-2#/. 





