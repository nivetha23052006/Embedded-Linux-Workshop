# Day 1 – User and Group Management

## Practical Tasks

Screenshots of the user and group management practical exercises are provided in this folder.

## Instructor Evaluation Questions

1. What is the difference between useradd and usermod?

  Answer: useradd is used to create a new user, whereas usermod is used to modify an existing user's details.

2. What is the difference between primary and supplementary groups?

  Answer: A primary group is the main group assigned to a user. Supplementary groups are additional groups that the user can belong to.

3. Why is the -m option used with useradd?

  Answer: The -m option creates a home directory for the new user.

4. What is the purpose of -g in useradd?

  Answer: The -g option specifies the primary group of the new user.

5. Why is OpenSSL used in this assessment?

  Answer: OpenSSL is used to generate random and unique passwords for user accounts.

6. What is the purpose of chage -d 0?

  Answer: It forces the user to change their password during the next login.

7. Where does Linux store password hashes?

  Answer: Linux stores password hashes in the /etc/shadow file. Access to this file is restricted for security.

8. What happens if usermod -G is executed without -a?

  Answer: It replaces the user's existing supplementary groups with the newly specified groups instead of adding to them.

9. How do you check the UID and GID of a user?

  Answer: We use the id command.

Example:

id dev01

10. How can you identify users belonging to a particular group?

Answer: We use the getent group command followed by the group name.

Example:

getent group developers
