Main task: add security checks

1. Read about [JWT](https://jwt.io/)
1. Add login page to the project.
1. To the home page add code that will redirect to login page if back end returns "401 Unauthorized"
1. Add backend functionality to handle login action (is username and password is ok, return JWT token to client). Please note that passwords should be encrypted in DB (for example, with [Bcrypt](http://www.mkyong.com/spring-security/spring-security-password-hashing-example/)). 
1. Create user table in database. 
1. Create some test user with login and password in table from #5
1. If user is logged in, on the front end store JWT token and show User name on the page header. Logging out is just removing JWT token from front end local storage 

**Iteration expected result: user can perform login. If user is already signed in he can logout**