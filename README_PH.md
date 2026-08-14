it seems no frontend module in this repo?

dockercompose

# File: docker-compose.yml
172.30.0.1
INPUT
{
  "pattern": "*"
}
OUTPUT
40 file(s) match "*", most recently modified first:
utils/logger.js
utils/mailer.js
uploads/873409ad6aa037c801ba38a04be33200
uploads/d183bb9d5305772b2082828d4b5f6180
routes/userRoutes.js
test/userRoutes.test.mjs
routes/metricsRoutes.js
public/reset-password.html
routes/loginRoutes.js
package.json
prometheus.yml
package-lock.json
models/metrics.js
models/user.js
middleware/errorHandler.js
middleware/upload.js
middleware/auth.js
middleware/authorize.js
docker-compose.yml
eslint.config.mjs
index.js
controllers/userController.js
dependabot.yml
controllers/authController.js
controllers/metricsController.js
config/db.js
config/swagger.js
config/swagger.json
SECURITY.md
Dockerfile
LICENSE
README.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
.gitignore
.mocharc.json
.nycrc
.env.example
.env.test
.babelrc
Yes, you are correct. There is no dedicated frontend module or application framework (such as React, Vue, Angular, or Next.js) in this repository.

Summary of what this repository contains:
Backend REST API:

Built with Node.js, Express, and PostgreSQL.
Handles authentication (JWT & RBAC), user management, rate limiting, logging, and metrics.
Web / UI Interfaces Included:

Swagger UI (/api-docs): Served via swagger-ui-express for interactive API documentation and testing.
Password Reset Page: A single static HTML file located at public/reset-password.html used for user password resets via token links.
Infrastructure & Admin UIs (via docker-compose.yml):

pgAdmin (Port 5404): Web GUI for PostgreSQL administration.
Grafana (Port 3001): Dashboard UI for metrics visualization.
Prometheus (Port 9090): Metrics collection service.
/Document

