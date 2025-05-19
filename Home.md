# **Software Development Security Policy**

## **1. Purpose**
The purpose of this policy is to educate **developers**, especially those new to the field, about the most common and critical security vulnerabilities, how they function, and best practices for writing secure code.

## **2. Scope**
This security policy is primarily designed for **developers**, with an emphasis on those who are new to the field or transitioning into security-conscious coding practices. It aims to guide them in identifying and mitigating common security vulnerabilities. **DevOps** or **System Admins** might need guidance on secure configurations, access control, and deployment security. **Managers** might need to understand high-level security principles to enforce secure practices across teams.

Definitions:


## **3. Security Risks**
Security is essential in software development because vulnerabilities can lead to severe consequences, including data loss or theft, which can harm both individuals and organizations. Breaches also damage a company’s reputation, eroding trust and potentially leading to a loss of customers. Financially, cyberattacks can result in direct theft, recovery costs, and legal penalties. Additionally, inadequate security practices can expose organizations to legal action, regulatory fines, and long-term financial repercussions. Ensuring robust security helps protect data, maintain trust, and prevent costly breaches.

## **4. Vulnerabilities Overview**
## **4.1 SQL Injection** <br>
**SQL injection** is a critical security vulnerability that occurs when an application improperly handles user input in SQL queries, allowing attackers to manipulate queries and gain unauthorized access to data. This can lead to data theft, deletion, or even full system compromise.

## **4.2 Broken Authentication** <br>
It includes issues like brute force attacks, poor session timeout, insecure credential storage, weak password policies, and over-detailed error messages, exposes applications to unauthorized access, allowing attackers to impersonate legitimate users or compromise accounts

## **4.3 Broken Authorization** <br>
Users can access resources they should not be authorized for, can lead to unauthorized actions and data exposure

## **4.4 API abuse** <br>
**API abuse** arises when APIs are not secured properly, allowing attackers to misuse them for unintended purposes, resulting in data leakage, service disruption, or unauthorized control of systems.

## **4.5 DDoS** <br>
**Distributed Denial of Service** (DDoS) attacks overwhelm a system’s resources, making it unavailable to legitimate users, causing service interruptions, reputational damage, and financial loss

## **4.6 CSRF** <br>
**Cross-Site Request Forgery** (CSRF) forces authenticated users to perform unintended actions, which could compromise account security, trigger unauthorized transactions, or allow attackers to take control of user accounts.