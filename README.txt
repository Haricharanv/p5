Program 5 - Jenkins LTS with Docker CLI (Docker Compose)

1. Clone and open folder
   git clone https://github.com/haricharanv/p5.git
   cd p5

2. Build and start Jenkins container
   docker compose up -d --build

3. Check running container
   docker ps

4. Get initial Jenkins admin password (wait 15-30 seconds if empty)
   docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

5. Open Jenkins Web UI
   Open http://localhost:8080 in browser
   Paste the password from step 4 and choose Install suggested plugins

6. View logs (optional)
   docker logs jenkins

7. Cleanup
   docker compose down -v --rmi local
