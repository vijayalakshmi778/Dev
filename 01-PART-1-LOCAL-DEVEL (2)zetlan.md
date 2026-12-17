# Part 1 – Ubuntu, VS Code, GitHub, Node.js Microservices and Docker

**Project:** Enterprise DevOps Platform  
**Part 1 outcome:** A working six-container Node.js platform and PostgreSQL database on your Ubuntu laptop, tested locally and pushed to GitHub.  
**Primary machine:** Your Ubuntu laptop. EC2 is not used as a development workstation.

> **Version and support note (checked 17 December 2026):** Use Node.js 24 LTS (or 26 LTS after validating all dependencies), Docker Engine with the Compose v2 plugin, and PostgreSQL 16 for this learning build. Pin image digests and package lockfiles for controlled production builds. Node.js lists 24 and 26 as LTS lines; do not use an odd/current or end-of-life line for production. Official references are at the end of this file.

## 0. What you are building

The local system contains these independently deployable services:

| Component | Container/service name | Responsibility | Local port |
|---|---|---|---:|
| API Gateway | `api-gateway` | Single client entry point; forwards `/api/users`, `/api/products`, `/api/orders` | 8080 |
| User Service | `user-service` | Create/read users | 3001 |
| Product Service | `product-service` | Create/list products and stock | 3002 |
| Order Service | `order-service` | Validate orders, reserve stock, enqueue payment | 3003 |
| Payment Worker | `payment-worker` | Simulated payment processing from PostgreSQL job queue | none |
| Notification Worker | `notification-worker` | Processes notification jobs and writes structured logs | none |
| PostgreSQL | `postgres` | Shared relational database for the learning system | 5432 (host) |

The two workers use a PostgreSQL-backed queue with `FOR UPDATE SKIP LOCKED`, which demonstrates safe concurrent claiming for this small lab. It is not a replacement for a dedicated message broker at high throughput. Payments are simulated; no real payment provider or card data is used.

### Request flow

1. A client calls the gateway.
2. The gateway forwards to the relevant service over Docker's private network.
3. The Order Service inserts an order and a `payment` job in one database transaction.
4. The Payment Worker claims the job, marks the order `paid`, then creates a `notification` job.
5. The Notification Worker claims the notification and emits a JSON log line.

## 1. Prepare Ubuntu

**Objective:** Update the laptop and install common utilities.  
**Where:** Ubuntu terminal or VS Code integrated terminal.  
**Folder:** Any directory.

**Command 1 – Update package metadata**
```bash
sudo apt update
```
Expected: package indexes refresh without an error.  
Verify: `apt list --upgradable`.

**Command 2 – Install base utilities**
```bash
sudo apt install -y ca-certificates curl gnupg git jq unzip zip make gcc g++ python3 python3-venv
```
Expected: packages install successfully.  
Verify: `git --version && curl --version && jq --version && python3 --version`.

**Command 3 – Confirm OS and architecture**
```bash
cat /etc/os-release
```
```bash
uname -m
```
Expected: an Ubuntu release and typically `x86_64` (or `aarch64` for ARM). Use architecture-specific downloads later if required.

**Troubleshooting:** If `apt update` reports repository or DNS errors, check network connectivity, system date/time, `/etc/apt/sources.list.d/`, and retry. Do not disable package-signature checks to get past an error.

**Checkpoint:** Ubuntu package management works, and `git`, `curl`, `jq`, and Python are available.

## 2. VS Code setup

**Objective:** Keep source code on the laptop and edit it in VS Code.  
**Where:** Browser for download; Ubuntu terminal for verification; VS Code editor for files.

Install Visual Studio Code using the official Ubuntu `.deb` package or Microsoft’s official APT repository instructions: <https://code.visualstudio.com/docs/setup/linux>. Do not download an unofficial repackaged build.

Recommended extensions (install from the VS Code Extensions view):

- Docker (`ms-azuretools.vscode-docker`)
- ESLint (`dbaeumer.vscode-eslint`)
- Prettier (`esbenp.prettier-vscode`)
- YAML (`redhat.vscode-yaml`)
- HashiCorp Terraform (`hashicorp.terraform`)
- Kubernetes (`ms-kubernetes-tools.vscode-kubernetes-tools`)
- GitLens (`eamodio.gitlens`)
- REST Client (`humao.rest-client`)

**Command 1 – Verify VS Code launcher**
```bash
code --version
```
Expected: version, commit, and architecture lines. If `code` is not found, reopen the terminal after installing VS Code or use the application launcher and enable the shell command according to Microsoft’s Linux instructions.

**Checkpoint:** VS Code opens and the extensions are installed. Do not install or edit application files on EC2.

## 3. Install Docker Engine and Compose v2

**Objective:** Run the application locally with Docker Compose.  
**Where:** Ubuntu terminal.  
**Folder:** Any directory.

Use Docker’s official APT repository procedure (not an unverified convenience script).

**Command 1 – Add prerequisites**
```bash
sudo apt update
```
```bash
sudo apt install -y ca-certificates curl
```

**Command 2 – Add Docker’s signing key**
```bash
sudo install -m 0755 -d /etc/apt/keyrings
```
```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```
```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**Command 3 – Add the official repository**
```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc

EOF
```

**Command 4 – Install Docker Engine, Buildx and Compose plugin**
```bash
sudo apt update
```
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Command 5 – Enable Docker at boot**
```bash
sudo systemctl enable --now docker
```

**Command 6 – Verify Docker**
```bash
sudo docker run --rm hello-world
```
Expected: a message beginning `Hello from Docker!`.

**Command 7 – Verify Compose v2**
```bash
docker compose version
```
Expected: `Docker Compose version v2...`.

**Optional convenience:** Docker access without `sudo` requires membership in the `docker` group, which is effectively root-level access on the machine. Use only on a personal development laptop you control.
```bash
sudo usermod -aG docker "$USER"
```
Sign out and sign in again, then verify:
```bash
docker run --rm hello-world
```

**Troubleshooting:** If permission is denied on `/var/run/docker.sock`, re-login after group change and check `groups`. If the daemon is down, run `sudo systemctl status docker` and `sudo systemctl start docker`. Never solve permissions by making the socket world-writable.

**Checkpoint:** `docker run hello-world` and `docker compose version` both work.

## 4. Install Node.js 24 LTS (optional local runtime)

**Objective:** Use the same Node major locally and in containers. Docker remains the canonical runtime for the project.  
**Where:** Ubuntu terminal.

Install through `nvm` from its official repository/release instructions: <https://github.com/nvm-sh/nvm>. Inspect the current official installation instructions before running the installer; do not copy an old third-party script.

After installing `nvm`, open a new terminal.

**Command 1 – Install and select Node.js 24**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash

source ~/.bashrc

command -v nvm



nvm install 24
```
```bash
nvm use 24
```
```bash
nvm alias default 24
```

**Command 2 – Verify runtime and package manager**
```bash
node --version
```
```bash
npm --version
```
Expected: Node `v24.x` and an npm version bundled with that Node release. The Dockerfile below also uses Node 24.

**Checkpoint:** `node` and `npm` execute locally. If you prefer not to install Node, execute npm commands in a Node container and keep the repository on the laptop.

## 5. Configure Git and create the GitHub repository

**Objective:** Track the project and store source in GitHub.  
**Where:** Ubuntu terminal and GitHub website.  
**Folder:** `~/enterprise-devops-platform`.

**Command 1 – Configure Git identity**
```bash
git config --global user.name "YOUR_DISPLAY_NAME"
```
```bash
git config --global user.email "YOUR_GITHUB_VERIFIED_EMAIL"
```
Replace these placeholders with your own values. Do not put passwords or tokens in Git config.

**Command 2 – Verify configuration**
```bash
git config --global --list
```

**GitHub website:** Create a new empty repository named `enterprise-devops-platform`. Do not initialize it with a README, license, or `.gitignore`, because those will be created locally. Keep it private while learning; you can make it public after checking for secrets and personal data.

### SSH authentication

**Command 1 – Create an Ed25519 key**
```bash
ssh-keygen -t ed25519 -C "YOUR_GITHUB_VERIFIED_EMAIL"
```
Accept the default file path and protect the key with a passphrase.

**Command 2 – Start the SSH agent and add the key**
```bash
eval "$(ssh-agent -s)"
```
```bash
ssh-add ~/.ssh/id_ed25519
```

**Command 3 – Print the public key**
```bash
cat ~/.ssh/id_ed25519.pub
```
Copy the complete public key (never the private `id_ed25519` file) into GitHub → Settings → SSH and GPG keys → New SSH key.

**Command 4 – Test authentication**
```bash
ssh -T git@github.com
```
Expected: GitHub identifies the account and states that shell access is not provided.

**Checkpoint:** SSH authentication succeeds. Use `git@github.com:YOUR_GITHUB_USERNAME/enterprise-devops-platform.git` as the remote URL.

## 6. Create the local project structure

**Objective:** Create the exact monorepo layout.  
**Where:** Ubuntu terminal, then VS Code Explorer.  
**Root:** `~/enterprise-devops-platform`.

**Command 1 – Create directories**
```bash
mkdir -p ~/enterprise-devops-platform/{database/init,docker,scripts,services/{api-gateway,user-service,product-service,order-service,payment-worker,notification-worker}/src,services/{api-gateway,user-service,product-service,order-service,payment-worker,notification-worker}/test,docs}
```

**Command 2 – Open the project**
```bash
code ~/enterprise-devops-platform
```

Final structure (files are created in the following sections):
```text
enterprise-devops-platform/
├── .env.example
├── .gitignore
├── .dockerignore
├── package.json
├── eslint.config.js
├── docker-compose.yml
├── database/init/001-schema.sql
├── docker/Dockerfile.node-service
├── scripts/smoke-test.sh
├── services/
│   ├── api-gateway/{package.json,src/index.js,src/routes.js,test/routes.test.js}
│   ├── user-service/{package.json,src/index.js,src/validation.js,test/validation.test.js}
│   ├── product-service/{package.json,src/index.js,src/validation.js,test/validation.test.js}
│   ├── order-service/{package.json,src/index.js,src/validation.js,test/validation.test.js}
│   ├── payment-worker/{package.json,src/index.js,src/job.js,test/job.test.js}
│   └── notification-worker/{package.json,src/index.js,src/format.js,test/format.test.js}
└── docs/ (architecture notes, screenshots and runbooks you add)
```

**Checkpoint:** VS Code Explorer shows the root folder and all six service folders.

## 7. Create project metadata and local environment files

### 7.1 Root `package.json`

**File:** `~/enterprise-devops-platform/package.json`  
**Create with:** VS Code Explorer → New File.  
**Purpose:** Root lint command; application dependencies remain isolated per service.

```json
{
  "name": "enterprise-devops-platform",
  "private": true,
  "type": "module",
  "scripts": {
    "lint": "eslint 'services/**/*.js'",
    "test": "set -e; for d in services/*; do npm test --prefix \"$d\"; done"
  },
  "devDependencies": {
    "@eslint/js": "^9.0.0",
    "eslint": "^9.0.0",
    "globals": "^15.0.0"
  }
}
```

### 7.2 ESLint config

**File:** `eslint.config.js` at project root.
```javascript
import js from '@eslint/js';
import globals from 'globals';

export default [
  { ignores: ['**/node_modules/**', '**/coverage/**'] },
  js.configs.recommended,
  {
    files: ['services/**/*.js'],
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: { ...globals.node, ...globals.es2022 }
    },
    rules: {
      'no-console': 'off',
      'no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      'no-constant-condition': 'error'
    }
  }
];
```

### 7.3 `.gitignore`

**File:** `.gitignore` at root.
```gitignore
.env
.env.*
!.env.example
node_modules/
coverage/
.DS_Store
*.log
*.pem
*.key
*.tfstate
*.tfstate.*
.terraform/
terraform.tfvars
terraform.tfvars.json
security/alertmanager.local.yaml
```

### 7.4 `.dockerignore`

**File:** `.dockerignore` at root.
```dockerignore
.git
.github
.env
.env.*
**/node_modules
**/coverage
**/*.log
terraform.tfstate*
.terraform
```

### 7.5 Environment example

**File:** `.env.example` at root. This is a local-only example, not an AWS production secret store.
```dotenv
POSTGRES_DB=enterprise_devops
POSTGRES_USER=app_user
POSTGRES_PASSWORD=localdev_change_this_password
POSTGRES_PORT=5432
GATEWAY_PORT=8080
USER_SERVICE_URL=http://user-service:3001
PRODUCT_SERVICE_URL=http://product-service:3002
ORDER_SERVICE_URL=http://order-service:3003
PGHOST=postgres
PGPORT=5432
PGDATABASE=enterprise_devops
PGUSER=app_user
PGPASSWORD=localdev_change_this_password
```

**Command 1 – Create your ignored local `.env`**
```bash
cp .env.example .env
```
Edit `.env` in VS Code and change the development password. Do not commit `.env`.

**Command 2 – Install root lint dependencies and generate lockfile**
```bash
npm install
```
Expected: root `package-lock.json` appears.  
Verify: `npm exec eslint -- --version`.

**Checkpoint:** `.env` exists locally, `.env.example` stays shareable, and root dependencies are locked.

## 8. Create the PostgreSQL schema

**Objective:** Define tables and seed a demo catalog.  
**Where:** VS Code editor.  
**File:** `database/init/001-schema.sql`.

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE IF NOT EXISTS users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL CHECK (length(trim(name)) BETWEEN 2 AND 120),
  email TEXT NOT NULL UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL CHECK (length(trim(name)) BETWEEN 2 AND 160),
  price_cents INTEGER NOT NULL CHECK (price_cents >= 0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  product_id UUID NOT NULL REFERENCES products(id),
  quantity INTEGER NOT NULL CHECK (quantity BETWEEN 1 AND 50),
  total_cents INTEGER NOT NULL CHECK (total_cents >= 0),
  status TEXT NOT NULL DEFAULT 'pending_payment'
    CHECK (status IN ('pending_payment', 'paid', 'payment_failed')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  kind TEXT NOT NULL CHECK (kind IN ('payment', 'notification')),
  payload JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending', 'processing', 'succeeded', 'dead')),
  attempts INTEGER NOT NULL DEFAULT 0,
  available_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS jobs_claim_idx
  ON jobs (kind, status, available_at, created_at);
CREATE INDEX IF NOT EXISTS orders_user_idx ON orders (user_id, created_at DESC);

INSERT INTO products (name, price_cents, stock)
SELECT 'Demo keyboard', 4999, 25
WHERE NOT EXISTS (SELECT 1 FROM products WHERE name = 'Demo keyboard');

INSERT INTO products (name, price_cents, stock)
SELECT 'Demo mouse', 1999, 40
WHERE NOT EXISTS (SELECT 1 FROM products WHERE name = 'Demo mouse');
```

**Save:** `Ctrl+S`. The SQL runs automatically the first time the Compose database volume is initialized.  
**Checkpoint:** File exists. If you change init SQL after PostgreSQL has initialized, the init script will not automatically rerun; reset only the disposable local DB volume using the warning in Step 17.

## 9. Create User Service

**Objective:** Create and retrieve users.  
**Where:** VS Code editor.  
**Service directory:** `services/user-service`.

### 9.1 `services/user-service/package.json`
```json
{
  "name": "user-service",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/index.js", "test": "node --test" },
  "dependencies": { "express": "^5.1.0", "pg": "^8.16.0" }
}
```

### 9.2 `services/user-service/src/validation.js`
```javascript
export function validateUser(input) {
  const name = typeof input?.name === 'string' ? input.name.trim() : '';
  const email = typeof input?.email === 'string' ? input.email.trim().toLowerCase() : '';
  if (name.length < 2 || name.length > 120) return { ok: false, error: 'name must contain 2 to 120 characters' };
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return { ok: false, error: 'email must be valid' };
  return { ok: true, value: { name, email } };
}
```

### 9.3 `services/user-service/src/index.js`
```javascript
import express from 'express';
import pg from 'pg';
import { validateUser } from './validation.js';

const { Pool } = pg;
const app = express();
const port = Number(process.env.PORT || 3001);
const pool = new Pool({
  host: process.env.PGHOST || 'localhost',
  port: Number(process.env.PGPORT || 5432),
  database: process.env.PGDATABASE || 'enterprise_devops',
  user: process.env.PGUSER || 'app_user',
  password: process.env.PGPASSWORD,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000
});

app.use(express.json({ limit: '100kb' }));
app.get('/healthz', (_req, res) => res.json({ status: 'ok', service: 'user-service' }));
app.get('/readyz', async (_req, res) => {
  try { await pool.query('SELECT 1'); res.json({ status: 'ready' }); }
  catch { res.status(503).json({ status: 'not_ready' }); }
});
app.post('/users', async (req, res, next) => {
  const result = validateUser(req.body);
  if (!result.ok) return res.status(400).json({ error: result.error });
  try {
    const { rows } = await pool.query(
      'INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id, name, email, created_at',
      [result.value.name, result.value.email]
    );
    return res.status(201).json(rows[0]);
  } catch (error) {
    if (error.code === '23505') return res.status(409).json({ error: 'email already exists' });
    return next(error);
  }
});
app.get('/users/:id', async (req, res, next) => {
  try {
    const { rows } = await pool.query(
      'SELECT id, name, email, created_at FROM users WHERE id = $1', [req.params.id]
    );
    if (!rows[0]) return res.status(404).json({ error: 'user not found' });
    return res.json(rows[0]);
  } catch (error) { return next(error); }
});
app.use((error, _req, res, _next) => {
  console.error(JSON.stringify({ level: 'error', service: 'user-service', message: error.message }));
  res.status(500).json({ error: 'internal server error' });
});

const server = app.listen(port, () => console.log(JSON.stringify({ level: 'info', service: 'user-service', port })));
async function shutdown(signal) {
  console.log(JSON.stringify({ level: 'info', service: 'user-service', signal }));
  server.close(async () => { await pool.end(); process.exit(0); });
  setTimeout(() => process.exit(1), 10000).unref();
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

### 9.4 `services/user-service/test/validation.test.js`
```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
import { validateUser } from '../src/validation.js';

test('validateUser normalizes valid input', () => {
  const result = validateUser({ name: ' Ada Lovelace ', email: 'ADA@example.com' });
  assert.equal(result.ok, true);
  assert.deepEqual(result.value, { name: 'Ada Lovelace', email: 'ada@example.com' });
});

test('validateUser rejects invalid email', () => {
  assert.equal(validateUser({ name: 'Ada', email: 'not-an-email' }).ok, false);
});
```

## 10. Create Product Service

**Objective:** List products and add products with safe integer prices and stock.  
**Where:** VS Code editor.  
**Service directory:** `services/product-service`.

### 10.1 `services/product-service/package.json`
```json
{
  "name": "product-service",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/index.js", "test": "node --test" },
  "dependencies": { "express": "^5.1.0", "pg": "^8.16.0" }
}
```

### 10.2 `services/product-service/src/validation.js`
```javascript
export function validateProduct(input) {
  const name = typeof input?.name === 'string' ? input.name.trim() : '';
  const priceCents = Number(input?.priceCents);
  const stock = Number(input?.stock);
  if (name.length < 2 || name.length > 160) return { ok: false, error: 'name must contain 2 to 160 characters' };
  if (!Number.isSafeInteger(priceCents) || priceCents < 0) return { ok: false, error: 'priceCents must be a non-negative integer' };
  if (!Number.isSafeInteger(stock) || stock < 0) return { ok: false, error: 'stock must be a non-negative integer' };
  return { ok: true, value: { name, priceCents, stock } };
}
```

### 10.3 `services/product-service/src/index.js`
```javascript
import express from 'express';
import pg from 'pg';
import { validateProduct } from './validation.js';

const { Pool } = pg;
const app = express();
const port = Number(process.env.PORT || 3002);
const pool = new Pool({
  host: process.env.PGHOST || 'localhost', port: Number(process.env.PGPORT || 5432),
  database: process.env.PGDATABASE || 'enterprise_devops', user: process.env.PGUSER || 'app_user',
  password: process.env.PGPASSWORD, max: 10, connectionTimeoutMillis: 5000
});
app.use(express.json({ limit: '100kb' }));
app.get('/healthz', (_req, res) => res.json({ status: 'ok', service: 'product-service' }));
app.get('/readyz', async (_req, res) => {
  try { await pool.query('SELECT 1'); res.json({ status: 'ready' }); }
  catch { res.status(503).json({ status: 'not_ready' }); }
});
app.get('/products', async (_req, res, next) => {
  try {
    const { rows } = await pool.query('SELECT id, name, price_cents AS "priceCents", stock FROM products ORDER BY name');
    return res.json(rows);
  } catch (error) { return next(error); }
});
app.post('/products', async (req, res, next) => {
  const result = validateProduct(req.body);
  if (!result.ok) return res.status(400).json({ error: result.error });
  try {
    const { name, priceCents, stock } = result.value;
    const { rows } = await pool.query(
      'INSERT INTO products (name, price_cents, stock) VALUES ($1, $2, $3) RETURNING id, name, price_cents AS "priceCents", stock',
      [name, priceCents, stock]
    );
    return res.status(201).json(rows[0]);
  } catch (error) { return next(error); }
});
app.use((error, _req, res, _next) => {
  console.error(JSON.stringify({ level: 'error', service: 'product-service', message: error.message }));
  res.status(500).json({ error: 'internal server error' });
});
const server = app.listen(port, () => console.log(JSON.stringify({ level: 'info', service: 'product-service', port })));
async function shutdown(signal) {
  server.close(async () => { await pool.end(); process.exit(0); });
  setTimeout(() => process.exit(1), 10000).unref();
  console.log(JSON.stringify({ level: 'info', service: 'product-service', signal }));
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

### 10.4 `services/product-service/test/validation.test.js`
```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
import { validateProduct } from '../src/validation.js';

test('validateProduct accepts a valid product', () => {
  assert.deepEqual(validateProduct({ name: 'Keyboard', priceCents: 2500, stock: 4 }), {
    ok: true, value: { name: 'Keyboard', priceCents: 2500, stock: 4 }
  });
});

test('validateProduct rejects fractional price', () => {
  assert.equal(validateProduct({ name: 'Keyboard', priceCents: 1.5, stock: 2 }).ok, false);
});
```

## 11. Create Order Service

**Objective:** Atomically check stock, create an order, reserve stock and enqueue a payment job.  
**Where:** VS Code editor.  
**Service directory:** `services/order-service`.

### 11.1 `services/order-service/package.json`
```json
{
  "name": "order-service",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/index.js", "test": "node --test" },
  "dependencies": { "express": "^5.1.0", "pg": "^8.16.0" }
}
```

### 11.2 `services/order-service/src/validation.js`
```javascript
export function validateOrder(input) {
  const userId = typeof input?.userId === 'string' ? input.userId : '';
  const productId = typeof input?.productId === 'string' ? input.productId : '';
  const quantity = Number(input?.quantity);
  const uuid = /^[0-9a-f]{8}-[0-9a-f]{4}-[1-8][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
  if (!uuid.test(userId) || !uuid.test(productId)) return { ok: false, error: 'userId and productId must be UUIDs' };
  if (!Number.isInteger(quantity) || quantity < 1 || quantity > 50) return { ok: false, error: 'quantity must be an integer from 1 to 50' };
  return { ok: true, value: { userId, productId, quantity } };
}
```

### 11.3 `services/order-service/src/index.js`
```javascript
import express from 'express';
import pg from 'pg';
import { validateOrder } from './validation.js';

const { Pool } = pg;
const app = express();
const port = Number(process.env.PORT || 3003);
const pool = new Pool({
  host: process.env.PGHOST || 'localhost', port: Number(process.env.PGPORT || 5432),
  database: process.env.PGDATABASE || 'enterprise_devops', user: process.env.PGUSER || 'app_user',
  password: process.env.PGPASSWORD, max: 10, connectionTimeoutMillis: 5000
});
app.use(express.json({ limit: '100kb' }));
app.get('/healthz', (_req, res) => res.json({ status: 'ok', service: 'order-service' }));
app.get('/readyz', async (_req, res) => {
  try { await pool.query('SELECT 1'); res.json({ status: 'ready' }); }
  catch { res.status(503).json({ status: 'not_ready' }); }
});
app.post('/orders', async (req, res, next) => {
  const validation = validateOrder(req.body);
  if (!validation.ok) return res.status(400).json({ error: validation.error });
  const { userId, productId, quantity } = validation.value;
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const user = await client.query('SELECT id FROM users WHERE id = $1', [userId]);
    if (!user.rowCount) {
      await client.query('ROLLBACK');
      return res.status(404).json({ error: 'user not found' });
    }
    const product = await client.query(
      'SELECT id, price_cents, stock FROM products WHERE id = $1 FOR UPDATE', [productId]
    );
    if (!product.rowCount) {
      await client.query('ROLLBACK');
      return res.status(404).json({ error: 'product not found' });
    }
    if (product.rows[0].stock < quantity) {
      await client.query('ROLLBACK');
      return res.status(409).json({ error: 'insufficient stock' });
    }
    const totalCents = product.rows[0].price_cents * quantity;
    const order = await client.query(
      'INSERT INTO orders (user_id, product_id, quantity, total_cents) VALUES ($1, $2, $3, $4) RETURNING id, user_id AS "userId", product_id AS "productId", quantity, total_cents AS "totalCents", status, created_at',
      [userId, productId, quantity, totalCents]
    );
    await client.query('UPDATE products SET stock = stock - $1 WHERE id = $2', [quantity, productId]);
    await client.query(
      'INSERT INTO jobs (kind, payload) VALUES ($1, $2::jsonb)',
      ['payment', JSON.stringify({ orderId: order.rows[0].id, totalCents })]
    );
    await client.query('COMMIT');
    return res.status(202).json({ ...order.rows[0], message: 'order accepted; payment is asynchronous' });
  } catch (error) {
    await client.query('ROLLBACK').catch(() => {});
    return next(error);
  } finally { client.release(); }
});
app.get('/orders/:id', async (req, res, next) => {
  try {
    const { rows } = await pool.query(
      'SELECT id, user_id AS "userId", product_id AS "productId", quantity, total_cents AS "totalCents", status, created_at, updated_at FROM orders WHERE id = $1',
      [req.params.id]
    );
    if (!rows[0]) return res.status(404).json({ error: 'order not found' });
    return res.json(rows[0]);
  } catch (error) { return next(error); }
});
app.use((error, _req, res, _next) => {
  console.error(JSON.stringify({ level: 'error', service: 'order-service', message: error.message }));
  res.status(500).json({ error: 'internal server error' });
});
const server = app.listen(port, () => console.log(JSON.stringify({ level: 'info', service: 'order-service', port })));
async function shutdown(signal) {
  console.log(JSON.stringify({ level: 'info', service: 'order-service', signal }));
  server.close(async () => { await pool.end(); process.exit(0); });
  setTimeout(() => process.exit(1), 10000).unref();
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

### 11.4 `services/order-service/test/validation.test.js`
```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
import { validateOrder } from '../src/validation.js';

test('validateOrder accepts UUIDs and an integer quantity', () => {
  const result = validateOrder({ userId: '550e8400-e29b-41d4-a716-446655440000', productId: '550e8400-e29b-41d4-a716-446655440001', quantity: 2 });
  assert.equal(result.ok, true);
  assert.equal(result.value.quantity, 2);
});

test('validateOrder rejects quantity zero', () => {
  const result = validateOrder({ userId: '550e8400-e29b-41d4-a716-446655440000', productId: '550e8400-e29b-41d4-a716-446655440001', quantity: 0 });
  assert.equal(result.ok, false);
});
```

## 12. Create Payment Worker

**Objective:** Claim payment jobs and simulate a successful payment. This worker never handles actual card details.  
**Where:** VS Code editor.  
**Service directory:** `services/payment-worker`.

### 12.1 `services/payment-worker/package.json`
```json
{
  "name": "payment-worker",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/index.js", "test": "node --test" },
  "dependencies": { "pg": "^8.16.0" }
}
```

### 12.2 `services/payment-worker/src/job.js`
```javascript
export function paymentSucceeded(jobPayload) {
  return Boolean(jobPayload && typeof jobPayload.orderId === 'string' && Number.isInteger(jobPayload.totalCents) && jobPayload.totalCents >= 0);
}
```

### 12.3 `services/payment-worker/src/index.js`
```javascript
import pg from 'pg';
import { paymentSucceeded } from './job.js';

const { Pool } = pg;
const pool = new Pool({
  host: process.env.PGHOST || 'localhost', port: Number(process.env.PGPORT || 5432),
  database: process.env.PGDATABASE || 'enterprise_devops', user: process.env.PGUSER || 'app_user',
  password: process.env.PGPASSWORD, max: 5, connectionTimeoutMillis: 5000
});
const pollMs = Number(process.env.POLL_INTERVAL_MS || 2000);
let running = true;

async function claimJob() {
  const { rows } = await pool.query(`
    WITH candidate AS (
      SELECT id FROM jobs
      WHERE kind = 'payment' AND status = 'pending' AND available_at <= now()
      ORDER BY created_at FOR UPDATE SKIP LOCKED LIMIT 1
    )
    UPDATE jobs SET status = 'processing', attempts = attempts + 1, updated_at = now()
    WHERE id IN (SELECT id FROM candidate)
    RETURNING id, payload, attempts
  `);
  return rows[0] || null;
}

async function handleJob(job) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    if (!paymentSucceeded(job.payload)) throw new Error('invalid payment job payload');
    const orderResult = await client.query(
      "UPDATE orders SET status = 'paid', updated_at = now() WHERE id = $1 RETURNING id, user_id",
      [job.payload.orderId]
    );
    if (!orderResult.rowCount) throw new Error(`order ${job.payload.orderId} does not exist`);
    await client.query("UPDATE jobs SET status = 'succeeded', updated_at = now() WHERE id = $1", [job.id]);
    await client.query(
      'INSERT INTO jobs (kind, payload) VALUES ($1, $2::jsonb)',
      ['notification', JSON.stringify({ orderId: job.payload.orderId, userId: orderResult.rows[0].user_id, event: 'order_paid' })]
    );
    await client.query('COMMIT');
    console.log(JSON.stringify({ level: 'info', service: 'payment-worker', event: 'payment_simulated_success', orderId: job.payload.orderId }));
  } catch (error) {
    await client.query('ROLLBACK').catch(() => {});
    const status = job.attempts >= 5 ? 'dead' : 'pending';
    await pool.query('UPDATE jobs SET status = $1, available_at = now() + interval \'10 seconds\', updated_at = now() WHERE id = $2', [status, job.id]);
    console.error(JSON.stringify({ level: 'error', service: 'payment-worker', jobId: job.id, message: error.message, retryStatus: status }));
  } finally { client.release(); }
}

async function loop() {
  while (running) {
    try { const job = await claimJob(); if (job) await handleJob(job); else await new Promise((resolve) => setTimeout(resolve, pollMs)); }
    catch (error) {
      console.error(JSON.stringify({ level: 'error', service: 'payment-worker', message: error.message }));
      await new Promise((resolve) => setTimeout(resolve, pollMs));
    }
  }
}
async function shutdown(signal) {
  running = false;
  console.log(JSON.stringify({ level: 'info', service: 'payment-worker', signal }));
  await pool.end();
  process.exit(0);
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
console.log(JSON.stringify({ level: 'info', service: 'payment-worker', event: 'worker_started' }));
await loop();
```

### 12.4 `services/payment-worker/test/job.test.js`
```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
import { paymentSucceeded } from '../src/job.js';

test('payment job accepts a valid simulated payment payload', () => {
  assert.equal(paymentSucceeded({ orderId: 'order-1', totalCents: 1200 }), true);
});

test('payment job rejects a malformed payload', () => {
  assert.equal(paymentSucceeded({ orderId: 3, totalCents: -1 }), false);
});
```

## 13. Create Notification Worker

**Objective:** Process notification jobs and emit structured logs. No email/SMS provider is contacted.  
**Where:** VS Code editor.  
**Service directory:** `services/notification-worker`.

### 13.1 `services/notification-worker/package.json`
```json
{
  "name": "notification-worker",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/index.js", "test": "node --test" },
  "dependencies": { "pg": "^8.16.0" }
}
```

### 13.2 `services/notification-worker/src/format.js`
```javascript
export function formatNotification(payload) {
  if (!payload || typeof payload.orderId !== 'string' || typeof payload.event !== 'string') {
    throw new Error('invalid notification payload');
  }
  return { channel: 'log-only', event: payload.event, orderId: payload.orderId, userId: payload.userId ?? null };
}
```

### 13.3 `services/notification-worker/src/index.js`
```javascript
import pg from 'pg';
import { formatNotification } from './format.js';

const { Pool } = pg;
const pool = new Pool({
  host: process.env.PGHOST || 'localhost', port: Number(process.env.PGPORT || 5432),
  database: process.env.PGDATABASE || 'enterprise_devops', user: process.env.PGUSER || 'app_user',
  password: process.env.PGPASSWORD, max: 5, connectionTimeoutMillis: 5000
});
const pollMs = Number(process.env.POLL_INTERVAL_MS || 2000);
let running = true;

async function claimJob() {
  const { rows } = await pool.query(`
    WITH candidate AS (
      SELECT id FROM jobs
      WHERE kind = 'notification' AND status = 'pending' AND available_at <= now()
      ORDER BY created_at FOR UPDATE SKIP LOCKED LIMIT 1
    )
    UPDATE jobs SET status = 'processing', attempts = attempts + 1, updated_at = now()
    WHERE id IN (SELECT id FROM candidate)
    RETURNING id, payload, attempts
  `);
  return rows[0] || null;
}

async function processJob(job) {
  try {
    const notification = formatNotification(job.payload);
    console.log(JSON.stringify({ level: 'info', service: 'notification-worker', ...notification }));
    await pool.query("UPDATE jobs SET status = 'succeeded', updated_at = now() WHERE id = $1", [job.id]);
  } catch (error) {
    const status = job.attempts >= 5 ? 'dead' : 'pending';
    await pool.query('UPDATE jobs SET status = $1, available_at = now() + interval \'10 seconds\', updated_at = now() WHERE id = $2', [status, job.id]);
    console.error(JSON.stringify({ level: 'error', service: 'notification-worker', jobId: job.id, message: error.message, retryStatus: status }));
  }
}

while (running) {
  try { const job = await claimJob(); if (job) await processJob(job); else await new Promise((resolve) => setTimeout(resolve, pollMs)); }
  catch (error) {
    console.error(JSON.stringify({ level: 'error', service: 'notification-worker', message: error.message }));
    await new Promise((resolve) => setTimeout(resolve, pollMs));
  }
}
async function shutdown(signal) {
  running = false;
  console.log(JSON.stringify({ level: 'info', service: 'notification-worker', signal }));
  await pool.end();
  process.exit(0);
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

### 13.4 `services/notification-worker/test/format.test.js`
```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
import { formatNotification } from '../src/format.js';

test('formatNotification produces a log-only message', () => {
  assert.deepEqual(formatNotification({ orderId: 'o-1', userId: 'u-1', event: 'order_paid' }), {
    channel: 'log-only', event: 'order_paid', orderId: 'o-1', userId: 'u-1'
  });
});

test('formatNotification rejects incomplete payloads', () => {
  assert.throws(() => formatNotification({ orderId: 'o-1' }), /invalid notification payload/);
});
```

## 14. Create the API Gateway

**Objective:** Expose one HTTP entry point and forward to internal services.  
**Where:** VS Code editor.  
**Service directory:** `services/api-gateway`.

### 14.1 `services/api-gateway/package.json`
```json
{
  "name": "api-gateway",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/index.js", "test": "node --test" },
  "dependencies": { "express": "^5.1.0" }
}
```

### 14.2 `services/api-gateway/src/routes.js`
```javascript
export function buildTargetUrl(baseUrl, originalUrl, prefix) {
  const suffix = originalUrl.slice(prefix.length) || '/';
  return new URL(suffix, baseUrl.endsWith('/') ? baseUrl : `${baseUrl}/`);
}
```

### 14.3 `services/api-gateway/src/index.js`
```javascript
import express from 'express';
import { buildTargetUrl } from './routes.js';

const app = express();
const port = Number(process.env.PORT || 8080);
app.use(express.json({ limit: '100kb' }));
app.get('/healthz', (_req, res) => res.json({ status: 'ok', service: 'api-gateway' }));

function forward(baseUrl, prefix) {
  return async (req, res) => {
    try {
      const target = buildTargetUrl(baseUrl, req.originalUrl, prefix);
      const headers = { 'content-type': req.get('content-type') || 'application/json' };
      const hasBody = !['GET', 'HEAD'].includes(req.method);
      const upstream = await fetch(target, {
        method: req.method,
        headers,
        body: hasBody ? JSON.stringify(req.body ?? {}) : undefined,
        signal: AbortSignal.timeout(8000)
      });
      res.status(upstream.status);
      const contentType = upstream.headers.get('content-type');
      if (contentType) res.set('content-type', contentType);
      const body = await upstream.text();
      return res.send(body);
    } catch (error) {
      console.error(JSON.stringify({ level: 'error', service: 'api-gateway', upstream: baseUrl, message: error.message }));
      return res.status(502).json({ error: 'upstream service unavailable' });
    }
  };
}

app.use('/api/users', forward(process.env.USER_SERVICE_URL || 'http://localhost:3001', '/api/users'));
app.use('/api/products', forward(process.env.PRODUCT_SERVICE_URL || 'http://localhost:3002', '/api/products'));
app.use('/api/orders', forward(process.env.ORDER_SERVICE_URL || 'http://localhost:3003', '/api/orders'));
app.get('/readyz', async (_req, res) => {
  const targets = [process.env.USER_SERVICE_URL, process.env.PRODUCT_SERVICE_URL, process.env.ORDER_SERVICE_URL].filter(Boolean);
  try {
    const responses = await Promise.all(targets.map((url) => fetch(new URL('/readyz', url), { signal: AbortSignal.timeout(3000) })));
    if (responses.some((response) => !response.ok)) return res.status(503).json({ status: 'not_ready' });
    return res.json({ status: 'ready' });
  } catch { return res.status(503).json({ status: 'not_ready' }); }
});
app.use((error, _req, res, _next) => {
  console.error(JSON.stringify({ level: 'error', service: 'api-gateway', message: error.message }));
  res.status(500).json({ error: 'internal server error' });
});
app.listen(port, () => console.log(JSON.stringify({ level: 'info', service: 'api-gateway', port })));
```

### 14.4 `services/api-gateway/test/routes.test.js`
```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
import { buildTargetUrl } from '../src/routes.js';

test('buildTargetUrl removes gateway prefix and retains resource path', () => {
  assert.equal(buildTargetUrl('http://user-service:3001', '/api/users/123', '/api/users').href,
    'http://user-service:3001/123');
});

test('buildTargetUrl maps a collection route to root', () => {
  assert.equal(buildTargetUrl('http://user-service:3001', '/api/users', '/api/users').href,
    'http://user-service:3001/');
});
```

## 15. Generate package lockfiles, lint and unit-test all services

**Objective:** Lock dependency resolutions and catch basic code issues before building images.  
**Where:** VS Code integrated terminal.  
**Folder:** `~/enterprise-devops-platform`.

**Command 1 – Generate a lockfile in every service**
```bash
for d in services/*; do npm install --prefix "$d"; done
```
Expected: each service directory has its own `package-lock.json` and `node_modules`.

**Command 2 – Run unit tests**
```bash
npm test
```
Expected: each service’s Node test runner reports passing tests. The root script uses `set -e`, so it stops immediately on the first failing service. Run the failing service separately with `npm test --prefix services/SERVICE_NAME` to inspect it in isolation.

**Command 3 – Run ESLint**
```bash
npm run lint
```
Expected: no lint errors. If `no-unused-vars` catches a variable, remove it or use it rather than suppressing the rule.

**Command 4 – Validate JSON files**
```bash
for f in package.json services/*/package.json; do jq empty "$f" || exit 1; done
```
Expected: no output and exit code 0.

**Checkpoint:** All six unit test suites and the linter pass.

## 16. Create the shared multi-stage Dockerfile

**Objective:** Produce small, non-root images without copying local `node_modules`. One parameterized Dockerfile is used consistently for all six services.  
**Where:** VS Code editor.  
**File:** `docker/Dockerfile.node-service` at project root; Docker build context is the repository root.

```dockerfile
# Build with: docker build -f docker/Dockerfile.node-service --build-arg SERVICE=api-gateway -t api-gateway:dev .
FROM node:24-bookworm-slim AS dependencies
WORKDIR /app
ARG SERVICE
COPY services/${SERVICE}/package.json services/${SERVICE}/package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

FROM node:24-bookworm-slim AS runtime
ARG SERVICE
ENV NODE_ENV=production
WORKDIR /app
COPY --from=dependencies --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node services/${SERVICE}/package.json ./package.json
COPY --chown=node:node services/${SERVICE}/src ./src
USER node
EXPOSE 8080
CMD ["node", "src/index.js"]
```

The `SERVICE` build argument must match a directory under `services/`. Workers do not expose a network port; `EXPOSE 8080` is only image metadata and does not publish a host port. Compose publishes the gateway only.

**Security note:** This learning Dockerfile uses a major-version base tag for readability. A production pipeline should pin `node:24-bookworm-slim@sha256:<verified-digest>`, update it deliberately, rebuild frequently, and scan the result. Never assume a floating tag is immutable.

**Checkpoint:** File saved; each service has both `package.json` and `package-lock.json`.

## 17. Create Docker Compose

**Objective:** Run PostgreSQL and all six services with startup dependencies and health checks.  
**Where:** VS Code editor.  
**File:** `docker-compose.yml` at project root.

```yaml
name: enterprise-devops-platform

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "127.0.0.1:${POSTGRES_PORT}:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 3s
      retries: 15
    restart: unless-stopped

  user-service:
    build:
      context: .
      dockerfile: docker/Dockerfile.node-service
      args: { SERVICE: user-service }
    environment: &db-env
      PGHOST: postgres
      PGPORT: 5432
      PGDATABASE: ${POSTGRES_DB}
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
      PORT: 3001
    depends_on:
      postgres: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3001/readyz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 4s
      retries: 5
    restart: unless-stopped

  product-service:
    build:
      context: .
      dockerfile: docker/Dockerfile.node-service
      args: { SERVICE: product-service }
    environment:
      <<: *db-env
      PORT: 3002
    depends_on:
      postgres: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3002/readyz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 4s
      retries: 5
    restart: unless-stopped

  order-service:
    build:
      context: .
      dockerfile: docker/Dockerfile.node-service
      args: { SERVICE: order-service }
    environment:
      <<: *db-env
      PORT: 3003
    depends_on:
      postgres: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3003/readyz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 4s
      retries: 5
    restart: unless-stopped

  payment-worker:
    build:
      context: .
      dockerfile: docker/Dockerfile.node-service
      args: { SERVICE: payment-worker }
    environment: *db-env
    depends_on:
      postgres: { condition: service_healthy }
    restart: unless-stopped

  notification-worker:
    build:
      context: .
      dockerfile: docker/Dockerfile.node-service
      args: { SERVICE: notification-worker }
    environment: *db-env
    depends_on:
      postgres: { condition: service_healthy }
    restart: unless-stopped

  api-gateway:
    build:
      context: .
      dockerfile: docker/Dockerfile.node-service
      args: { SERVICE: api-gateway }
    environment:
      PORT: 8080
      USER_SERVICE_URL: http://user-service:3001
      PRODUCT_SERVICE_URL: http://product-service:3002
      ORDER_SERVICE_URL: http://order-service:3003
    ports:
      - "127.0.0.1:${GATEWAY_PORT}:8080"
    depends_on:
      user-service: { condition: service_healthy }
      product-service: { condition: service_healthy }
      order-service: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:8080/readyz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 4s
      retries: 5
    restart: unless-stopped

volumes:
  postgres_data:
```

**Important:** YAML anchors are supported by Compose. The `&db-env` mapping contains `PORT: 3001`; the product and order service mappings override it. Workers ignore `PORT`.

**Command 1 – Validate Compose interpolation and structure**
```bash
docker compose config --quiet
```
Expected: no output and exit code 0. If variables are missing, confirm `.env` exists beside `docker-compose.yml`.

**Command 2 – Build every service image**
```bash
docker compose build
```
Expected: all six Node images build successfully. PostgreSQL is pulled, not built.

**Command 3 – Start services**
```bash
docker compose up -d
```
Expected: Compose creates the network and volume, starts PostgreSQL, waits for healthy database, then starts app containers.

**Command 4 – Check state**
```bash
docker compose ps
```
Expected: database, gateway and API services show `healthy`; workers show `running`.

**Command 5 – Inspect recent logs**
```bash
docker compose logs --tail=50
```
Expected: JSON startup log lines. The worker containers should report `worker_started`.

### Database reset warning

To re-run `001-schema.sql` from scratch, the following destroys the local PostgreSQL volume and all local users/orders/products. Use only when you are comfortable losing this disposable lab data.
```bash
docker compose down -v
```
Then start again with `docker compose up -d --build`.

**Checkpoint:** `docker compose ps` shows healthy services and no restart loop.

## 18. Run end-to-end integration test

**Objective:** Create a user, list seeded products, create an order, and observe asynchronous payment and notification processing.  
**Where:** Ubuntu terminal – project root.  
**Prerequisite:** `curl` and `jq` installed; Compose stack healthy.

**Command 1 – Confirm gateway readiness**
```bash
curl -fsS http://localhost:8080/readyz | jq .
```
Expected: `{"status":"ready"}`.

**Command 2 – Create a user**
```bash
USER_JSON=$(curl -fsS -X POST http://localhost:8080/api/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Demo User","email":"demo.user@example.test"}')
```
Expected: JSON with `id`, `name`, `email`, and `created_at`.

**Command 3 – Store the returned user ID**
```bash
USER_ID=$(printf '%s' "$USER_JSON" | jq -r .id)
```
```bash
echo "$USER_ID"
```
Expected: UUID.

**Command 4 – List seeded products**
```bash
PRODUCTS=$(curl -fsS http://localhost:8080/api/products)
```
```bash
printf '%s' "$PRODUCTS" | jq .
```
Expected: Demo keyboard and Demo mouse. Select the keyboard ID:
```bash
PRODUCT_ID=$(printf '%s' "$PRODUCTS" | jq -r '.[] | select(.name == "Demo keyboard") | .id' | head -n 1)
```

**Command 5 – Create an order**
```bash
ORDER_JSON=$(curl -fsS -X POST http://localhost:8080/api/orders \
  -H 'Content-Type: application/json' \
  -d "{\"userId\":\"$USER_ID\",\"productId\":\"$PRODUCT_ID\",\"quantity\":1}")
```
```bash
printf '%s' "$ORDER_JSON" | jq .
```
Expected: HTTP 202, a new order ID and `pending_payment` status. The API response explicitly says payment is asynchronous.

**Command 6 – Capture the order ID**
```bash
ORDER_ID=$(printf '%s' "$ORDER_JSON" | jq -r .id)
```

**Command 7 – Wait briefly, then check order status**
```bash
sleep 3
```
```bash
curl -fsS "http://localhost:8080/api/orders/$ORDER_ID" | jq .
```
Expected: `paid` after the Payment Worker handles the job.

**Command 8 – Confirm notification worker processed the message**
```bash
docker compose logs --since=2m notification-worker
```
Expected: JSON with `event: order_paid` and the order ID.

**Command 9 – Confirm job states in PostgreSQL**
```bash
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT kind,status,attempts,created_at FROM jobs ORDER BY created_at DESC LIMIT 10;"'
```
Expected: payment and notification jobs have `succeeded` status.

**Checkpoint:** A complete order reaches `paid`, stock decreases, and a notification event appears in worker logs.

## 19. Save a repeatable smoke-test script

**Objective:** Make the integration check easy to repeat.  
**Where:** VS Code editor.  
**File:** `scripts/smoke-test.sh`.

```bash
#!/usr/bin/env bash
set -euo pipefail
BASE_URL="${BASE_URL:-http://localhost:8080}"
EMAIL="smoke-$(date +%s)@example.test"

curl -fsS "$BASE_URL/readyz" >/dev/null
USER_JSON=$(curl -fsS -X POST "$BASE_URL/api/users" -H 'Content-Type: application/json' \
  -d "{\"name\":\"Smoke Test\",\"email\":\"$EMAIL\"}")
USER_ID=$(printf '%s' "$USER_JSON" | jq -r .id)
PRODUCTS=$(curl -fsS "$BASE_URL/api/products")
PRODUCT_ID=$(printf '%s' "$PRODUCTS" | jq -r '.[0].id')
ORDER_JSON=$(curl -fsS -X POST "$BASE_URL/api/orders" -H 'Content-Type: application/json' \
  -d "{\"userId\":\"$USER_ID\",\"productId\":\"$PRODUCT_ID\",\"quantity\":1}")
ORDER_ID=$(printf '%s' "$ORDER_JSON" | jq -r .id)
printf 'Created user %s and order %s\n' "$USER_ID" "$ORDER_ID"
for attempt in $(seq 1 15); do
  STATUS=$(curl -fsS "$BASE_URL/api/orders/$ORDER_ID" | jq -r .status)
  [ "$STATUS" = "paid" ] && { echo "PASS: order $ORDER_ID is paid"; exit 0; }
  sleep 1
done
echo "FAIL: order did not reach paid state" >&2
exit 1
```

**Command 1 – Mark the script executable**
```bash
chmod +x scripts/smoke-test.sh
```

**Command 2 – Execute it**
```bash
./scripts/smoke-test.sh
```
Expected: `PASS: order ... is paid`.

## 20. Git branching, commits and push to GitHub

**Objective:** Commit working source and publish it.  
**Where:** VS Code integrated terminal – project root.

**Command 1 – Inspect working tree**
```bash
git status --short
```
Expected: project files are untracked; `.env` and `node_modules` must not appear.

**Command 2 – Initialize repository**
```bash
git init -b main
```

**Command 3 – Stage and inspect**
```bash
git add .
```
```bash
git status --short
```
Verify `.env`, `.terraform`, credentials and private keys are absent before committing. Never use `git add .` blindly in a repository containing secrets.

**Command 4 – Commit initial working version**
```bash
git commit -m "feat: add local microservices platform and compose stack"
```

**Command 5 – Add GitHub remote**
```bash
git remote add origin git@github.com:YOUR_GITHUB_USERNAME/enterprise-devops-platform.git
```
Replace `YOUR_GITHUB_USERNAME` with the real username. If a remote already exists, inspect with `git remote -v` rather than adding a duplicate.

**Command 6 – Push main**
```bash
git push -u origin main
```
Expected: GitHub shows the project files.

### Suggested branch / commit policy

- `main`: protected, reviewed, releasable baseline.
- `feature/<short-topic>`: one focused change per branch.
- `fix/<short-topic>`: bug fixes.
- Use conventional commit prefixes: `feat:`, `fix:`, `test:`, `docs:`, `build:`, `ci:`, `refactor:`.
- Open a pull request, review diffs, run tests, then merge. Do not force-push shared branches.

**Command 7 – Demonstrate a feature branch**
```bash
git switch -c feature/add-order-validation
```
Make a small change and run tests; then:
```bash
git add services/order-service
```
```bash
git commit -m "test: strengthen order validation"
```
```bash
git push -u origin feature/add-order-validation
```
Open a pull request in GitHub. You can delete this example branch after merge.

**Checkpoint:** GitHub contains the source, and no `.env` file or credential is tracked.

## 21. Local Kubernetes option for frequent practice (kind)

**Objective:** Practice Kubernetes manifests locally without paying for EKS. This is optional in Part 1; the same containers can later be deployed to EKS in Part 2.  
**Where:** Ubuntu terminal – laptop.

Install `kind` and `kubectl` using the official installation pages: <https://kind.sigs.k8s.io/docs/user/quick-start/> and <https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/>. Use the binary for your machine architecture and verify checksums where published.

**Command 1 – Verify tools**
```bash
kind version
```
```bash
kubectl version --client
```

**Command 2 – Create a local cluster**
```bash
kind create cluster --name devops-lab
```
Expected: a local Kubernetes cluster starts using Docker containers.

**Command 3 – Verify nodes**
```bash
kubectl get nodes
```

**Command 4 – Delete the cluster when finished**
```bash
kind delete cluster --name devops-lab
```
Local kind avoids EKS control-plane, EC2 node, NAT and load-balancer charges. Docker still consumes laptop CPU, RAM and disk.

## 22. Troubleshooting guide

| Symptom | Diagnostic command | Likely cause and fix |
|---|---|---|
| `code: command not found` | `which code` | Reinstall VS Code from Microsoft’s official Linux package; reopen terminal. |
| Docker permission denied | `groups`; `ls -l /var/run/docker.sock` | Re-login after group change; never `chmod 666` the socket. |
| Docker daemon inactive | `sudo systemctl status docker` | `sudo systemctl enable --now docker`. |
| Port 8080 already allocated | `sudo ss -ltnp | grep ':8080'` | Stop the conflicting app or change `GATEWAY_PORT` in `.env`, then recreate Compose. |
| Container exits repeatedly | `docker compose ps`; `docker compose logs SERVICE` | Read the first stack trace; check file path, npm lockfile, environment variables and DB health. |
| DB connection refused | `docker compose logs postgres`; `docker compose exec postgres pg_isready` | Wait for health; verify `PGHOST=postgres`, credentials and Compose network. |
| `npm ci` fails | `ls services/SERVICE/package-lock.json` | Run `npm install --prefix services/SERVICE` to regenerate lockfile, review and commit it. |
| `ERR_MODULE_NOT_FOUND` | `docker compose logs SERVICE` | Ensure imports include `.js` extension and source file is copied. |
| Gateway returns 502 | `docker compose logs api-gateway user-service product-service order-service` | Verify internal service URLs and `docker compose ps`; gateway uses Compose DNS names, not `localhost`. |
| API returns duplicate email | Check response and DB row | Use a new email; uniqueness is intentional and returns HTTP 409. |
| Order returns insufficient stock | List products and inspect stock | Choose another product or add stock through a controlled test-only product update; do not bypass order validation. |
| Order stuck in `pending_payment` | `docker compose logs payment-worker`; query `jobs` table | Worker cannot reach DB, payload is invalid, or job was retried; inspect attempts/status and fix cause. |
| New SQL init script did not run | `docker compose logs postgres` | Init scripts run only on an empty data directory; reset local volume only after deciding to delete local data. |
| ESLint flags unused variable | `npm run lint` | Remove unused code or use the variable. Do not turn lint off. |

## 23. Part 1 completion checklist and evidence

- [ ] Source files exist under the documented paths and are edited locally in VS Code.
- [ ] `.env` is ignored and `.env.example` is committed.
- [ ] Unit tests pass for all six services.
- [ ] ESLint passes.
- [ ] `docker compose config --quiet` succeeds.
- [ ] `docker compose ps` shows healthy services.
- [ ] Gateway can create users, list products and accept orders.
- [ ] Payment Worker changes an order to `paid`.
- [ ] Notification Worker logs `order_paid`.
- [ ] `scripts/smoke-test.sh` passes.
- [ ] GitHub repository contains source and no secrets.

**Interview evidence to collect:** architecture diagram you draw, sanitized `docker compose ps`, unit-test output, smoke-test output, JSON worker logs, a GitHub pull request and a short README explaining the request/worker/database flow. Never claim a production payment integration; this project simulates one.

## Official documentation and compatibility references

- Node.js release schedule: <https://nodejs.org/en/about/previous-releases>
- Docker Engine on Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>
- Docker Compose: <https://docs.docker.com/compose/>
- VS Code on Linux: <https://code.visualstudio.com/docs/setup/linux>
- Git documentation: <https://git-scm.com/doc>
- GitHub SSH authentication: <https://docs.github.com/en/authentication/connecting-to-github-with-ssh>
- PostgreSQL documentation: <https://www.postgresql.org/docs/>
- Node.js test runner: <https://nodejs.org/api/test.html>
- kind quick start: <https://kind.sigs.k8s.io/docs/user/quick-start/>
- kubectl install: <https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/>

---

**Handoff to Part 2:** Keep the GitHub repository name `enterprise-devops-platform`, service names (`api-gateway`, `user-service`, `product-service`, `order-service`, `payment-worker`, `notification-worker`), ports and PostgreSQL environment variable names unchanged. Part 2 builds and publishes these same services, then deploys them through EKS and Argo CD.
