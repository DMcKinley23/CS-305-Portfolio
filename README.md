# CS-305-Portfolio
Portfolio for CS-305 Software Security

## Artifact Added to Portfolio
**Artifact:** Artemis Financial Practices for Secure Software Report (Project Two)  
**Link:** [View Artifact](https://github.com/DMcKinley23/CS-305-Portfolio/blob/main/CS%20305%20Project%20Two%20FINAL%20REPORT.docx)

---

### 1. Briefly summarize your client, Artemis Financial, and its software requirements.
Artemis Financial is a financial services company that builds customized investment, insurance, and retirement plans for its customers. They needed help improving the security of their web application, especially around data protection and secure communication. My main task was to identify vulnerabilities and refactor their code to make sure the application followed secure software practices.

### 2. What did you do well when you found your client’s software security vulnerabilities?
I did well identifying the weaknesses in their hashing logic and updating it to use SHA‑256. Secure coding is important because it protects sensitive data and reduces the risk of attacks. When a company handles financial information, strong security builds trust and helps prevent major problems like data breaches or fraud

### 3. Which part of the vulnerability assessment was challenging or helpful to you?
The dependency‑check tool was the most challenging part because the NVD feed returned 403 errors, but it still helped me understand how outdated or risky dependencies can affect an application. The manual review was helpful because it forced me to look closely at how the code handled data.

### 4. How did you increase layers of security?
I increased security by refactoring the hashing code, verifying HTTPS communication, and using static analysis tools to check for known vulnerabilities. In the future, I would continue using tools like OWASP Dependency‑Check, secure coding checklists, and manual code reviews to decide which mitigation steps to take.

### 5. How did you make certain the code and software application were functional and secure?
I tested the /hash endpoint after refactoring to make sure the output was correct and the application still ran without errors. I also reviewed the code again and ran dependency‑check to confirm that no new vulnerabilities were introduced during the update.

### 6. What resources, tools, or coding practices did you use?
I used secure hashing practices, HTTPS testing, dependency‑check, and manual code review. These tools and techniques will be useful in future classes and real‑world projects because they help catch issues early and keep applications secure.

### 7. What might you show future employers from this assignment?
I would show employers the vulnerability assessment report and the refactored code from Project Two. These items demonstrate that I can identify security issues, fix insecure code, and document my work clearly. It shows both technical skill and an understanding of secure software development. are they answers correct, it saus  vilernability report but i used the softwate report
