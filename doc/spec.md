Nhiệm vụ: Sinh ra mã nguồn dự án Task Manager theo kiến trúc đã mô tả.  
Yêu cầu cụ thể:

1. **Cấu trúc Nx**  
   - apps/api (NestJS backend)  
   - apps/web (React frontend)  
   - libs/dto, libs/types (DTO, interface dùng chung)

2. **Backend (NestJS)**  
   - Auth (JWT + Refresh), User, Task CRUD + filter, WebSocket, Queue (Bull/Redis), Mailer, Logger.  
   - Mongoose schema cho User, Task.  
   - Swagger docs.  
   - Test (Jest unit + e2e).  

3. **Frontend (React)**  
   - Pages: Auth, Dashboard, Settings.  
   - Redux Toolkit + React Query.  
   - Socket.io-client cho realtime.  
   - Export CSV.  
   - i18n (vi/en).  
   - Test (RTL + Cypress).  

4. **DevOps**  
   - Dockerfile (api & web).  
   - docker-compose.yml (api, web, mongo, redis).  
   - GitHub Actions workflow (ci.yml).  

5. **Output format**  
   - JSON array: mỗi phần tử gồm `"path"` và `"content"`.  
   - Bao gồm toàn bộ code chính: controller, service, schema, dto, module, frontend component, test, Dockerfile, docker-compose.yml, CI workflow.  

Mục tiêu: Tạo repo Nx hoàn chỉnh, có thể `docker compose up --build` để chạy Task Manager theo đúng spec trong file ./docs/spec.md.
