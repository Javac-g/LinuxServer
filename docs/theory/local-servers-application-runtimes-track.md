# Local Servers, Application Runtimes & Service Hosting

Status: planned. Prerequisite: Level 0 fundamentals. Begin locally, then repeat on the authorized DigitalOcean lab, never production.

## Theory
Explain interpreter vs compiled executable, modules, package managers, scripts, dependencies, working directory, environment variables, HTTP request/response, TCP/UDP sockets, ports, loopback vs wildcard binding, static vs dynamic content, development vs production, hot reload, WebSocket and gRPC.

## Startup reference
Examples require installed tools and suitable project files; inspect project documentation and configuration first.

| Stack | Example |
|---|---|
| Python static | `python3 -m http.server 8000 --bind 127.0.0.1` |
| Python custom | `python3 server.py` |
| Flask | `flask --app app run` |
| Django | `python3 manage.py runserver` |
| FastAPI | `uvicorn main:app --reload` |
| Gunicorn | `gunicorn app:app` |
| Node | `node server.js` |
| npm | `npm start`, `npm run dev` |
| Static JS | `npx http-server` |
| Vite / Next | `npx vite`, `npx next dev` |
| Deno / Bun | `deno run --allow-net server.ts`, `bun run server.ts` |
| Java | `jwebserver -p 8000` (JDK 18+), `java -jar app.jar` |
| Spring | `./gradlew bootRun`, `./mvnw spring-boot:run` |
| PHP | `php -S 127.0.0.1:8000`, `php artisan serve` |
| .NET | `dotnet run`, `dotnet watch run` |
| Go | `go run main.go` |
| Rust | `cargo run` |
| Ruby | `bin/rails server`, `ruby -run -e httpd . -p 8000` |
| Elixir | `mix phx.server` |
| C/C++ | `./server` after compilation |
| Static generators | `hugo server`, `bundle exec jekyll serve` |
| Containers | `docker compose up` |
| Web servers | `sudo systemctl start nginx`, `sudo systemctl start apache2` |

Also compare npm/pnpm/yarn scripts, IDE launch configurations, Makefiles, systemd, PM2, foreground/background jobs, tmux, nohup, and container entrypoints. Learn to discover startup commands from README, package.json, build files, Dockerfile and service units rather than memorize every framework.

## Labs (planned)
1. Create a dedicated directory and index.html in Nano.
2. Serve with Python on loopback; explain every argument. Test in browser and curl.
3. Inspect PID and listening socket with ps and ss -lntp; stop with Ctrl+C.
4. Change port; reproduce and diagnose address-in-use errors.
5. Write minimal Node HTTP server; inspect package.json scripts and Vite hot reload.
6. Build equivalent small HTTP applications in Python, Java, Go, PHP, C#, Rust and other listed ecosystems.
7. Compare static files, REST APIs, WebSocket and gRPC.
8. Test access from another owned device; understand bind address and firewall. Prefer SSH local forwarding for remote dev servers.
9. Manage foreground/background jobs, tmux, systemd and PM2; verify restart behavior.
10. Configure Nginx/Apache reverse proxy, multiple applications, DNS, TLS and Docker.
11. Diagnose missing runtime/dependency, wrong directory, wrong port, wrong bind address, permissions, crash and proxy errors.

## Safety
Use a dedicated directory containing no secrets. Python http.server and framework development servers are not production servers. Bind to loopback by default; never expose a dev server publicly without explicit controlled lab requirements. Do not run applications as root unnecessarily.

## Completion
Independently identify an unfamiliar project stack, discover its startup command, install dependencies safely, launch, inspect process/socket, test HTTP, stop/restart, troubleshoot and explain production deployment differences.

Reference: https://docs.python.org/3/library/http.server.html
