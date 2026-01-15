This task demonstrates an SQL Injection vulnerability in the Damn Vulnerable Web Application (DVWA) when the security level is set to Low. SQL Injection occurs when user input is directly included in an SQL query without proper validation or sanitization. In this configuration, DVWA intentionally lacks security controls, making it an ideal environment for learning how such attacks work.

Environment Setup

DVWA was installed and configured on a local server using XAMPP. After logging into DVWA, the security level was set to Low from the DVWA security settings. This ensures that no input filtering or defensive mechanisms are applied to user input.

The SQL Injection module in DVWA was then selected as the target for the attack.

Vulnerability Explanation

At the low security level, the application directly embeds user input into an SQL query without any form of sanitization or parameterization. This allows attackers to manipulate the query logic by injecting malicious SQL code.

The vulnerable query used by the application is similar to:

SELECT first_name, last_name FROM users WHERE user_id = '$id';


Because the input is not validated, an attacker can alter the query’s logic by providing specially crafted input.

SQL Injection Attack Performed

To exploit the vulnerability, the following SQL injection payload was entered into the input field:

' OR '1'='1' #

How the Payload Works

'1'='1' is always true, which causes the database condition to succeed.

The OR operator changes the logic of the query so that authentication checks are bypassed.

The # symbol comments out the rest of the SQL statement, preventing syntax errors.

After submitting the payload, the application returned all user records from the database instead of a single result. This confirms that the SQL Injection attack was successful.

Result and Impact

The successful attack demonstrates how an attacker can:

Bypass authentication mechanisms

Retrieve sensitive information from the database

Gain unauthorized access to application data

In a real-world scenario, this type of vulnerability could lead to serious consequences such as data breaches, credential theft, and complete compromise of the application.

Why the Application Is Vulnerable

The vulnerability exists due to:

Direct inclusion of user input in SQL queries

Lack of input validation or sanitization

Absence of prepared statements

These insecure coding practices make the application highly susceptible to SQL Injection attacks.

Mitigation and Prevention

To prevent SQL Injection vulnerabilities, the following measures should be implemented:

Use prepared statements and parameterized queries

Validate and sanitize all user inputs

Implement least-privilege database access

Disable detailed error messages in production environments

Example of a secure approach using prepared statements:

$stmt = $conn->prepare("SELECT first_name, last_name FROM users WHERE user_id = ?");
$stmt->bind_param("s", $id);
$stmt->execute();

Conclusion

This task highlights how SQL Injection vulnerabilities arise when proper input handling is not implemented. By exploiting DVWA at a low security level, the attack demonstrates the importance of secure coding practices and the risks associated with trusting user input. Understanding these vulnerabilities is essential for developing secure web applications.