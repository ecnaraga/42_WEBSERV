# 🌐 Webserv — HTTP/1.1 server from scratch in C++98

A non-blocking HTTP/1.1 web server written from scratch in C++98, inspired by NGINX. It serves static websites, handles uploads and deletions, runs CGI scripts and manages cookies and sessions — all configured through an NGINX-style configuration file.
42 Paris common core project.

**Stress test:** 7,100 requests/s, 255 concurrent connections, 0% errors (`siege -c 255 http://localhost:8080`).

![screenshot](docs/stress-server-test.png)
---

## 🎯 Goals

- **Non-blocking I/O**: a single event loop based on `poll()` handles every client connection, so the server never blocks or crashes under load
- **HTTP/1.1 compliance** (following the RFCs): correct status codes, `GET`, `POST` and `DELETE` methods, chunked transfer encoding, redirections
- **Configuration file** (NGINX-style): multiple servers and ports, virtual hosts, per-route allowed methods, root, index, autoindex, upload directory, body size limit, custom error pages
- **Static website & file management**: directory listing, file upload and deletion
- **CGI**: run Python, PHP and Perl scripts (forms, sign-up / sign-in)
- **Cookies & sessions** (bonus)

---

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| Language | C++98 (object-oriented design), compiled with `-Wall -Wextra -Werror` |
| Networking | POSIX sockets, `poll()` multiplexing, non-blocking I/O |
| Processes | `fork`, `execve`, `pipe` for CGI execution |
| CGI scripts | Python, PHP, Perl |
| Testing | `siege` (stress test), raw HTTP requests (`requests/`) |

**Project structure**

```
src/
├── configuration_file/   # parsing and validation of the .conf file
├── server/               # sockets and poll() event loop
├── request/              # HTTP request parsing and response building
├── error/ exception/     # error pages and error handling
└── main/
cgi_script/               # Python / PHP / Perl CGI examples
pages/                    # demo websites served by the default config
```

**Configuration example**

```nginx
server {
    server_name example.com;
    listen 8080;
    host 127.0.0.1;
    client_max_body_size 1000000;

    location / {
        root pages/www;
        index home.html;
        autoindex on;
        allow_methods GET POST;
    }

    location /cgi-bin {
        root cgi_script;
        allow_methods GET POST;
        cgi_extension php py pl;
    }

    error_page {
        404 pages/error_pages/error_404.html;
    }
}
```

---

## 🚀 How to run it

**Prerequisites:** Linux or macOS, `c++` and `make`. For CGI: `python3`, `php-cgi` and `perl`.

1. **Install php & siege**
```bash
    sudo apt update
    sudo apt install php-cli
    sudo apt install -y siege
```

2. **Clone and compile**
   ```bash
   git clone https://github.com/ecnaraga/42_WEBSERV.git
   cd 42_WEBSERV
   make
   ```

3. **Start the server** with a configuration file
   ```bash
   ./webserv configuration.conf
   ```

4. **Open in your browser**
   - http://localhost:8080
   - http://localhost:8082
   - http://localhost:8083

5. **Stress test (optional)**
   ```bash
   siege -c 255 http://localhost:8080
   ```