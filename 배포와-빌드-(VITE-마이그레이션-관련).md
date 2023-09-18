## 배포 이후 개발사항 반영하기 
작업한 Feature 브랜치를 Develop 브랜치에 합친 이후 진행합니다.  
가이드 시작 브랜치: `develop`  
- `git pull origin develop` github develop 브랜치와 로컬 develop 브랜치 다른 사항 없는지 확인, 동기화
- `git switch main` main 브랜치로 이동  
- `git merge develop` develop 브랜치를 main 브랜치에 병합  
- `git push origin main` 병합한 사항을 github와 동기화 
- `npm build` main 브랜치에서 빌드 진행
- `firebase deploy`  배포에 반영 

### Webpack -> VITE 마이그레이션 이후 배포 가이드 
마이그레이션 이후 처음 접근하셨을 때 .env 의 환경변수명들 수정해주셔야 합니다.`REACT_APP` -> `VITE_API` 
예시) 
```
VITE_API_MAP = 
VITE_API_API_KEY = 
VITE_API_AUTH_DOMAIN = 
VITE_API_PROJECT_ID = 
VITE_API_STORAGE_BUCKET = 
VITE_API_MESSAGING_SENDER_ID = 
VITE_API_APP_ID = 
```
🙋‍♀️ 인증 키와 함께 있는 전체 코드는 디스코드의 프로젝트중 페이지에 올려두었어요! 

- 이후 배포 진행하시려면 firebase init 절차 다시 진행하시면 되는데 아래의 아티클을 참고해주세요~!

https://medium.com/@rajdeepmallick999/vite-firebase-how-to-deploy-react-app-5e5090730147 