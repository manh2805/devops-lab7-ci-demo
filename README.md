# Lab 7 - CI Pipeline với Jenkins, Maven, Nexus & SonarQube

Họ tên: Đặng Đức Mạnh - MSSV: DTC235180119

## Thành phần

- `docker-compose.yml`: Jenkins (8080), Nexus (8081), SonarQube (9000)
- `sample-java-app/`: project Maven (Calculator + 6 unit test JUnit 5)
- `sample-java-app/Jenkinsfile`: pipeline 6 stage: Checkout → Build → Test → SonarQube → Package → Publish to Nexus
- Job Jenkins `DevOps-Lab7-CI-Pipeline`: Pipeline script from SCM, repo này, nhánh `main`, Poll SCM 5 phút

## Kết quả (build #3)

| Stage | Kết quả |
|-------|---------|
| Checkout | OK |
| Build (`mvn clean compile`) | OK |
| Test (`mvn test`) | 6/6 test pass |
| SonarQube Analysis | ANALYSIS SUCCESSFUL, project `devops-lab7` |
| Package + Archive | `ci-demo-1.0.0-SNAPSHOT.jar` trong Build Artifacts |
| Publish to Nexus | Lỗi 403 |

Stage Publish to Nexus lỗi vì Nexus 3.98 Community Edition bắt buộc tài khoản admin phải chấp nhận EULA trên giao diện web trước khi cho truy cập repository. Khi chưa chấp nhận, mọi request vào `/repository/...` đều trả 403, kể cả bằng tài khoản admin (xem `request.log` của Nexus). Sau khi đăng nhập admin và chấp nhận EULA tại http://localhost:8081, chạy lại job là stage này sẽ pass.

## Ảnh minh chứng (`screenshots/`)

01 docker ps · 02 Jenkins dashboard · 03 Stage View · 04 Console output · 05 Test results 6/6 · 06 Artifacts · 09 Dọn dẹp

## Dọn dẹp

```bash
docker compose down
docker ps -a | grep lab7
```
