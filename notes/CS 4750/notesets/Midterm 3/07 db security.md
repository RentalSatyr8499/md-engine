* FERPA (Family Educational Rights and Privacy Act) limits what an institution can disclose without consent. 
    * You can disclose {{name, email, photographs, and phone number without consent}}.
    * The information you cannot diclose without consent comes in three kinds:
        * Personal identifiers: {{name, student ID, social security number, license number, passwords}}.
        * Context specifics: {{grade, GPA, learning performance}}.
        * Protected data (for legal and/or ethical reasons): {{academic records (FERPA), protected health information and medical records (HIPAA), customer records (GLBC)}}.
* DB security involves protecting the database from unauthorized access, modification, or destruction, and it must be part of the organization's overall information system security plan. Three goals ideals of information security:
    * "{{Confidentiality}}": only authorized users have access to informatiom
    * "{{Integrity}}": only authorized users are allowed to modify data
    * "{{Availability}}": information is accessible to authorized users when needed 
* A {{vulnerability}} is a weakness in a system (for example inappropriate access control or loopholes in a firewall) that allows a threat to occur.
* Four parts of information system access control:
    * "{{Authorization}}": defines who has access to the system and what operations they can perform on what specific data.
    * "{{Identification}}": the way users are identified (for example ID, biometrics).
    * "{{Authentication}}": verifies the identity of a user, checking it against the user profile, kept secure and possibly in encrypted form.
    * "{{Accountability}}": capturing and maintaining log files for traceability when security incidents occur.
* There are six levels that impact DB security. Breaches can happen at any of them; security must cover the entire database application, not only the database.
| level | protects |
|---|---|
| Database level | database users and authorization |
| Application level | information management and processing |
| Operating system level | data storage and protection |
| Network level | data transmission |
| Physical level | computer equipment |
| Human level | social engineering |
* Database level privileges: 
    * By default, the {{DB creator (or admin)}} is a superuser with "global privileges" on the DB system like select, file privileges (import from a file), create, alter, index, drop, view, creating and executing routines, and grant. 
    * General users, on the other hand, have no global privileges, only {{select, insert, and update privileges}}. They can also only have global privileges in one particularly assigned DB within the DBMS.
* `VIEW`: a view is a relation defined by a query, used to hide structures and data the user should not see.
    * "Value-dependent" view: restricts data with a specific `WHERE` clause in the view definition.
    * "Value-independent" view: restricts data with specific columns of the base tables.
    * Is this value dependent or independent? `CREATE VIEW CSMajor AS (SELECT sid, lname, fname, credits FROM student WHERE major = 'CS')` Answer: {{Value-dependent}}
    * Is this value dependent or independent? `CREATE VIEW MajorView AS (SELECT sid, lname, fname, major FROM student)` Answer: {{Value-independent}}
* More security mechanisms:
    * {{Access control management}}: Limits access by database object (table, view, attribute), user, and operation.
    * {{Security log}}: Records all attempted security violations.
    * {{Audit trail}}: Records all database access, including the user, operation, workstation, time, data items, and values involved.
    * {{Triggers}}: Automatically record changes to a table, including when they occurred and who made them.
    * {{Encryption}}: Protects data communicated between sites but adds overhead. MySQL provides built-in hashing, though hashing passwords at the application level is more efficient.
    * {{Role-Based Access Control (RBAC)}}: Assigns permissions to roles rather than individual users. Roles are typically few, static, centrally administered, and easy to manage, making RBAC common in large organizations.
    * {{Mandatory Access Control (MAC)}}: Assigns permissions based on security classifications or privacy levels. Policies are centrally enforced, and users cannot override them or delegate access. Emphasizes confidentiality. Common in military systems, and is less common in modern databases.
    * {{Discretionary Access Control (DAC)}}: Allows resource owners to grant, modify, and transfer permissions to individual users. This policy is flexible, frequently changing, and the least restrictive, but inherited permissions can allow malware to access resources using a user's privileges.
        * Which policy is best for highly confidential or sensitive information? {{MAC or RBAC.}}
        * Which policy is simplest for allowing specific individuals access? {{DAC, which is also widely used.}}
        * Which policy should be avoided when high security is required? {{DAC, because permissions can be inherited and transferred, making it less restrictive.}}
    * SQL Data Control Language (DCL): grants and revokes authorization "privileges", which are {{actions (such as creating, executing, reading, updating, deleting) that a user is permitted to perform on a database object}}. 
        * `GRANT { ALL PRIVILEGES | privilege-list } ON { object-name } TO { PUBLIC | user-list | role-list } [WITH GRANT OPTION]`
        * `REVOKE { ALL PRIVILEGES | privilege-list } ON object-list FROM { PUBLIC | user-list | role-list } [CASCADE | RESTRICT]`
        * `CREATE ROLE AdvisorRole; GRANT SELECT ON Student_table TO AdvisorRole; GRANT AdvisorRole TO 'abc1x_a'@'%'`
        * Roles can be granted to roles for inheritance: {{`GRANT FacultyRole TO AdvisorRole`}}
        * Ex. revoke: {{`REVOKE INSERT ON Student_table FROM 'abc1x_a'@'%'`}}
        * To revoke only the grant option: {{`REVOKE GRANT OPTION FOR INSERT ON Student_table FROM 'abc1x_a'@'%'`}}

## Exercises

* `GRANT ALL ON abc1x.* TO 'abc1x_a'@'%'`. English explanation: {{Grants all privileges on every table (`*`) in the `abc1x` database to user `abc1x_a` connecting from any host (`%`).}}
* `GRANT SELECT, INSERT, UPDATE, DELETE ON abc1x.* TO 'abc1x_a'@'%'`. English explanation: {{Grants permission to read, insert, modify, and delete rows in all tables of `abc1x`.}}
* `GRANT SELECT, INSERT, UPDATE ON abc1x.customer TO 'abc1x_a'@'%'`. English explanation: {{Grants permission to read, insert, and modify rows in the `customer` table only.}}
* `SHOW GRANTS FOR 'abc1x_a'@'%'`. English explanation: {{Displays privileges granted to user `abc1x_a` from any host.}}
* `SHOW GRANTS FOR CURRENT_USER`. English explanation: {{Displays privileges granted to the current authenticated user.}}
* `CREATE ROLE AdvisorRole; GRANT SELECT ON Student_table TO AdvisorRole; GRANT AdvisorRole TO 'abc1x_a'@'%'`. English explanation: {{Creates an advisor role with permission to read `Student_table` and assigns it to user `abc1x_a`.}}
* `GRANT FacultyRole TO AdvisorRole`. English explanation: {{Grants `FacultyRole` to `AdvisorRole`, allowing the advisor role to inherit faculty privileges.}}
* `REVOKE INSERT ON Student_table FROM 'abc1x_a'@'%'`. English explanation: {{Removes the user's directly granted permission to insert rows into `Student_table`.}}
* `REVOKE GRANT OPTION FOR INSERT ON Student_table FROM 'abc1x_a'@'%'`. English explanation: {{Removes the user's ability to grant INSERT permission to others without removing the INSERT permission itself.}}
* Consider the following commands to be run one after the other:
    * `GRANT SELECT, INSERT, UPDATE ON Student TO U1, U2, U3 WITH GRANT OPTION`. English explanation: {{The DBA grants U1, U2, and U3 permission to read, insert, and modify rows in `Student`, including the ability to grant those permissions to others.}}
    * U1 runs `GRANT SELECT, INSERT, UPDATE ON Student TO U21, U22`. English explanation: {{U1 grants U21 and U22 these permissions without allowing them to pass the permissions onward.}}
    * U2 runs `GRANT SELECT, INSERT, UPDATE ON Student TO U22 WITH GRANT OPTION`. English explanation: {{U2 grants U22 these permissions along with the ability to grant them to others.}}
    * U3 runs `GRANT SELECT, INSERT, UPDATE ON Student TO U23, U24`. English explanation: {{U3 grants U23 and U24 these permissions without the ability to grant them to others.}}
    * U22 runs `GRANT SELECT, INSERT, UPDATE ON Student TO U31`. English explanation: {{U22 grants U31 these permissions without the ability to grant them to others.}}
    * Draw the authorization graph resulting from this series of operations. Answer: https://i.imgur.com/DaXXoVG.png 
* Name some defenses at each of the following levels of security.
    * Application level defenses: {{guard against SQL injection with prepared statements, implement thorough input validation, use strong typing to prevent type errors, catch and handle all errors properly, and use a secured channel such as SSH or VPN. Encrypt data when possible.}}
    * Operating system level: {{set up firewalls and virus protection, do not install adware or spyware, do not use wizards when installing software (clicking through the SQLServer wizard automatically creates a user with no password, a free superuser), hide and lock the machine, run a minimal set of programs, close all ports, and lock the interfaces.}}
    * Network level: {{hide the server (do not make it world visible), separate the database server from the web server, limit connections to the database server to trusted sources only (for example the trusted web server, by IP or MAC), let only the application connect to the database, do not use a default port, separate the server for authentication, and set up firewalls.}}
    * Physical level: {{always lock everything that can impact the database (door, box, backups), implement building security measures (badges, barriers, locked door, sign-in), and have a good backup plan with offsite and online copies, daily, weekly, monthly, and yearly.}}
    * Human level: {{only give enough permissions to the right users, never give out your password, education and training about scams, viruses, and handling your computer, log off when not in use, never bring software from home to put on at work, and explain and enforce policies for not following the rules.}}