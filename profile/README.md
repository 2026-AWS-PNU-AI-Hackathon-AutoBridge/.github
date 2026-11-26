<p align="center"><img src="autobridge-logo.png" alt="AutoBridge" width="420"></p>

# AutoBridge

「2026 AWS X PNU AI 마에스트로 해커톤」 1팀 AutoBridge다. 과제 "BMS 설비 연동 자동화 Agent"로 참가해 아마존웹서비스코리아 공공부문으로부터 **3등** 상을 받았다.

## 만든 것

**[AutoBridge](https://github.com/2026-AWS-PNU-AI-Hackathon-AutoBridge/autobridge)** — 제조사 매뉴얼(PDF · Excel)을 AI가 읽어 BMS 설비 연동 설정을 자동으로 만들고, 가상 설비로 검증까지 하는 서비스다.

건물 자동제어(BMS)에 전력미터 같은 설비를 붙이려면 엔지니어가 수십 쪽짜리 Modbus 레지스터 표를 손으로 옮겨 적어야 한다. AutoBridge는 매뉴얼을 올리면 표를 읽어 표준 포인트로 맞추고, 가상 미터에 실제로 접속해 시험한다. 시험이 실패하면 수리 Agent가 매뉴얼 근거를 다시 읽어 고치고, 사람은 근거가 붙은 결과를 검토 · 승인만 한다.

| 부분 | 기술 |
|---|---|
| AI | Python 3.13 · FastAPI · Amazon Bedrock · Modbus 가상 미터 |
| Backend | Java 21 · Spring Boot · DynamoDB · S3 |
| Frontend | React · TypeScript · Vite |
| Infra | AWS CDK(TypeScript) · ECS · CloudFront · GitHub Actions OIDC |

## 팀원

| 역할 | 담당 |
|---|---|
| Design | [RDavid32](https://github.com/RDavid32) |
| Frontend | [jy0120hp-del](https://github.com/jy0120hp-del) · [6212-ai](https://github.com/6212-ai) |
| Backend | [RDavid32](https://github.com/RDavid32) |
| AI | [JWK0395](https://github.com/JWK0395) |
| Infra | [JWK0395](https://github.com/JWK0395) · [RDavid32](https://github.com/RDavid32) |
