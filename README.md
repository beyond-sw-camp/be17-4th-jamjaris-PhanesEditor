![header](https://capsule-render.vercel.app/api?type=waving&color=0:8EC5FC,100:E0C3FC&height=200&section=header&text=Phanes%20Editor&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Real-time%20Collaboration%20on%20Code&descAlignY=60&descAlign=50)

<h1>설치 없이 즐기는 실시간 코드 공유</h1>
<h2>팀워크 강화, Phanes Editor로 완성하세요</h2>

---

## 👨‍👩‍👧‍👦 팀원

<figure>
  <table>
    <tr>
      <td align="center">
        <img src="https://avatars.githubusercontent.com/u/583231?v=4" width="120" height="120" alt="이현식"><br>
        팀원: <a href="https://github.com/why48382">이현식</a>
      </td>
      <td align="center">
        <img src="https://avatars.githubusercontent.com/u/9919?s=200&v=4" width="120" height="120" alt="염준선"><br>
        팀원: <a href="https://github.com/junsun-yeam">염준선</a>
      </td>
    </tr>
  </table>
</figure>

---

## CI/CD 아키텍처

![아키텍처 이미지](doc/CI_CD.png)

## 아키텍처 설명

## 동작 화면

백엔드 배포  
![백엔드 배포](doc/gif/back_deploy.gif)  
프론트 배포  
![프론트 배포](doc/gif/front_deploy.gif)  

## 배포 과정, 무중단 배포 방식 시나리오

**1.push**  
GitHub 프로젝트 main 브랜치에 push 발생  

**2.WebHook**  
GitHub기능인 WebHook을 사용하여 Jenkins로 요청을 전송

**3.Jenkins 실행**  
WebHook요청을 받은 Jenkins의 파이프라인 실행

**4.Pipeline**  
Jenkins Agent Pod 생성
git clone 지정한 GitHub의 프로젝트를 클론실행  
프로젝트 빌드  
kaniko를 통해 docker image 생성  
kaniko를 통해 docker hub 에 push  
SSH로 kubenetes master PC에 접속  
[블루/그린 방식으로 배포](https://github.com/beyond-sw-camp/be17-4th-jamjaris-PhanesEditor/wiki/%EB%B8%94%EB%A3%A8-%EA%B7%B8%EB%A6%B0-%EB%B0%A9%EC%8B%9D-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)

## 젠킨스 파일

[프론트 젠킨스 파일](cicd/front/Jenkinsfile)  
[백엔드 젠킨스 파일](cicd/back/Jenkinsfile)

## K8S 매니페스트

[프론트 디플로이먼트](k8s/front/deployment.yml)  
[프론트 서비스](k8s/front/service.yml)

[백엔드 디플로이먼트](k8s/back/deployment.yml)  
[백엔드 서비스](k8s/back/service.yml)
