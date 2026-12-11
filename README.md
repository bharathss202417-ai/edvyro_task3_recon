# EdVyro Ethical Hacking Internship
## Task 3 – Local Reconnaissance and Attack Surface Map

### 1. Project Overview
This project focuses on performing local reconnaissance and identifying the attack surface of a deliberately vulnerable practice web application named **Vidyanta Notice Board**.

The objective is to identify exposed services, application routes, technologies, visible inputs, HTTP response headers, and potential security risks within an authorized local lab environment.

### 2. Target Information

| Details | Information |
|---|---|
| Application | Vidyanta Notice Board |
| Application Version | 0.4.0 |
| Target Address | `http://127.0.0.1:4871` |
| Port | 4871 |
| Protocol | HTTP |
| Operating System | Kali Linux |
| Runtime | Node.js v24.22.2 |
| Framework | Express.js 5.3.0 |

### 3. Tools Used
- **Nmap** – Service and port identification.
- **cURL** – HTTP requests and response-header inspection.
- **Kali Linux** – Local reconnaissance environment.
- **Terminal** – Route and application inspection.

### 4. Reconnaissance Activities
The following activities were performed:

1. Identified the running HTTP service on the local target.
2. Inspected the homepage and HTTP response headers.
3. Identified the login page and its visible input fields.
4. Inspected the search functionality and `q` parameter.
5. Enumerated three notice pages.
6. Identified file-access endpoints linked from notices.
7. Reviewed the application's package configuration.
8. Confirmed the installed Node.js and Express.js versions.

### 5. Identified Attack Surface

| Endpoint | Function |
|---|---|
| `/` | Homepage |
| `/login` | User authentication |
| `/search` | Notice search |
| `/notices/1` | Notice details |
| `/notices/2` | Notice details |
| `/notices/3` | Notice details |
| `/files` | File retrieval |
| `/style.css` | Stylesheet |

### 6. Potential Security Risks
The reconnaissance identified the following areas for further security review:

- File access control and authorization.
- CORS configuration.
- Search input validation and output encoding.
- Login and session security.
- HTTP security-header configuration.
- Technology information disclosure.

**Note:** These are potential risk areas identified during reconnaissance. They are not confirmed vulnerabilities.

### 7. Attack Surface Map
Refer to `attack-surface-map.svg` for the visual representation of the identified application routes and inputs.

### 8. Conclusion
This task provided practical experience in local web application reconnaissance, service identification, route enumeration, HTTP header inspection, and attack-surface mapping.

The assessment was limited to the authorized local practice target at `127.0.0.1:4871`. No public systems or third-party applications were tested.

### 9. Project Files
- `recon-report.md` – Detailed reconnaissance report.
- `attack-surface-map.md` – Attack-surface documentation.
- `attack-surface-map.svg` – Visual attack-surface diagram.
- `evidence/` – Supporting terminal screenshots.

---

**Internship:** EdVyro – Ethical Hacking  
**Task:** Local Reconnaissance and Attack Surface Map  
**Assessment Environment:** Authorized Local Lab
