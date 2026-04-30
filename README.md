User Role Controlled by Request Parameter

📌 Lab Overview

This lab demonstrates a Broken Access Control vulnerability where the application relies on a client-controlled parameter to determine whether a user has administrative privileges.

By modifying this parameter, it is possible to escalate privileges and perform unauthorized actions.

---

🎯 Objective

Gain access to the admin panel and delete the user carlos.

---

🧠 Vulnerability Type

- Broken Access Control
- Privilege Escalation (Vertical)
- Client-side Trust Issue

---

🛠️ Tools Used

- Burp Suite (for intercepting and modifying requests)
- Web Browser (for testing and session handling)

---

🔍 Steps to Reproduce

1. Login as Normal User

- Credentials:
  - Username: wiener
  - Password: peter

---

2. Intercept the Request

- Enable interception in Burp Suite
- Log in and capture the HTTP request
- Observe the cookie:

admin=false

---

3. Modify the Parameter

- Send the request to Burp Repeater
- Change the cookie value:

admin=true

---

4. Forward the Modified Request

- Send the modified request
- Observe that the response now grants admin-level access

---

5. Access Admin Panel

- Reload the application in the browser
- The admin panel becomes visible

---

6. Perform Unauthorized Action

- Navigate to the admin panel
- Delete the user carlos

---

💥 Impact

An attacker can:

- Escalate privileges to admin level
- Access restricted functionality
- Perform sensitive operations (e.g., deleting users)

---

🛡️ Mitigation

To prevent this vulnerability:

- Do NOT trust client-side data for authorization
- Implement server-side access control checks
- Use secure session management
- Validate user roles on the server
- Avoid exposing sensitive flags in cookies

---

📚 Key Takeaways

- Client-side parameters can be manipulated easily
- Authorization must always be enforced on the server
- Small misconfigurations can lead to critical vulnerabilities

---

🧑‍💻 Author

- STEPHEN OKINDO

---
