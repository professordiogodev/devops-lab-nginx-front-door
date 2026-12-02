<p align="center"><img src="assets/banner.svg" alt="Nginx: The Front Door" width="100%"></p>

| | |
|-|-|
| **Time** | 75 min |
| **Cost** | free |
| **You need** | Your Ubuntu environment (WSL or OrbStack machine) with sudo |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Commit the files the lab asks for. There is no questionnaire: your files and your fork are the submission.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at the files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** two copies of the Clippy app run on your machine. You put Nginx in front of them, so users reach one address while Nginx spreads the requests and hides a dead copy. Then you break things on purpose and watch what users see.

| You start with | You finish with |
|----------------|-----------------|
| two Clippy instances on ports 8001 and 8002, and a `clippy.conf` with step 1 done | Nginx serving `clippy.test` on port 80, a working redirect and security headers, users unaffected when one instance dies, and a green `verify.sh` |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=2c3e2693" width="300" alt="Requests balanced across two servers, one going down"></p>

Marketing launches Clippy on Monday, and real traffic is coming. Today users must type a port number, and if the one server dies, the links die. You build the front door with **Nginx**, and a promise only counts if you can show it holds.

> [!IMPORTANT]
> **Your mission**
> - Put **Nginx** in front of two Clippy instances as a **reverse proxy** and load balancer
> - Add the redirect, the security headers and a **rate limit**
> - Break the backends on purpose and watch what users see
> - Read the logs like an operator

**Time:** 75 min | **Cost:** free | **You need:** your Ubuntu environment with `sudo`. `sudo ./teardown.sh` removes the lab.

> [!NOTE]
> **New to web servers?** You will build one configuration file, `clippy.conf`, in small steps. Step 1 is already done in the file as a working example, and every other step has its place marked with a `TODO` comment. After each step you install the file, test it, and watch the result with `curl`. Nginx is not covered in the lessons, so every step shows you the exact lines to write and explains what each one does. Your job is to put them in the right place, test them and understand them.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: what a reverse proxy does

Clippy runs twice on your machine, as **instance A** (port 8001) and **instance B** (port 8002). Customers must not talk to them directly. **Nginx** stands in front, on the normal web port 80, and forwards each request:

```text
curl http://clippy.test  ->  Nginx :80  ->  instance A :8001
                                        ->  instance B :8002
```

That middle box is a **reverse proxy**. Because every request passes through it, Nginx can spread the load, hide a dead instance, add security headers, show a friendly error page and slow down bots, without changing a line of Clippy.

**Nginx files** on Ubuntu:

| Path | What it is |
|------|------------|
| `/etc/nginx/nginx.conf` | the main file. It `include`s the others |
| `/etc/nginx/sites-available/` | site configurations you have written |
| `/etc/nginx/sites-enabled/` | links to the sites that are switched on |
| `/var/log/nginx/access.log` | one line per request |
| `/var/log/nginx/error.log` | what went wrong, and why |

**Grammar of a config file:** every setting ends with `;`, a block groups settings between `{` and `}`, a comment starts with `#`. A missing `;` is the most common mistake, and `sudo nginx -t` finds it for you.

**Reading answers with curl:** `curl URL` prints the body; `curl -i URL` also prints the status line and the headers; `curl -s` hides the progress bar.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

Fork this repository, clone your fork, go into its folder and run the setup (it installs Nginx and Clippy, one or two minutes):

```bash
cd devops-lab-nginx-front-door
sudo ./setup.sh
```

It ends with:

```text
Instance A: {"status":"ok","version":"instance-a","uptime_seconds":2.86}
Instance B: {"status":"ok","version":"instance-b","uptime_seconds":2.88}

Nginx is installed and has no site configured. Open README.md and start Part 1.
```

Each instance reports its own name in `version`, so you can always see who answered. The setup also made the names `clippy.test` and `www.clippy.test` point at your machine.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon

<p align="center"><img src="assets/gifs/recon.gif?v=a862c561" width="640" alt="Terminal recording: two Clippy instances answering on ports 8001 and 8002 while nothing listens on port 80"></p>

1. Call each instance directly:

```bash
curl localhost:8001/healthz
curl localhost:8002/healthz
```

Which `version` does each return?

2. Now call the site the way a customer would:

```bash
curl -i http://clippy.test/healthz
```

You get `curl: (7) Failed to connect to clippy.test port 80`: Nginx is installed but has no site, so nothing answers on port 80 yet. Confirm it: `ls /etc/nginx/sites-enabled/` is empty.

3. Look at the layout from the table above: `cat /etc/nginx/nginx.conf | grep include`. Which file is read first and which ones does it pull in?

4. Open a second terminal (Windows Terminal `Ctrl+Shift+T`, Mac Terminal `Cmd+T`, then your Ubuntu environment) and follow both logs. Leave it running for the whole lab:

```bash
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
```

> [!NOTE]
> **Think** Why put Nginx in front instead of exposing Clippy on port 80 directly? List three things Nginx can do that Clippy's own server should not.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Build the front door

Open `clippy.conf` (in this repo) with `nano clippy.conf` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes) and read it: the comments explain every line. **Step 1 is already done**: it sends every request for `clippy.test` to instance A.

**Install and test it.** This is your loop for the whole lab. Run it after every change:

```bash
sudo cp clippy.conf /etc/nginx/sites-available/clippy
sudo ln -sf /etc/nginx/sites-available/clippy /etc/nginx/sites-enabled/clippy
sudo nginx -t && sudo systemctl reload nginx
```

The first line copies your file into place, the second switches the site on (only needed once), the third checks the grammar and, only if it is fine, reloads Nginx. You should see:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Then `curl http://clippy.test/healthz` answers `{"status":"ok","version":"instance-a",...}`. Step 1 works.

Now do the remaining steps, one at a time. Each one shows **what to write**, **where it goes** (the `TODO` comment in `clippy.conf`) and **what each line means**. Run the loop after each step.

### Step 2. Tell the app who the real client is

Without this, Clippy sees every request coming from Nginx (`127.0.0.1`) and never learns the visitor's address. Inside `location /`, at the Step 2 `TODO`, write:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

Each line has the form `proxy_set_header NAME VALUE;`: "add this header to the request before passing it on". The words starting with `$` are **variables** that Nginx fills in for every request:

| Variable | Holds |
|----------|-------|
| `$host` | the name the client asked for (`clippy.test`) |
| `$remote_addr` | the client's IP address |
| `$proxy_add_x_forwarded_for` | the list of IPs the request went through, with the client's added |

### Step 3. Balance over both instances

Two changes. First, **above** the `server` block, at the Step 3 `TODO`, define the group of servers (an **upstream**) and give it a name:

```nginx
upstream clippy_app {
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
}
```

Each `server` line is one instance (its address and port). Second, inside `location /`, point `proxy_pass` at the group's name instead of one address (replace the line from step 1):

```nginx
proxy_pass http://clippy_app;
```

The name `clippy_app` must be identical in both places. With no other setting, Nginx uses **round robin**: A, B, A, B...

### Step 4. Redirect `www` to the main name

At the Step 4 `TODO` (outside the existing `server` block, above it) add a **second** `server` block that does nothing but redirect:

```nginx
server {
    listen 80;
    server_name www.clippy.test;
    return 301 http://clippy.test$request_uri;
}
```

`server_name` decides which block answers: a request for `www.clippy.test` lands here. `return 301 URL;` answers "moved permanently, go to this URL". `$request_uri` is the path and query the client asked for, so `/stats` stays `/stats`.

### Step 5. Security headers and a hidden version

Inside the `server` block for `clippy.test` (not `location`), at the Step 5 `TODO`:

```nginx
server_tokens off;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
```

`server_tokens off;` stops Nginx from announcing its version number in the `Server:` header and on error pages (an attacker should not learn which version to attack). `add_header NAME "VALUE" always;` puts a header on every answer: `nosniff` tells browsers not to guess a file's type, and `DENY` forbids showing your site inside somebody else's page (clickjacking). `always` adds them to error pages too. Check with `curl -i http://clippy.test/healthz`: the headers appear and `Server: nginx` has no version number.

> [!NOTE]
> **Predict** After step 3, you send 10 requests to `/healthz`. Which instance answers each? Write down the pattern you expect, then run:
>
> ```bash
> for i in $(seq 10); do curl -s http://clippy.test/healthz; echo; done
> ```
>
> What is the default balancing method? (You will see A and B take turns, roughly `a b a b`. Nginx runs several worker processes and each takes turns on its own, so the pattern is not always perfect.)

> [!TIP]
> **Checkpoint** After step 4, `curl -i http://www.clippy.test/stats` starts with `HTTP/1.1 301 Moved Permanently` and has a `Location: http://clippy.test/stats` header.

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `nginx: [emerg] unexpected "}"` or `... directive "..." is not terminated by ";"` | a missing `;` on the line before | read the line number in the message, add the `;` |
> | `nginx: [emerg] unknown directive "..."` | a typo in a directive name | compare it with the snippet in the step, letter by letter |
> | `host not found in upstream "clippy_app"` | `proxy_pass` uses the upstream name but the `upstream` block is missing or named differently | the two names must be identical |
> | your change does not show up | you edited `clippy.conf` but did not copy and reload | run the three-line loop again |
> | `502 Bad Gateway` while both instances should be up | an instance is down | `sudo /var/lib/clippy-nginx/instance.sh start a` (and `b`) |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Break it (one experiment, and two optional ones)

> [!TIP]
> 3.1 is required. 3.2 (your own error page) and 3.3 (the rate limit) are optional: if your time is short, skip to Part 4. `verify.sh` shows them as `INFO` lines, and they never make it fail.

### 3.1 One server dies

There is a helper script: `sudo /var/lib/clippy-nginx/instance.sh stop a` (and `start a`).

> [!NOTE]
> **Predict** You stop instance A. What does a user see: an error on every second request, or nothing at all?

```bash
sudo /var/lib/clippy-nginx/instance.sh stop a
for i in $(seq 10); do curl -s -o /dev/null -w '%{http_code} ' http://clippy.test/healthz; done; echo
```

`-o /dev/null -w '%{http_code} '` throws the page away and prints only the status code. Look at the error log in your second terminal while it happens. You should find a line like this:

```text
[error] 12112#12112: *41 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: clippy.test, request: "GET /healthz HTTP/1.1", upstream: "http://127.0.0.1:8001/healthz", host: "clippy.test"
```

You should see a mix of `200` and `502`: Nginx keeps sending every second request to the dead instance. Teach it to notice and skip a dead server. Change both `server` lines of the upstream block (they now end with two settings), and add one line inside `location /`, at the Part 3.1 `TODO`:

```nginx
upstream clippy_app {
    server 127.0.0.1:8001 max_fails=1 fail_timeout=5s;
    server 127.0.0.1:8002 max_fails=1 fail_timeout=5s;
}
```

```nginx
proxy_next_upstream error timeout http_502;
```

`max_fails=1 fail_timeout=5s` means "after 1 failure, treat this server as dead for 5 seconds". `proxy_next_upstream` means "when the chosen server fails with an error, a timeout or a 502, quietly retry the request on the other one". Run the loop, then the 10 requests again: every answer should be `200`. Start A again afterwards: `sudo /var/lib/clippy-nginx/instance.sh start a`.

### 3.2 (optional) Everything dies

Stop **both** instances and call the site:

```bash
sudo /var/lib/clippy-nginx/instance.sh stop a
sudo /var/lib/clippy-nginx/instance.sh stop b
curl -i http://clippy.test/healthz
```

You get Nginx's default `502 Bad Gateway` page. That is what your customers would see on launch day. Make a friendlier one:

```bash
sudo mkdir -p /var/www/clippy-errors
sudo nano /var/www/clippy-errors/maintenance.html
```

Write any HTML with a clear message of at least a sentence, for example `<html><body><h1>Clippy is taking a short break</h1><p>We are back in a minute. Your links are safe.</p></body></html>`. Save and quit.

Now tell Nginx to use it. At the Part 3.2 `TODO` (inside the `server` block, outside `location /`):

```nginx
error_page 502 503 504 /maintenance.html;
location = /maintenance.html {
    root /var/www/clippy-errors;
    internal;
}
```

`error_page` says "for these errors, show this page". The `location =` block says where that page lives on disk (`root` plus the path), and `internal` means nobody can open `/maintenance.html` directly: Nginx only uses it for errors.

Run the loop and call the site again: still a 502 status (that is honest), but with your page. Start both instances again.

### 3.3 (optional) The bot

A scraper hammers the site. Add a rate limit of **5 requests per second per client IP**, with a `burst`, and make rejected requests return **429** (Too Many Requests). Two places. At the top of the file (outside every block, at the Part 3.3 `TODO`), define a zone that counts requests per IP:

```nginx
limit_req_zone $binary_remote_addr zone=clippy:10m rate=5r/s;
```

Inside `location /`, apply it and choose the status code:

```nginx
limit_req zone=clippy burst=10 nodelay;
limit_req_status 429;
```

The first line creates a 10 MB memory called `clippy` that remembers each client IP and allows 5 requests per second. `burst=10` lets a client go over the rate by up to 10 requests before being refused, and `nodelay` serves that burst immediately instead of spacing it out.

Run the loop, then flood it yourself (60 requests as fast as possible, counted by status code):

```bash
for i in $(seq 60); do curl -s -o /dev/null -w '%{http_code}\n' http://clippy.test/healthz; done | sort | uniq -c
```

You should see a mix: some `200`, most `429`.

> [!NOTE]
> **Think** What does `burst` do and what does `nodelay` change? Why is 429 more honest than 503 for a rate limit?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Investigate with the logs

1. Look at the last lines of the access log: `tail -5 /var/log/nginx/access.log`. A line looks like this:

```text
127.0.0.1 - - [30/Nov/2026:08:27:06 +0000] "GET /healthz HTTP/1.1" 429 162 "-" "curl/8.5.0"
```

Name each field: client address, time, request, status, size in bytes, referrer, user agent. If you did 3.3, how many 429 lines does your flood have?

2. In `error.log`, find the exact line that appeared when instance A died (`grep "connect() failed" /var/log/nginx/error.log | head -1`). What does each part of it tell you?
3. Count requests by status code: `awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c`. (`$9` is the ninth field of each line, the status.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=f65edeff" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED"></p>

```bash
sudo ./verify.sh
```

It stops your backends and floods your site on purpose to test the promises, then restores everything. Each line starts with `PASS` or `FAIL` and says what must be true, for example `FAIL  security headers: nosniff and X-Frame-Options`. Keep going until it ends with **ALL CHECKS PASSED (10/10)**. The two `INFO` lines are the optional 3.2 and 3.3.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=833c17cd" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 9 of 9"></p>

Leftovers keep doors open and pollute the next lab. Removing what you created is part of the job: **prove it is gone**.

Do this **last**, after `verify.sh` is green and your files are pushed (once you tear down, the lab can no longer be verified).

1. Run `sudo ./teardown.sh`. It stops both Clippy instances and removes your site from Nginx, the error page, the `/etc/hosts` entries and the `clippy` user. (Nginx itself stays installed.)

Then run the proof:

```bash
sudo ./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Commit and push these files to **your fork**, then submit the **URL of your fork**:

- `clippy.conf`: your Nginx site configuration, committed to the repo

Open the **Actions** tab of your fork to see the Lab check. Your instructor reads your files and may ask you to explain any line.
<!-- submission:end -->
