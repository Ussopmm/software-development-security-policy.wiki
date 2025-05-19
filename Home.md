# **Software Development Security Policy**

## **1. Purpose**
The purpose of this policy is to educate **developers**, especially those new to the field, about the most common and critical security vulnerabilities, how they function, and best practices for writing secure code.

## **2. Scope**
This security policy is primarily designed for **developers**, with an emphasis on those who are new to the field or transitioning into security-conscious coding practices. It aims to guide them in identifying and mitigating common security vulnerabilities. **DevOps** or **System Admins** might need guidance on secure configurations, access control, and deployment security. **Managers** might need to understand high-level security principles to enforce secure practices across teams.

## **3. Terminology**
This section defines key terms used throughout this policy. It is intended to support understanding for developers, especially those new to secure coding practices.

***
### **Authentication**

**Definition**: The process of verifying the identity of a user or system.

**Example**: Entering a username and password to log in.

**Security Relevance**: Weak authentication can allow attackers to impersonate legitimate users.

***
### **Authorization**

**Definition**: The process of determining what an authenticated user is allowed to do.

**Example**: A logged-in user is allowed to view their own account but not access admin pages.

***
### **Session**

**Definition**: A period during which a user interacts with a system after authentication, often managed via session tokens or cookies.

**Example**: When you log into a website and stay logged in while browsing.

***
### **Token**

**Definition**: A piece of data representing a user’s identity or authorization, often used in API calls or session management.

**Example**: JWT (JSON Web Token) used for authenticating API requests.

***
### **Payload**

**Definition**: The data carried in a request or response, especially in API communications.

**Example**: JSON body in a POST request with user registration info.

***
### **Encryption**

**Definition**: The process of converting information into a coded form to prevent unauthorized access.

**Example**: HTTPS encrypts data between browser and server.

***
### **Hashing**

**Definition**: A one-way transformation of data (often used for passwords) that produces a fixed-size string.

**Example**: Hashing a password with bcrypt before storing it.

***

### **Vulnerability**

**Definition**: A flaw in software that can be exploited to compromise system security.

**Example**: SQL Injection in a login form.


## **4. Security Risks**
Security is essential in software development because vulnerabilities can lead to severe consequences, including data loss or theft, which can harm both individuals and organizations. Breaches also damage a company’s reputation, eroding trust and potentially leading to a loss of customers. Financially, cyberattacks can result in direct theft, recovery costs, and legal penalties. Additionally, inadequate security practices can expose organizations to legal action, regulatory fines, and long-term financial repercussions. Ensuring robust security helps protect data, maintain trust, and prevent costly breaches.

## **5. Vulnerabilities Overview**
## **5.1 SQL Injection** <br>
**SQL injection** is a critical security vulnerability that occurs when an application improperly handles user input in SQL queries, allowing attackers to manipulate queries and gain unauthorized access to data. This can lead to data theft, deletion, or even full system compromise.

## **5.2 Broken Authentication** <br>
It includes issues like brute force attacks, poor session timeout, insecure credential storage, weak password policies, and over-detailed error messages, exposes applications to unauthorized access, allowing attackers to impersonate legitimate users or compromise accounts

## **5.3 Broken Authorization** <br>
Users can access resources they should not be authorized for, can lead to unauthorized actions and data exposure

## **5.4 API abuse** <br>
**API abuse** arises when APIs are not secured properly, allowing attackers to misuse them for unintended purposes, resulting in data leakage, service disruption, or unauthorized control of systems.

## **5.5 DDoS** <br>
**Distributed Denial of Service** (DDoS) attacks overwhelm a system’s resources, making it unavailable to legitimate users, causing service interruptions, reputational damage, and financial loss

## **5.6 CSRF** <br>
**Cross-Site Request Forgery** (CSRF) forces authenticated users to perform unintended actions, which could compromise account security, trigger unauthorized transactions, or allow attackers to take control of user accounts.

## **6. Secure Development Best Practices**
To mitigate common vulnerabilities and reduce attack surfaces, developers should follow these secure coding practices consistently throughout the software development lifecycle. Each practice below contributes to protecting sensitive data, enforcing access control, and preventing exploitation of known security weaknesses.

## **6.1 Use Parameterized Queries and ORMs** <br>
Always use parameterized (prepared) statements or Object-Relational Mapping (ORM) frameworks to interact with databases. This prevents SQL Injection by separating code from user input.
Example:
```
String sql = "SELECT * FROM users WHERE email = ?";
PreparedStatement stmt = connection.prepareStatement(sql);
stmt.setString(1, userInputEmail);
ResultSet rs = stmt.executeQuery();
```
```
User user = userRepository.findByEmail(userInputEmail);
```

## **6.2 Password Hashing and Secure Storage**
Never store passwords in plaintext. Use strong, slow hashing algorithms like bcrypt, scrypt, or Argon2, and always apply a unique salt.
Example:
```
public void createUser(UserJson userJson)
User user = new User();
// set parameters
String hashedPassword = bcryptHashing(userJson.getPassword());
user.setPassword(hashedPassword);
saveUser(user);
```

