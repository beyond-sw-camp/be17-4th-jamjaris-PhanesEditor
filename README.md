![header](https://capsule-render.vercel.app/api?type=waving&color=0:8EC5FC,100:E0C3FC&height=200&section=header&text=Phanes%20Editor&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Real-time%20Collaboration%20on%20Code&descAlignY=60&descAlign=50)

<h1 align="center">설치 없이 즐기는 실시간 코드 공유</h1>
<h3 align="center">팀워크 강화, Phanes Editor로 완성하세요</h3>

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

## 🚀 CI/CD 아키텍처

![아키텍처 이미지](doc/CI_CD.png)

### 🔎 아키텍처 설명

본 프로젝트는 **Kubernetes 기반** 클라우드 네이티브 아키텍처 위에서 동작하며,  
**Jenkins + GitHub Webhook**으로 자동화된 **CI/CD 파이프라인**을 구성했습니다.  
코드 푸시부터 배포까지 전 과정을 자동화하고, **Blue/Green 배포**로 무중단 서비스를 제공합니다.

- **Frontend Pod** : Vue + Nginx (클라이언트 UI 제공)  
- **Backend Pod** : Spring Boot (비즈니스 로직 & API)  
- **Services**
  - `frontend-svc` : 클라이언트 → 프론트엔드 라우팅
  - `backend-svc`  : 프론트엔드 ↔ 백엔드 내부 통신
- **배포 전략** : Blue/Green (신버전과 구버전 동시 운영 → 트래픽 전환 → 즉시 롤백 가능)

> 최종 이용 경로: **브라우저 → frontend-svc → backend-svc**

---


## 🟢 무중단 동작 화면

| 프론트 배포 | 백엔드 배포 |
| --- | --- |
| ![프론트 배포](doc/gif/front_deploy.gif) | ![백엔드 배포](doc/gif/back_deploy.gif) |

---

## ⚙️ 전체 동작 흐름

1. **개발자 → GitHub**
   - `main` 브랜치에 push  
   - GitHub Webhook이 Jenkins로 이벤트 전달

2. **Jenkins 파이프라인 실행**
   - Webhook 수신 → 파이프라인 시작
   - Jenkins **Agent Pod** 생성 → GitHub 프로젝트 clone → 빌드

3. **이미지 빌드 & 레지스트리 푸시**
   - **Kaniko**로 Docker Image 생성 (Docker Daemon 불필요)
   - 생성 이미지를 **Docker Hub**에 push

4. **Kubernetes 배포 (Blue/Green)**
   - Jenkins가 SSH로 Kubernetes Master 접속
   - 신버전 Deployment 생성(Blue/Green 병행)
   - 헬스체크 후 서비스 라우팅 전환
   - 이슈 시 즉시 구버전으로 롤백

> 자세한 전략: [블루/그린 방식으로 배포](https://github.com/beyond-sw-camp/be17-4th-jamjaris-PhanesEditor/wiki/%EB%B8%94%EB%A3%A8-%EA%B7%B8%EB%A6%B0-%EB%B0%A9%EC%8B%9D-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)

---

## 🧩 Jenkins 파이프라인

- [프론트 Jenkinsfile](cicd/front/Jenkinsfile)  
- [백엔드 Jenkinsfile](cicd/back/Jenkinsfile)

---

## 🧭 Kubernetes 매니페스트

- 프론트: [Deployment](k8s/front/deployment.yml) · [Service](k8s/front/service.yml)  
- 백엔드: [Deployment](k8s/back/deployment.yml) · [Service](k8s/back/service.yml)
